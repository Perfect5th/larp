# LARP Review - Engineering Design (first draft)

> Status: **Draft.**. Anything marked `TODO(owner)` is not decided yet and must not be treated as settled.
>
> Audience: engineers building **LARP** (primary) and teams deciding whether to adopt it.
>
> This is part 1 of 2. It covers reviewing pull requests. Part 2, [LARP Eval design](design-eval.md), covers the optional Eval that grades and tunes the Review Config.

## Summary

**LARP** (the Landscape Agentic Review Pipeline) is an agentic code-review package. A **Target Repository** calls it from its GitHub workflows when a pull request is opened. LARP runs on the open-source OpenCode harness. A **Coordinator** agent picks the **Reviewers** for the PR's **Review Tier** and runs them. It then combines their **Findings** into one review with a **Verdict**, and that Verdict can block the merge.

All configurable review behaviour comes from the **Review Config**, which lives in the Target Repository. LARP has no runtime defaults for missing configuration. LARP defines the Coordinator's Finding filtering criteria internally; these are not configurable and change only with the pinned LARP version. The Review Config can be tuned by humans directly, or by Tuning PRs from the optional Eval ([LARP Eval design](design-eval.md)).

Domain terms are defined in [GLOSSARY.md](../GLOSSARY.md) and used here exactly as defined there.

## Goals

- Review pull requests in GitHub, triggered from the Target Repository's GitHub workflows.
- Take all configurable review behaviour from the Target Repository: models, effort levels, Reviewers and their responsibilities, how many Reviewers run per Review Tier, tier thresholds, Excluded and Sensitive Paths, Severities, the Verdict Rubric, Verdict permissions, and Eval settings. Credentials are included as references to secret names.
- Assign every PR a Review Tier (**Trivial**, **Light**, or **Full**) from the number of files and lines changed, using thresholds the Target Repository defines.
- Produce one consolidated review per run, with a Verdict that can gate merging; a run that cannot complete posts no Verdict (see [Resilience](#resilience)).
- Change review behaviour only through PRs in the Target Repository, so behaviour can be audited and Eval results can be compared over time.

## Non-goals

- **Runtime defaults in LARP.** LARP never supplies missing configuration ([ADR 0001](adr/0001-no-runtime-defaults.md)).
- **A remote control plane** for model overrides or config. Configuration comes only from the Target Repository.
- **Automatic Re-review on push.** Re-review happens only when a human asks for it ([ADR 0003](adr/0003-gating-verdicts-on-demand-re-review.md)).
- **Agent approvals that replace a required human approval** by default. Approving is opt-in, and the scaffold is block-only.
- **A "break glass" override command.** Overrides use GitHub's existing admin bypass.
- **PRs from forks.** See [Security and credentials](#security-and-credentials).

## Background and prior art

- **Cloudflare, "Orchestrating AI Code Review at scale"** (<https://blog.cloudflare.com/ai-code-review/>). Built on OpenCode. A coordinator agent runs specialist reviewers, PRs are sorted into size-based tiers, noise is filtered, a Severity rubric drives the outcome, and later pushes are re-reviewed against earlier findings. LARP follows this model for the Coordinator/Reviewer split, tiering, Excluded Paths, the scaffolded Verdict Rubric, and how Re-review handles previous Findings. Where LARP differs:
  - Cloudflare uses a remote control plane for model overrides. LARP does not, because all configuration must come from the Target Repository.
  - Cloudflare re-reviews on every push. LARP re-reviews only on request ([ADR 0003](adr/0003-gating-verdicts-on-demand-re-review.md)).
  - Cloudflare does not describe an eval loop. LARP has one.
- **Anthropic, "Solving code review at Anthropic"** (<https://claude.dev/blog/solving-code-review-at-anthropic/>). Anthropic reports that agent-author/agent-reviewer loops ran for 50+ rounds, and advises that an agent's approval should not replace a required human approval. These points shaped on-demand Re-review ([ADR 0003](adr/0003-gating-verdicts-on-demand-re-review.md)) and opt-in approvals. Its influence on the Eval is covered in [LARP Eval design](design-eval.md).

## Glossary

See [GLOSSARY.md](../GLOSSARY.md). This document uses those terms exactly. For example, it says **Reviewer**, never "subagent", and **Review Tier**, never "risk tier".

## Architecture overview

LARP is a versioned package that the Target Repository's workflows call. LARP pins an exact OpenCode version. The Target Repository pins an exact LARP version. OpenCode was chosen for two reasons:

1. We wanted to use an open-source harness.
2. OpenCode's server-first SDK can programmatically start concurrent child sessions, which the Coordinator needs in order to run Reviewers in parallel.

### Review flow

```mermaid
flowchart TD
    PR[Pull request event in Target Repository] --> WF[Target Repository GitHub workflow]
    WF -->|pinned LARP version, secret names| LARP[LARP]
    LARP --> RC[Load Review Config from Target Repository]
    RC --> EX[Drop Excluded Paths from diff]
    EX --> TIER{Choose Review Tier}
    TIER -->|any Sensitive Path changed| FULL[Full]
    TIER -->|thresholds| T[Trivial / Light / Full]
    FULL --> CO[Coordinator<br/>model per tier]
    T --> CO
    CO -->|spawn tier's Reviewers via OpenCode child sessions| R1[Reviewer A]
    CO --> R2[Reviewer B]
    CO --> RN[Reviewer N]
    R1 -->|Findings| CO
    R2 -->|Findings| CO
    RN -->|Findings| CO
    CO --> CONS[Deduplicate, re-categorise, filter Findings]
    CONS --> RUB[Apply Verdict Rubric]
    RUB --> POST[Post one consolidated review + Verdict]
```

## Review flow

1. A pull request event in the Target Repository triggers a workflow that calls the pinned LARP version. The workflow passes references to secret names, never the key values. Review happen on:
   - `opened`: review a PR opened as ready for review; skip drafts.
   - `ready_for_review`: review a draft PR when it becomes ready for review, if LARP has not already reviewed it.
   
   Do not trigger reviews on `synchronize` (pushes), `edited`, or `reopened`. Once a PR has been reviewed, further reviews require an explicit Re-review request made by comment ([Re-review](#re-review)), including after it returns from draft or is reopened.
2. LARP loads the root Review Config and any applicable directory Reviewer files from the PR's **base branch**, never from the PR itself. A PR that edits the Review Config is reviewed under the config it is changing, and its edits take effect only after it merges.
   - If the Review Config is missing or invalid, the run **fails open**. LARP posts a non-blocking comment on the PR explaining the failure, and human review takes over. There are no runtime defaults to fall back on ([ADR 0001](adr/0001-no-runtime-defaults.md)).
3. LARP removes Excluded Paths from the diff, then chooses the Review Tier (see [Tiering](#tiering)).
4. The **Coordinator** runs. The Review Config can give it a different model per tier (for example, a cheaper model on Trivial). It starts the Reviewers that the root Review Config assigns to that tier, plus any directory-specific Reviewers activated by the changed paths (see [Directory-specific Reviewers](#directory-specific-reviewers)).
5. Each **Reviewer** has one responsibility. Its prompt, model, and effort level come from the Review Config. It reads the patch for the files it is responsible for from the checkout, with Excluded Paths removed, and returns Findings, each with a Severity.
6. The Coordinator removes duplicate Findings, re-categorises them, and filters them. It then applies the Verdict Rubric and posts **one** consolidated review containing the Verdict. The Coordinator considers:
   - Evidence and confidence: retain Findings supported by specific code and a credible failure scenario. Discard speculative claims or assumptions the Reviewer has not checked.
   - Relevance: retain Findings introduced or materially worsened by the PR, including effects in unchanged code caused by changed callers or dependencies. Discard unrelated pre-existing Findings.
   - Actionability: retain Findings that explain the impact and identify a concrete location and a fix or next step. Discard vague advice.
   - Repository context: check Findings against the Target Repository's documented requirements and conventions. Do not discard a demonstrated defect merely because the PR describes it as intentional.
   - Duplication: combine Findings with the same root cause into one, preserving supporting locations and evidence. Set Severity from the combined evidence, not from the number of Reviewers reporting it.
   - Severity: re-categorise Findings against the Review Config's Severity definitions before applying the Verdict Rubric.

## Review Config

### Contents

The Review Config defines all repository-specific review settings. The Coordinator's filtering criteria are internal to LARP and are not part of this config. It contains:

- Models and effort levels, including the Coordinator's model per Review Tier.
- Reviewers: each one's responsibility, prompt, model, and effort, including additional Reviewers defined in directory-local YAML files.
- How many Reviewers run per Review Tier, and which ones.
- Review Tier thresholds (files changed, lines changed).
- Excluded Paths and Sensitive Paths.
- Severities (critical, warning, suggestion) and the Verdict Rubric.
- Verdict permissions: the **blocking mode** (blocking or advisory) and the approve opt-in.
- Eval settings, including the noise ceiling (see [LARP Eval design](design-eval.md)).
- Credential references, as secret names (e.g. `secrets.OPENROUTER_API_KEY`).

### Format, location, and schema

The root Review Config is defined at `.larp/review.yaml` in the Target Repository, and is loaded from the PR's base branch. Directory-specific Reviewers are defined in separate YAML files in the directories they cover. 

It has a top-level `schema_version` field. The pinned LARP version declares which schema versions it supports. Unsupported versions make the config invalid and will result in an error. LARP validates the parsed YAML against a versioned schema, then checks cross-field constraints. Models and other review settings are literal values in the config, not interpolated environment variables. Only credential references are resolved at runtime from named secrets; secret values are never stored in the config.

The full proposed starter Review Config is shown below. This is the file copied by `larp scaffold`, not a partial example. Field names, model choices, effort values, and Eval settings remain proposed until confirmed; the exact schema is not finalized. Model IDs are written directly into the config. The `${secrets.OPENROUTER_API_KEY}` reference names the GitHub secret whose value LARP resolves at runtime; this interpolation is limited to credential fields.

```yaml
schema_version: 1

credentials:
  openrouter:
    api_key: "${secrets.OPENROUTER_API_KEY}"

coordinator:
  trivial: {model: openrouter/openai/gpt-5-mini, effort: low}
  light: {model: openrouter/openai/gpt-5, effort: medium}
  full: {model: openrouter/openai/gpt-5, effort: high}

reviewers:
  correctness:
    responsibility: Functional correctness and regressions
    model: openrouter/openai/gpt-5
    effort: medium
    prompt: |
      Check changed behaviour and its callers for bugs and regressions.
      Support each Finding with a code location and failure scenario.
  security:
    responsibility: Security boundaries and sensitive data
    model: openrouter/openai/gpt-5
    effort: high
    prompt: |
      Check authentication, authorisation, input handling, and secret exposure.
      Trace a credible attack path before reporting a Finding.
  reliability:
    responsibility: Failure handling and operational reliability
    model: openrouter/openai/gpt-5
    effort: high
    prompt: |
      Check retries, timeouts, resource use, and partial failures.
      Explain the conditions and production impact of each Finding.

tiers:
  # Both limits must hold. Otherwise use the next larger tier.
  trivial:
    max_files: 20
    max_lines: 10
    reviewers: [correctness]
  light:
    max_files: 20
    max_lines: 100
    reviewers: [correctness, security]
  full:
    # Catch-all tier. Sensitive Paths also force this tier.
    reviewers: [correctness, security, reliability]

paths:
  excluded: ["**/package-lock.json", "**/generated/**", "**/*.min.js"]
  sensitive: ["src/auth/**", "src/payments/**", ".github/workflows/**"]

severities:
  critical: A defect with credible production or security impact requiring a fix.
  warning: A concrete concern whose impact depends on conditions or context.
  suggestion: A non-blocking improvement without demonstrated production risk.

verdict:
  blocking_mode: advisory
  approve: false
  rubric: |
    None or only suggestions: approve with comments.
    Warnings without production risk: approve with comments.
    Multiple warnings suggesting a risk pattern: minor issues, no approval;
    revoke LARP's earlier approval.
    Any critical Finding: block (request changes).
    Verdict permissions determine how the outcome is posted.

eval:
  enabled: false
  noise_ceiling:
    unit: findings_per_clean_case
    value: 0.5
```

### Directory-specific Reviewers

A directory can define additional Reviewers in a separate YAML file stored in that directory. These files are part of the Review Config and are loaded from the PR's **base branch**, just like `.larp/review.yaml`. A PR that adds or changes one takes effect only after it merges.

The directory-specific config file is named `.larp-review.yaml`. For example, `src/payments/.larp-review.yaml`. LARP runs the directory's Reviewers when at least one non-excluded changed file is in that directory or any descendant. Added and deleted files count. If files are renamed, LARP checks both the old and new paths. Directory Reviewers run on every Review Tier. Only one instance of the directory Reviewer runs. It receives its matching changes and access to relevant respository context. An invalid directory-specific config file simply adds no Reviewers.

Directory Reviewers should produce Findings relevant to their directory scope. The Coordinator consolidates those Findings with all other Findings.

Illustrative `src/payments/.larp-review.yaml`:

```yaml
schema_version: 1

reviewers:
  payment_integrity:
    responsibility: Payment correctness and financial invariants
    model: openrouter/openai/gpt-5
    effort: high
    prompt: |
      Review changes in this directory for duplicate charges, incorrect
      amounts or currencies, and inconsistent payment state transitions.
      Check idempotency and reconciliation across retries and partial failures.
      Support each Finding with a code location and a credible failure scenario.
```

### Ownership and scaffolding

- LARP has **no runtime defaults** ([ADR 0001](adr/0001-no-runtime-defaults.md)).
- A **scaffold command** copies a starter Review Config into the Target Repository once. After that, the Target Repository owns it. Improvements to the starter config do not reach repositories that have already scaffolded.
- The scaffold is comment-only and **advisory**: this means, by default, LARP will neither approve or block a PR. It will only comment on the PR. The Target Repository can configure it to approve, block, or both.

#### Scaffold command

The command is `larp scaffold`. After installing the exact LARP version the Target Repository intends to pin, run it from the repository root:

```sh
larp scaffold  # Create .larp/review.yaml and .github/workflows/larp-review.yaml.
```

The command creates the parent directories if needed and copies the full starter Review Config shown in [Format, location, and schema](#format-location-and-schema), plus a minimal GitHub workflow, as shipped with that exact LARP version. It validates the generated config and checks both destination paths before writing either file. If either already exists, it refuses to overwrite it and leaves both untouched. Existing directory Reviewer files and other workflows are unchanged. It does not create commits, open PRs, configure GitHub settings, or retrieve credentials.

The generated `.github/workflows/larp-review.yaml`:

- Triggers on the `pull_request` events `opened` and `ready_for_review`, and on `issue_comment` for an explicit Re-review request, skipping drafts and fork PRs. LARP's first-review check prevents a second automatic review when an already-reviewed PR returns from draft.
- Calls the exact LARP version used to scaffold. It grants `contents: read` and `pull-requests: write`, with other token permissions disabled.
- Passes the GitHub token and the named `OPENROUTER_API_KEY` secret through the runtime credential mechanism.
- Starts a first review only. A Re-review runs only when a human requests it with the comment command; the scaffold enables neither push-triggered Re-review nor blocking or approving.

The starter roster is **correctness** on Trivial, **correctness and security** on Light, and **correctness, security, and reliability** on Full. It uses literal OpenRouter model IDs, advisory blocking mode, approving off, and Eval disabled. Owners review and customize these values before merging the onboarding PR.

Onboarding still requires adding the named GitHub secret and appropriate CODEOWNERS coverage for the configs and workflow. The generated files must be committed and merged; scaffolding alone does not enable reviews or change repository protections.

Scaffolding is for initial setup only, not for propagating starter-config changes or upgrading existing configurations. Existing repositories adopt LARP releases through PRs that bump their pinned version. Any required config migration is reviewed in the same PR.

#### Validate command

Run `larp validate` from the repository root, using the same exact LARP version pinned by the workflow:

```sh
larp validate  # Check the current root config and all directory Reviewer files.
```

The command validates `.larp/review.yaml` and every `.larp-review.yaml` in the repository's current working tree.

Validation checks YAML syntax, supported `schema_version` values, allowed fields, required settings, and cross-field constraints such as Reviewer references and ordered tier thresholds. It also checks that models are literal values, credential references use the supported syntax, and directory files contain only permitted settings. It uses the same validation rules as runtime review, without supplying defaults. This command is read-only. It returns a non-zero exit status with diagnostics identifying the problem, or a zero exit status, listing the checked files.

### Version pinning

- LARP pins an exact OpenCode version.
- The Target Repository pins an exact LARP version.
- Review behaviour changes only through a PR in the Target Repository. That can be a Review Config edit, a Tuning PR (see [LARP Eval design](design-eval.md)), or a bump of the pinned LARP version.

## Tiering

- Three **Review Tiers**: **Trivial**, **Light**, **Full**.
- Two signals: files changed and lines changed, both counted after Excluded Paths are removed. Each signal maps to a tier, and **the higher of the two wins**.
- Thresholds are set in the Review Config.
- **Excluded Paths** are file patterns that are neither counted for tiering nor shown to Reviewers. Examples are lockfiles, generated code, and minified assets. This follows Cloudflare's approach.
- **Sensitive Paths** are directories where any change forces **Full**, whatever the size of the PR.
- If a path matches both lists, **Excluded wins**.
- The root Review Config defines which Reviewers run on each tier, and how many. Activated directory-specific Reviewers run in addition to this roster.

The starter thresholds and Reviewer roster:

- **Trivial**: at most 20 files and at most 10 lines changed. Runs **correctness**.
- **Light**: at most 20 files and at most 100 lines changed. Runs **correctness** and **security**.
- **Full**: the catch-all tier, used when neither smaller tier's limits both hold. Runs **correctness**, **security**, and **reliability**.

A PR takes the smallest tier whose file and line limits both hold, and **Full** otherwise. These are the values `larp scaffold` writes into a new Target Repository.

**Lines changed** counts additions **plus deletions**, as GitHub reports them per file.

## Findings, Verdicts, and gating

### Findings

A **Finding** is a structured record: consolidation, the Verdict Rubric, and the Eval all read the same fields. LARP validates the final set against the schema before applying the Rubric. Its fields are:

- **Title**: one line naming the defect, used as the comment heading.
- **Severity**: assigned by the Reviewer and reassigned by the Coordinator against the Review Config's Severity definitions. One of **critical**, **warning**, or **suggestion**.
- **Locations**: an ordered list of `path`, `line`, and `side`, where `side` is `LEFT` for a removed line and `RIGHT` for an added or context line. The first entry is the primary anchor. A merged Finding keeps every supporting location.
- **Rationale**: the defect and a credible failure scenario. This is the evidence the Coordinator's evidence and confidence check judges.
- **Fix**: a concrete fix or next step, if one can be suggested.
- **Reviewers**: the Reviewers that raised it, kept as provenance for the Eval and for auditing. A merged Finding lists every Reviewer.
- **ID**: assigned by LARP after consolidation and embedded in the posted comment, e.g. `larp:f-1a2b3c`. A Re-review reuses the ID when it recognizes the same root cause, which is how a fixed Finding's thread is resolved and a human-resolved thread is left alone.

Rendering:

- LARP posts **one review** per run. The body carries the Verdict, a count of Findings per Severity, and every Finding whose Locations all fall outside the diff, written as `path:line` with its Title and Rationale.
- Every other Finding is a **single inline comment** on that review, anchored to the first Location that falls inside the diff, and is not repeated in the body.
- On a Re-review, LARP reads the previous Findings and their IDs from the last review it posted on the pull request, so it keeps no state outside GitHub.

### Verdict Rubric

The **Verdict Rubric** lives in the Review Config. It maps the set of Findings, by Severity, to a **Verdict**. Only humans change it.

The scaffolded rubric:

| Findings | Verdict |
|---|---|
| None, or only suggestions | Approve (with comments) |
| Some warnings, no production risk | Approve with comments |
| Multiple warnings suggesting a risk pattern | Minor issues: no approval, and LARP revokes its own earlier approval |
| Any critical | Block (request changes) |

Only two outcomes change a pull request's review state:

1. a block is a **"request changes" review** and needs blocking mode enabled
2. an approve is an **approve review** and needs the approve mode enabled.

Every other outcome is a **comment review**, including an approve row when the Target Repository has not opted in and the revoke row when LARP has no earlier approval to dismiss.

**Production risk** and **risk pattern** are the Coordinator's judgments. It makes them after it has deduplicated, filtered, and reassigned Severity, because both tests need the consolidated set rather than one Reviewer's slice.

- **Production risk**: a retained **warning** carries production risk when its Rationale describes a failure that can reach production under conditions the pull request itself does not rule out. A failure that needs a test-only path, an excluded file, or an operator action outside the change does not. Severity reassignment comes first, so anything with demonstrated production risk has already been reassigned to a warning or a critical before this test runs.
- **Risk pattern**: two or more retained warnings that share a failure mode or root cause class, such as several unchecked error paths or repeated missing validation. A pattern is only visible after deduplication, which is why a Reviewer cannot raise one.
- When the Coordinator applies the pattern row, it names the pattern in the review body.
- A set of Findings that matches no Rubric row produces a comment review without approval.

### Gating and overrides

- The Review Config's **blocking mode** decides whether a Verdict can block merging. GitHub has no setting specifically for bot reviews, so the choice lives in the repository where it is versioned and covered by CODEOWNERS.
  - **Blocking:** a block Verdict is submitted as a **"request changes" review**.
  - **Advisory:** the same Verdict is posted as a comment and never blocks.
- To make blocking mode effective, the Target Repository must configure branch protection or rulesets on important branches (e.g. `main`):
  - **Require pull request reviews before merging.** Without this, a "request changes" review does not block.
  - **Restrict who can dismiss pull request reviews.** By default, anyone with write access, including the PR author, can dismiss LARP's blocking review.
- Overrides use GitHub's existing admin bypass. There is no "break glass" command.
- Approving is **opt-in** per Target Repository. It also requires the GitHub repository setting "Allow GitHub Actions to create and approve pull requests". An agent's approval should not replace a required human approval.

GitHub treats a "request changes" review as blocking only when required-review rules are enabled **and** the reviewer's token has sufficient repository access. So the workflow's token needs write access to pull requests, and onboarding should include a check: open a test PR, let LARP block it, and confirm that GitHub reports "Changes have been requested" as the unmet requirement when someone tries to merge.

### Stale Verdicts

Any push to a PR makes its current Verdict a **Stale Verdict** ([ADR 0003](adr/0003-gating-verdicts-on-demand-re-review.md)):

- A stale block **keeps blocking**.
- A stale approval **stops counting**.
- Only a Re-review replaces a Stale Verdict.

As a result, an author who fixes a blocking Finding must also request a Re-review before the PR can merge.

Both behaviours come from GitHub. A "request changes" review stays in force across pushes. Repositories that opt in to approving must enable "Dismiss stale pull request approvals when new commits are pushed", which makes a stale approval stop counting.

## Re-review

- **On demand only.** A human requests it. Pushes never trigger it automatically. The reason is to avoid runaway agent-author/agent-reviewer loops (Anthropic reported 50+ rounds on one PR) ([ADR 0003](adr/0003-gating-verdicts-on-demand-re-review.md)).
- The Review Tier is **recalculated on the whole PR's current diff**.
- The Re-review receives the **previous Findings**:
  - A Finding that has been fixed has its thread resolved automatically when the Target Repository grants `contents: write`; without that grant a human closes the thread (see [Token permissions](#token-permissions)).
  - A Finding that has not been fixed is emitted again.
  - A thread a human resolved stays resolved, unless the issue has materially worsened.
- The Re-review issues a new Verdict, which replaces the Stale Verdict.
- **Requested by comment.** A human comments `/larp re-review` on the pull request. The workflow listens for GitHub's `issue_comment` event, which fires for pull request comments, and starts a run only when the comment begins with that command.
- **Who may request one:** the pull request author and anyone with write access. Any other commenter is ignored, with no reply and no reaction, so an outsider cannot spend the repository's model budget or add noise to the pull request.
- An accepted request is acknowledged with a reaction on the command comment.

For a thread a human has already resolved, **materially worsened** is the Coordinator's judgment. The Coordinator is the only agent that sees both the previous Findings and the Re-review's consolidated set. This happens when:

- the new Finding has a higher Severity than the Finding the human resolved.
- the same root cause now appears outside the Locations the resolved Finding named.
- the fix that made the resolution valid has been reverted, or no longer covers the failure.
- the failure scenario is now reachable under conditions the earlier review ruled out.

Otherwise the thread stays resolved. When the Coordinator reopens one, it names the condition that held and cites the change that shows it.

## Resilience

A review that cannot complete must never gate a pull request. The only way LARP blocks is by submitting a "request changes" review, so a run that never submits one cannot block. These rules keep it from blocking by accident, and keep it from approving to compensate.

- **Timeouts**: One budget per Reviewer and one for the run: 10 minutes per Reviewer, 20 minutes overall, after which every remaining session is aborted. A session that produces no output within 60 seconds is treated as dead and stopped.
- **Retry only retryable errors**: A retryable provider error (429, 503, or a timeout) gets one bounded retry inside the budget. An auth error, a context overflow, an aborted session, or invalid structured output from a Reviewer is not retried
- **Degradation is communicated**: A run where every Reviewer fails posts a comment review, with no Verdict, stating the failure. A run where some Reviewers fail posts the Findings from the rest, names the Reviewers that did not return, and posts no Verdict. An incomplete set does not approve, and an infrastructure error must not block. Nothing is ever posted as "request changes" because a provider was unreachable.
- **A failed Re-review doesn't dismiss previous Reviews**: The stale Reivew stands and the failure comment says so, so the author knows to request another Re-review once providers are healthy. Admin bypass remains the override.

## Security and credentials

- The Review Config refers to **GitHub secret names** (e.g. `secrets.OPENROUTER_API_KEY`). Keys are never stored in the repository.
- Approving needs the Target Repository's "Allow GitHub Actions to create and approve pull requests" setting. Repositories that stay block-only do not need it.
- Verdicts can be overridden only through GitHub's admin bypass.
- **PRs from forks are not supported.** GitHub does not give secrets to workflows triggered by fork PRs, so LARP cannot call models for them. Contributors to a Target Repository should open PRs from branches in that repository. Supporting forks is possible, but this design does not cover it.

### Token permissions

LARP needs only two permissions for general use:

- `contents: read`: to check out the base branch and write the filtered patch set for Reviewers to read.
- `pull-requests: write`: to post the one review, reopen and reply in threads, and add the acknowledgement reaction to a `/larp re-review` command.

Every other permission is `none`, declared explicitly in the workflow file. The checkout runs with `persist-credentials: false`, so the token is not left in the checkout's git configuration for a Reviewer to read.

For LARP to also resolve review threads, it also needs `contents: write`. A Target Repository that wants a fixed Finding's thread closed automatically needs to also grant this permission .Without that, LARP cannot close the thread, and closing a fixed Finding's thread is left to a human. Branch protection should be used to prevent `contents: write` from being abused.

### Prompt injection

Reviewers and the Coordinator read content the pull request author controls: the diff and the code comments in it, the title and description, and commit messages. Files they open for context are equally untrusted, and a pull request that edits the Review Config adds attacker-written prompt text to the diff, though LARP loads its config from the base branch and never uses the PR's version.

LARP treats all of that as data:

- **Diffs are files, not prompt text.** LARP writes the patch set, with Excluded Paths removed, into the checkout, and each Reviewer reads the patches for the files it is responsible for. The largest untrusted surface never enters a prompt, which also bounds its token cost and removes the truncation problem.
- **Nonce-delimited containers.** Where an agent is handed untrusted text anyway, LARP wraps it in a container whose closing delimiter carries a value generated per run, such as `<<<END mr_body 5f3c9a>>>`. Content is inserted verbatim and never entity-escaped: escaping rewrites the code under review, so a Reviewer would quote `&lt;` back at the author, and an HTML-injection bug would be harder to see precisely because it was escaped. A per-run nonce needs no denylist of tag names and cannot be forged by content written before the run started.
- **Policy outside the containers.** What an agent is told to do, and the Review Config, never share a message with attacker-controlled text. LARP never assembles its instructions from repository content.
- **Read-only capabilities.** Reviewers get file reads and search, no credentials in their environment, and no network. The Coordinator's only write is posting the review. A container cannot stop a model from obeying what it reads, so these limits bound what an injected instruction could achieve.
- **Findings are re-checked.** Consolidation retains a Finding only when specific code supports it, so a Reviewer talked into a Finding with no code behind it loses it.

An injection attempt is gradable: an Eval Case built from a pull request whose diff tries to suppress a real defect, paired with that Expected Finding, scores whether the Review Config recovers it.
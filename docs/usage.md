# Usage

[Back to the README](../README.md)

## Roles

The [role and review-tier reference](../plugin/skills/orchestrate/references/review.md) owns exact models, effort and review depth. Opus coordinates and accepts; a fresh Opus session builds and integrates every class. Neon (`gemini-4-neon`, through a host session on a Gemini route) is the diff reviewer and runs the affected tests; without a Gemini route Astra takes that review and Sol becomes the second reviewer where one is needed. Astra reviews the design of security, money and data work once before build, gives each slice of that class a second independent diff review and advises on irreversible decisions. No model reviews its own build. Terra tests live after the first slice and runs acceptance, operating-system and installer QA through Farcall. An optional Haiku agent handles non-GUI routine checks. Use the fewest workers: one may implement and integrate. Review depth follows the effect of the change; a trivial edit does not need the same chain as a migration.

These are workflow instructions, not runtime enforcement. Explicit reviewer choices remain supported. Missing execution metadata is unknown, a confirmed mismatch stops dispatch, and unknown worker outcomes require Farcall recovery. [Ownership and precedence](../plugin/skills/orchestrate/references/ownership.md) keep host/project skills from creating a second workflow.

## Keep context small

Keep worker/reviewer chat reports in plain language, result first, without invented abbreviations; prose at most five sentences, lists within 15 lines: exact commit, outcome, test evidence, blockers, risks/decisions and artifact path. Full logs/traces remain in worker artifacts. Do not routinely reread the complete diff or every artifact after separate review; unresolved evidence requires targeted follow-up, never blind acceptance. Summaries still accumulate in parent context. Write long briefs/messages once to a file and pass its path; use Farcall `prompt_file` for long worker tasks. Read targeted ranges and filtered search results, while still reading required instructions.

Optionally delegate status collection, log inspection and routine waits to Haiku with explicit checkpoints, a deadline and evidence paths. Use one bounded script or blocking wait, not repeated coordinator steps. Farcall calls still wait directly; neither agent polls pending workers.

Terra UI smoke checks include a named viewport and no unintended element extending beyond it or horizontal overflow. Document intended scroll regions; screenshots alone do not prove the assertion. Both smoke and routine checkers record expected/actual outcomes, failed assertions and missing access. They write evidence only and never fix product code. Green smoke does not constitute acceptance; Terra-high owns acceptance QA. Spot-check the first medium smoke runs with a separate high acceptance session on the same cases, revision, runtime and data. If medium finds substantially fewer issues, return smoke to high and record why. This initial comparison does not require duplicate full checks on every run.

Keep authoritative task state in repository/planning files. [Coordinator continuity](coordinator-context.md) prefers same-session compaction with verified identity, child ownership and result delivery, followed by checkpoint reconciliation. Replacement is a separate guarded operation; no fixed token thresholds or daily replacement. Stream counts are adjustable guidance; status is pulled from result files, with notifications only for STOP, decisions or acceptance-ready results. Optional compaction/cache settings are documented for the user; the coordinator does not execute `/autocompact` or edit configuration.

## Setup

Install Split Orchestrator & Farcall's `codex-worker` as shown in the README. Use Farcall with `run` & `run_batch` support; check the installed adapter version and its contract. Follow its [installation guide](https://github.com/regenrek/farcall-mcp/blob/main/docs/installation.md). Node 24+, a signed-in Codex CLI & access to the requested model are required.

```sh
CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS=0 MCP_TOOL_TIMEOUT=7200000 \
  claude --model claude-opus-5-6 --effort high
```

Coordinator rules load at session start only when `SPLIT_ORCHESTRATOR_ROLE=coordinator` is set, or the role is unset or empty and the project has a run record `artifacts/<run-id>/run.md`. Any other nonempty role (for example `SPLIT_ORCHESTRATOR_ROLE=worker`) gets no coordinator rules. Set the environment before launching the session. The plugin cannot retrofit completion waiting into an already running session. An interrupted call must be reconciled before retrying; never launch duplicate work or replace the wait with model-driven polling.

For Claude in Chrome, add `--chrome` & connect the extension before the run. Other configured browser tools can be used if they can drive the real application/backend. Check the target device, URL, ports & test data first. Terra browser smoke, Electron testing and acceptance QA need actual tools in their separate sessions; do not assume access from the parent connection. Verify access in each assigned session. Missing access leaves checks open; agree an alternative with the user instead of silently changing tools or permissions. QA needs an isolated checkout and runtime state, with reproducible start/reset commands and test data.

Each implementer gets its own local clone with installed dependencies (plan several GB per worker); at close, the run removes what it created under the cleanup rules and keeps evidence & resume records.

Keep `artifacts/` ignored.

## Task prompt

Use `/split-orchestrator:orchestrate` followed by the task & constraints. Plan approval is explicit in the short README prompt. The skill respects existing approval rather than asking again.

```text
/split-orchestrator:orchestrate Build <feature> in <repository>.
Constraints: <scope, product behavior and environment restrictions>.
Propose a short plan with observable acceptance criteria and wait for approval.
Use the fewest workers needed, with isolated checkouts and explicit ownership.
Give one builder session integration responsibility.
For UI or substantial multi-worker work, have fresh Terra QA verify the integrated result and persisted state.
Report separate-review findings, coordinator acceptance, evidence and unresolved criteria.
No push, main merge, deployment or publishing without approval.
```

The full [orchestration skill](../plugin/skills/orchestrate/SKILL.md) covers failure/retry/conflict behavior, shared ownership, the minimal end-to-end path & acceptance. The [Farcall reference](../plugin/skills/orchestrate/references/farcall.md) covers call arguments, permissions, settings evidence, batch waiting & exact-session corrections.

## Update

```sh
claude plugin marketplace update split-orchestrator
claude plugin update split-orchestrator@split-orchestrator
```

New sessions load the updated plugin. Running coordinators need the explicit updated reviewer choice and [review contract](../plugin/skills/orchestrate/references/review.md) supplied as a bounded instruction before their next review; installation alone does not prove they applied it. Do not restart or replace them just for this update. Version 0.4.0 makes Opus the builder for every class, Neon the diff reviewer that runs the tests (Astra without a Gemini route), keeps Astra on security, money and data designs and second reviews, and points the session rules to the role table. Version 0.3.19 moves the Astra default to `gpt-6.3-astra`. Version 0.3.18 adds a second, independent diff review per slice in the security / money / data class and moves the Sol and Astra defaults to `gpt-6.2-sol` and `gpt-6.2-astra`. Version 0.3.14 moves acceptance QA and browser/Electron smoke from Sol to Terra (`gpt-6.1-terra`), keeps QA on test accounts and data only, and gives committing workers local clones instead of worktrees. Version 0.3.12 starts QA together with the diff review so both feed one correction, and requires sourced QA expectations and wakes at stated finishes. Version 0.3.11 makes Astra the diff reviewer for Opus-built non-UI work where the tier requires diff review, lets the diff reviewer run the affected tests itself, adds an art-content class, counts only product corrections as rounds and adds checks for lost completion notices and duplicate starts. Version 0.3.10 moves Astra's review before the build and adds plain-language reports, local-first checks and a bounded reserve. Version 0.3.9 makes Opus the diff reviewer, adds one Astra final review for security/money/data and a decision ledger, and makes Haiku optional. Version 0.3.4 moves full-diff review to its own session and keeps coordinator acceptance targeted. Version 0.3.3 adds host-aware continuity, durable checkpoints and batched notifications. Version 0.3.2 routes all browser/Electron checks to Sol and limits Haiku to non-GUI checks. Version 0.3.1 introduced concise context/file handoffs. Version 0.3 adds separate Sol QA, concrete stateful acceptance cases and evidence tied to the final integrated commit. See the [acceptance contract](../plugin/skills/orchestrate/references/acceptance.md).

## Upgrade from 0.1

Version 0.2 replaces the Sonnet-subagent workflow. Update both marketplace plugins & start a new session; an existing session retains old instructions.

If you installed the old optional bb custom-instruction block, remove it with the [bb cleanup helper](../hosts/bb/README.md). Remove old herdr `split-worker` profile/default entries you added for this plugin; the [herdr notes](../hosts/herdr/README.md) describe the new setup. This repository does not edit your host or user configuration automatically.

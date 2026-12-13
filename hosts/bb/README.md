# Split Orchestrator in bb

Install Split Orchestrator & Farcall's Codex worker on the machine running Claude Code, as in the [main README](../../README.md). Start a new Claude Code thread with `claude-opus-5-5`, high, and the [parent wait settings](../../docs/usage.md#setup). For UI tasks, verify browser control in the actual Terra QA session; a parent connection is not inherited.

Optional: start BB Codex threads with `--service-tier fast` if you want the fast tier; Split records the tier actually used.

The coordinator dispatches Codex roles through Farcall and starts the role table's native roles (Opus builder, Neon reviewer) as native sessions. Any other explicitly chosen native delegation path inside a host stream is a scoped user or project choice, not an implementation fallback; record it before dispatch under [transport scope](../../plugin/skills/orchestrate/references/ownership.md#transport-scope). Never use a host thread or native worker to reroute a pending, failed or unknown Farcall attempt.

## Load the canonical workflow

Split owns orchestration; Farcall owns its installed transport contract. Project `AGENTS.md` files add project commands, owners and criteria. Do not install a second orchestration skill with copied role, effort, review or restart rules. [Rule ownership](../../plugin/skills/orchestrate/references/ownership.md).

In Claude Code, invoke `/split-orchestrator:orchestrate`. Coordinator hooks are a loading aid, not proof of role or successful workflow adoption. Other BB providers may not discover Claude plugin skills. A small host adapter can locate `split-orchestrator@split-orchestrator` in `~/.claude/plugins/installed_plugins.json`, record `version`, `gitCommitSha` and `installPath`, then read `skills/orchestrate/SKILL.md` and its referenced files at that path. Do not copy their contents into global skills. Reading the contract does not prove the other provider can execute it: verify actual role, tools, approvals and continuity; report missing capabilities instead of changing models or spawning another coordinator automatically.

New sessions discover updated skills. For running coordinators, send the revised source/revision and affected contract before their next dispatch; installation alone is not adoption proof. Do not restart or replace running sessions for this update.

## Coordinator continuity

Optional host guidance: prefer compaction in the existing coordinator thread only after verifying that the installed provider preserves its identity, child ownership and delivery. Keep a checkpoint and reconcile task/delegation/result records afterward. Do not compact while a direct Farcall wait is pending.

Re-parenting host-managed children is unsupported by this workflow for now: authorization/ancestry checks across transfer have not been verified. Same-root placement or a changed sidebar tree does not establish permissions, completion delivery or recovery. Any future supported transfer must cover descendants and queued/late notices as well as newly completed direct children.

Before replacing a coordinator, stop dispatch, finish direct waits and session-bound children, persist results and reconcile outstanding records. If this cannot be done safely, continue in place where supported, or leave the checkpoint and report the limitation. No new threads or re-parenting commands are prescribed here. See the [host-independent contract](../../plugin/skills/orchestrate/references/coordination.md).

## Optional native Codex waits

For separately chosen workflows using native Codex subagents, explicitly call `collaboration.wait_agent(timeout_ms=1800000)`. This host guidance does not replace Split Orchestrator's Farcall transport, model/reviewer defaults or skill runtime.

The wait is interruptible by events and user input. While only waiting, do not replace it with loops of sleeps, clock checks, file reads or status queries. Handle actual messages, errors, user input and independent work normally. An empty long timeout is not an error: if the worker is still running, wait again with the explicit long timeout.

Optional local setup in `~/.codex/config.toml` for Codex versions supporting these settings:

```toml
[features.multi_agent_v2]
enabled = true
min_wait_timeout_ms = 300000
default_wait_timeout_ms = 1800000
```

Replace an existing `multi_agent_v2 = true` under `[features]`; do not keep both the boolean and the table. Alternatively, use this single inline-table value under the existing `[features]` header instead of the table above:

```toml
multi_agent_v2 = { enabled = true, min_wait_timeout_ms = 300000, default_wait_timeout_ms = 1800000 }
```

Keep other settings unchanged. Shorter waits are clamped to the minimum, not rejected. The minimum alone only reduces short-wait loops; the default applies when `timeout_ms` is omitted. Keep the explicit long timeout in the workflow. The plugin does not edit this configuration. Hot reload in running sessions is not guaranteed; do not restart running jobs just to apply it.

Reported native smoke tests: Codex CLI 0.161.0 held one wait for 380.39 seconds with zero parent responses during the quiet interval, then woke on child completion. User steering interrupted a wait after about 80 seconds on CLI 0.161.0 and 0.160.1; both tests confirmed clamping from 60000 to 300000 ms. These are bounded observations, not a 30-minute soak, end-to-end coverage of every bb version or measured production savings.

## Remove the old 0.1 child-thread rules

If you previously used this repository's optional installer, its global instruction block can still redirect work to the retired native-worker setup. The helper now only removes that marked block, preserving other instructions. Preview first; `--apply` writes the change.

```sh
hosts/bb/install.sh
hosts/bb/install.sh --apply
```

It does not install new global instructions. Start a new coordinator session after cleanup. The plugin hook & skill are the workflow source.

The local checks exercise cleanup against a fake bb CLI. Actual Farcall waiting, model settings & browser access must be checked in the intended host session; local packaging checks do not prove them.

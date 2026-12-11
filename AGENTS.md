# Claude-Mem architecture rules

<!-- shared-rules:start -->
## Shared rules for every AI agent (v3, 2026-12-10)
Applies to Claude Code (work + personal), Claude desktop, Gemini CLI, Antigravity, Perplexity Computer, Vreach agents
and the phone agent Gandalf. Source: `Biggby\Agent Rules\RULES.md`; don't edit this block here, edit the source and
run its sync. If a project section below conflicts with this block, this block wins unless that section is headed
"Project override" and says why.

### 1. Who may do what
| Action | You, in a live session with Grayson | Vreach Board / Autopilot / phone (unattended) |
|---|---|---|
| Read, edit, run commands, tests and builds inside this project folder | yes | yes (full access, like a live session) |
| Commit | yes, with a message matching the HANDOFF.md entry | yes, only the files changed for the card; Approve accepts it, Reject drops it if not pushed |
| Push to this repo's own remote | yes, at the end of the session (even if unfinished) | yes, after the tests pass |
| Force-push, rewrite history, delete branches or tags | **no** (ask first) | **no** |
| New dependency | yes, note why in HANDOFF.md | yes, same note; the Reviewer flags it |
| Paid API calls (company card: Claude API, OpenAI, paid Gemini) | ask first, with an estimate | only via Vreach's approval queue (auto only for Haiku ≤ $0.05) |
| Publish, release, store upload, send a message, merge a PR, create accounts/repos | ask first | **no** |
| Edit `~/.claude*/settings.json`, install plugins, change security settings | **no**: tell Grayson the exact steps | **no** |
| Restart apps or servers | yes, except MeetingRec while it may be recording | Vreach's own restart only |
| Work outside this project folder | only what the task needs, and say so | **no** |

### 2. Never, in any tracked file, commit, HANDOFF.md or prompt sent elsewhere
- Keys, tokens, passwords, cookies (they live in a `.env` next to the script; `.env.example` lists names only).
- Store data, sales numbers, customer or employee personal data, or Grayson's personal details.
- Inputs/outputs (Excel, CSV, PDF, exports, logs): local only, git-ignored. Licensed art (e.g. FF6 sprites) stays
  in the hub, never in git or an APK.

### 3. Every session
1. Read AGENTS.md and HANDOFF.md first, then say the goal and next step in 2-3 lines.
2. One feature or fix per session; match the existing style and folders.
3. Before stopping (or when credits run low): update HANDOFF.md (what changed, next steps, open issues), then commit
   and push per the table above. Create HANDOFF.md if missing (Current state, Next steps, Open issues, Session log).
4. Apps: raise the version on every release (versionCode/versionName or the `vreach.app.json` version), copy every
   newly created or updated app build (debug or release) into `G:\My Drive\Apps` named with its updated version number
   (e.g. `<AppName>-<version>.apk`), and say so.
5. Test before claiming done; say plainly what was not tested.

### 4. Instruction files
- `CLAUDE.md` is one line, `@AGENTS.md`; `GEMINI.md` is one line, `@./AGENTS.md`. Never expand or replace them;
  project notes go in AGENTS.md (below this block) or HANDOFF.md.
- A pre-commit hook enforces section 2 and this section. Don't bypass it (`--no-verify`) unless Grayson says to.

### 5. Content
- Evidence in plans, playbooks and reports: BIGGBY data or FBC insights only; never cite AI tools as sources.
- "REA" means the morluto/rea tool. The phone agent is named Gandalf.
- Shader / floating-point / overflow math: check it with the `ucas` MCP server when connected, and note it.
- Shared preferences (services, Android framework, desktop UI): `G:\My Drive\Vreach Hub\reference\preferences\`.
<!-- shared-rules:end -->

Read [the observer lifecycle contract](docs/architecture/observer-lifecycle.md)
before changing capture, queueing, retries, provider dispatch, or recovery.

- The local observer is a stateful reducer, not a durable job consumer.
- Live observation, file-edit, and summary inputs must not be persisted for
  automatic replay. Use the common live handoff and `SessionMessageBuffer`.
- Quota exhaustion and authentication failures discard pending inference
  inputs, except for a trusted pre-inference CMEM credit refusal with an
  immediate live handoff as specified in the observer lifecycle contract.
  A quota reset, login, restart, timer, or a later successful store
  never authorizes backfill, and paused work is never resumed on such proof.
- Keep active buffering bounded. Do not add another batching queue, retry
  store, startup sweep, or platform-specific recovery loop.
- Preserve the paid-send budget and completed-observation deduplication.
  An ambiguous request must not acquire a fresh budget by changing its path.
- Original transcripts, raw source evidence, saved memories, receipt IDs,
  and synchronization of already-saved records are distinct from inference
  work. Do not delete them to clear a queue or make them trigger paid replay.
- Recovery must be a separately specified, explicit workflow with a matching
  source position and observer state. A last observation ID, delivery receipt,
  byte offset, or collection of pending fragments alone is not a checkpoint.
- Integration and community fixes must obey the same rules. Tests proving
  that a queue drains are insufficient; test that an outage cannot create
  later, unrequested inference spend.

Read [the state rules](docs/architecture/state-machines.md) before adding or
changing a status, phase, stage or mode that a person or an agent can see.

- Such a state has one definition. Types, request checks, label tables and
  tests import it; none of them types the values again.
- Word each state for people in a `Record<State, …>`, so a new state fails the
  typecheck until every screen has words for it.
- Delete a state that is written and never read. Do not add a state-machine
  library or a transition framework.

Run relevant behavioral tests, the root TypeScript check, and the bundle build.
Never call a source-only change shipped: installed clients execute the bundles.

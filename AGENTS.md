# Claude-Mem architecture rules

<!-- shared-rules:start -->
## Shared rules for every AI agent (v9, 2026-12-25)
Source: `Biggby\Agent Rules\RULES.md` (edit there, then run its sync; never edit this block in place). A project
section below overrides this block only under a heading "Project override" that says why.

### 1. Who may do what
| Action | You, in a live session with Grayson | Vreach Board / Autopilot / phone (unattended) |
|---|---|---|
| Commit | yes, with a message matching the HANDOFF.md entry | yes, only the files changed for the card; Approve accepts it, Reject drops it if not pushed |
| Push to this repo's own remote | yes, at the end of the session (even if unfinished) | yes, after the tests pass |
| Force-push, rewrite history, delete branches or tags | **no** (ask first) | **no** |
| New dependency | yes, note why in HANDOFF.md | yes, same note; the Reviewer flags it |
| Paid API calls (company card: Claude API, OpenAI, paid Gemini) | ask first, with an estimate | only via Vreach's approval queue (auto only for Haiku ≤ $0.05) |
| Publish, release, store upload, send a message, merge a PR, create accounts/repos | ask first, except releases on private repos (3.7) | **no**, except releases on private repos (3.7) |
| Edit `~/.claude*/settings.json`, install plugins, change security settings | **no**: tell Grayson the exact steps | **no** |
| Restart apps or servers | yes, except MeetingRec while it may be recording | Vreach's own restart only |
| Work outside this project folder | only what the task needs, and say so | **no** |

### 2. Never, in any tracked file, commit, HANDOFF.md or prompt sent elsewhere
- Keys, tokens, passwords, cookies (they live in a `.env` next to the script; `.env.example` lists names only).
- Store data, sales numbers, customer or employee personal data, or Grayson's personal details.
- Inputs/outputs (Excel, CSV, PDF, exports, logs): local only, git-ignored.

### 3. Every session
1. Read the top of HANDOFF.md first, then say the goal and next step in 2-3 lines.
2. One feature or fix per session; match the existing style and folders.
3. Before stopping (or when credits run low): update HANDOFF.md (what changed, next steps, open issues), then commit
   and push per the table above. Create HANDOFF.md if missing (Current state, Next steps, Open issues, Session log).
4. Apps: any change that adds a feature or changes how the code fundamentally works must raise the version, in the
   same commit and before building (Android: `versionName` and `versionCode`). Minor fixes and UI corrections don't
   need to. Show the version in the app. Copy every new build (debug or release) to
   `G:\My Drive\Apps\<AppName>-<version>.apk` (or the app's file type), and say the version and what changed.
5. Test before claiming done; say plainly what was not tested.
6. Android testing: before using a phone or emulator, take a turn on the shared phone line:
   `py "C:\Users\Grayson\Biggby\Agent Rules\phoneq.py" run --minutes N -- <command>`, or `join --minutes N --task "..."`,
   `wait ID`, `done ID` for hands-on use. It checks ADB for a connected phone first (none: an emulator) and lines you up with
   every other chat in every tool, short tests first. On ASK (long wait), ask Grayson if an emulator will do; unattended,
   keep calling `wait ID` (he answers in Vreach). Use only the device it gives you (`adb -s`); never stop or wipe an
   emulator, or kill an adb server, that you didn't start. In a sandbox, run it outside, like adb.
   Always finish with `done ID` (`run` does it): that starts a check every 10 minutes that puts the phone to sleep once no
   chat has used it, and nobody has touched it, for 10 minutes. Don't put it to sleep yourself while others may need it.
7. Private GitHub repos, live or unattended: when a build is finished (tests pass, and no troubleshooting or fixes are still open),
   release it without asking. Update README and HANDOFF.md, commit, push, then `gh release create v<version>` on that
   commit, titled `<App> <version>`, with the built file attached and short notes on what changed (repos with several apps:
   `android-v<version>`). First check that `gh repo view --json visibility` says PRIVATE; public repos: ask. Never replace an
   existing release: raise the version. Skip it, and say so, if the build holds secrets, store data, or files the project
   keeps out of git.

### 4. Instruction files and content
- `CLAUDE.md` stays the one line `@AGENTS.md` and `GEMINI.md` the one line `@./AGENTS.md`; notes go in AGENTS.md
  or HANDOFF.md. A pre-commit hook enforces this and section 2; no `--no-verify` unless Grayson says so.
- Evidence in plans, playbooks and reports: BIGGBY data or FBC insights only; never cite AI tools as sources.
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

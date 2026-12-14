---
name: rotate
description: >-
  Rotate this Claude Code session into a fresh context window, or save and restore working state. /rotate writes and commits HANDOFF.md, opens a successor claude window that resumes from it and closes this one; /rotate auto [N] arms auto-rotation at N tokens. /rotate save [title] writes a checkpoint, /rotate restore [name] loads one, /rotate list [--all] lists them, /rotate resume-all opens one window per open checkpoint. Use for /rotate, /checkpoint, /context-save, /context-restore, /resume-checkpoints, 'rotate', 'fresh context window', 'hand off to a new session', 'context is getting long', 'save my progress', 'checkpoint this', 'where was I', 'resume where I left off', or a [session-rotate] hook message. Prefer rotation to auto-compaction when the work must continue.
---

# /rotate

Moves the current session to a fresh context window without losing the thread. It is the AI CEO's
rotation (`~/.claude/scripts/ceo-watchdog/`), generalised so any session can do it on demand,
with no watchdog or registration step.

Why rotate rather than compact: the compaction summary is lossy in exactly the places that matter.
It drops exact ids, verbatim user constraints and in-session crons, and the next window then has
to re-derive them. A handoff written while the full window is still in view keeps all of it.

Modes, taken from the arguments:
- no argument, or `now`: rotate now (steps 1–5 below).
- Every interactive session is armed at 330K on startup by `hooks/session-autoarm.mjs` (Ariel
  2026-11-05), so `auto` only matters for a different threshold, and `off` opts a session out.
  That hook also alerts if `autoCompactWindow` drifts from 350000 at the top level or on any model.
- `auto [tokens]`: arm auto-rotate for this session, then stop. Run
  `node ~/.claude/skills/rotate/scripts/rotate.mjs arm --at <tokens>` (default 330000; the
  autocompact window is 350K). From then on the `session-rotate` hook injects a reminder at that
  size, and when it does, run this skill in "now" mode. Arming carries over to the successor
  session automatically. `off` disarms it (`rotate.mjs disarm`), and `status` shows armed sessions
  and recent rotations.
- save [title], restore [name or number], list [--all], resume-all [--dry-run|--project <slug>|--limit N|--include-old]: lightweight checkpoints with no new window. Read references/save-restore.md and follow it.

Every `rotate.mjs` call has to run from this session's own tool shell. It reads `CLAUDE_PID` and
`CLAUDE_CODE_SESSION_ID` from there, so it can't run from a subagent.

## Rotate now

### 1. Finish the current atomic step
Complete the step in progress, or stop it at a clean point. Don't start anything new: whatever
starts now gets split across two windows.

### 2. Write the handoff
Location:
- Inside a project git repo: `<repo root>/HANDOFF.md`. Update the existing file and don't
  clobber it. Keep its useful history and put a fresh "Start here" at the top. If the file is
  an index (it carries the `handoff-index` marker, about 60 lines, detail in `progress/<slug>.md`),
  refresh the index and write your detail to `progress/<slug>.md`; never append a long dated
  UPDATE section to the index. See the two layouts in `references/handoff-template.md`.
- Otherwise (cwd is `C:\Users\ariel`, `~/.claude`, or not a repo):
  `~/.claude/handoffs/<YYYY-MM-DD>-<first 8 of session id>-rotate.md`.

Follow `references/handoff-template.md` (read it now). Every section is required. Write "none"
rather than dropping a section, because an empty section tells the reader something and a missing
one doesn't. Before writing, collect:
- **CronList**: every session cron, with its exact prompt. Also any /loop that is running.
  Session-scoped jobs die with this window, and these lines are the only way they come back.
- **Background agents/tasks** still running: what each one is doing, and its worktree/branch.
  They run inside this claude.exe and can't move to the new window, so this window now stays
  open until they finish (the closer waits up to 6 h, then writes
  `~/.claude/state/rotate/<token>-agents.md` with each agent's state, report and uncommitted
  files). The successor collects their reports with `rotate.mjs agents <token> --wait` and must
  never relaunch them. Background Bash tasks are not waited for; finish or note them.
- **The user's constraints, quoted verbatim**, including instructions relayed from peer
  sessions. This is the section compaction mangles most.
- **Verified facts with their evidence** (ids, hashes, URLs, counts), plus **unverified claims**
  labelled as unverified.

Write it for a reader with zero context. Test: could a fresh session take the correct next step
from "Start here" alone?

### 3. Commit it (repo case)
`git add HANDOFF.md && git commit -m "handoff: rotate <topic>"` (index layout: `git add HANDOFF.md progress`). The commit gate and auto-push
hooks apply as usual, so report the push line truthfully. Commit only the handoff (plus work that
is already finished). Don't sweep half-done edits into the commit. Name them in the handoff
instead. `rotate.mjs` refuses to run on a handoff that has uncommitted changes, is stale (over
45 minutes old), is under 400 characters, or has no "Start here" section. Fix the cause rather
than working around the check.

### 3b. Account for every ask (the dropped-request gate)
`launch` refuses to rotate while any ask Ariel made in this session (a question, a request, or a "yes" to an
offer) has no disposition. Run the check first, from this session's shell:
```
node ~/.claude/skills/rotate/scripts/dropped-guard.mjs check
```
For each UNMATCHED line, do it now, or record it:
- `commitments.mjs add "<what>" --ask <uuid> --waiting "<on what>"`
- `dropped-guard.mjs mark <uuid> done --evidence "..."`
- `dropped-guard.mjs mark <uuid> task <slug/id>`
- `dropped-guard.mjs mark <uuid> dropped-by-ariel "<his words>"`
- `dropped-guard.mjs mark <uuid> not-an-ask "<why>"` (only for a classifier mistake)

The gate fails open on any error. `ROTATE_GUARD_OK=1` bypasses it; the bypass is logged and the asks
become one commitment. After 3 refusals in a session the gate gives way the same way. Messages Ariel sends the
old window after launch are written by the closer to `<token>-late.md`, plus a commitment, for the
successor. Full detail: `references/dropped-guard.md`.

### 4. Launch the successor
```
node ~/.claude/skills/rotate/scripts/rotate.mjs launch --handoff "<handoff path>" --name "<this session's name>" --cwd "<working dir>"
```
`--name` is the session's display name (the name peers see in ListAgents), or a short topic if it
has none. The new window gets "<name> (rotated YYYY-MM-DD HHMM)". The script:
- pre-accepts folder trust for the cwd. An unanswered "trust this folder?" prompt hung the CEO's
  unattended rotation on 2026-10-07.
- opens a new Windows PowerShell console running the profile's `claude` function (Opus,
  `--dangerously-skip-permissions`, ANTHROPIC_API_KEY stripped). Its first prompt tells it to run
  `rotate.mjs arrived <token>`, read the handoff, and re-create crons and loops before any other
  work.
- starts a hidden, detached closer. Once the successor runs `arrived`, the closer kills this
  `claude.exe` and its console window. It only kills the window if that window is a plain shell,
  never VS Code, the Desktop app or Windows Terminal. If the successor never arrives within 20
  minutes, this window stays open.

Use `--dry-run` to write the launcher and print the plan without launching anything.

### 5. Tell the user, then stop
One line: rotating, the handoff path (and commit), and the new window's name. After that, start
no new tool work. This window closes itself within seconds of the successor checking in, or,
if background agents are still running, once they finish. While it waits, an agent's completion
notification may arrive here: do not act on it (no review, merge, commit or reply). The
successor owns it. Answer in one line that the successor has it, and stop.

## If you are the successor
The resume prompt covers this, but in order:
1. `rotate.mjs arrived <token>` first. Until it runs, the old window stays open. If it lists
   running agents, start `rotate.mjs agents <token> --wait` in the background and take their
   reports from it; never relaunch them. If it lists messages Ariel sent the old window after
   launch, they are yours: answer each one. The closer also records them as a "Late messages"
   commitment pointing at `<token>-late.md`, which includes any that arrive later; close it when
   they are all handled.
2. Read the handoff in full, then the files it points to.
3. Re-create every job under "Session crons to recreate" with CronCreate, and restart the /loops.
4. Treat "Unverified claims" as unverified, and check "In flight" items before building on them.
5. Tell the user in one line that the rotation landed, then continue the next step.

## Notes
- The AI CEO session keeps its own watchdog-driven rotation (`ceo-rotate.mjs`, `register.mjs`).
  In the registered CEO session, don't use this skill. Run its own
  `node ~/.claude/scripts/ceo-watchdog/request-rotate.mjs` instead. The watchdog relaunches a CEO
  whenever the registered pid dies, so a /rotate there would leave two CEOs running. For the same
  reason `session-rotate` never nudges the registered CEO, even though it is auto-armed.
- Keeping HANDOFF.md current at milestones, not only at rotation time, is what makes any rotation
  or compaction cheap.
- Log: `~/.claude/logs/rotate-YYYY-MM.log`. State: `~/.claude/state/rotate/`.

## Folded procedures (formerly subagents)

- **handoff-writer**: a long multi-step session to write a `HANDOFF.md` in the repo root so the next session can pick up without re-onboarding. Also use at milestone commits to capture the current state before context may compress. Read `references/handoff-writer.md`.
- checkpoint, context-save, context-restore, resume-checkpoints (folded 2026-11-18): now the save/restore/list/resume-all modes above.

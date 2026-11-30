---
name: handover
description: Hand this session's work over to a fresh Claude Code session — write the session notes and a short opener file that names this session so the new one can message it, and print the line to paste into a new tab. Use when the context window is getting full or a new phase of work starts.
argument-hint: "[topic, e.g. ui-qol-round5]"
disable-model-invocation: true
---

# Handover to a fresh session

The user runs this when a session is getting full (aim for ~60–70%, not the limit) or a new phase starts. The goal:
the next session starts with everything it needs, and this session stays reachable for ONE round of steering
questions.

This pairs with the orchestrator pattern: delegating legwork to subagents keeps the main session's context small, so
a handover is a planned step at 60–70% full, not an emergency.

Topic for file names: `$ARGUMENTS` (if empty, derive a short kebab-case topic from the work, e.g. `ui-qol-round5`).

Write for a cold reader who has none of this conversation. Plain English. No secrets, tokens or passwords, except
local-only test logins the user has already agreed to keep (say they're local).

## 1. Make this session reachable
- Find this session's own name: call `ListAgents` — its first line says "This session is <name>" (every session
  has one, e.g. `myapp-3f`). Use that name in the opener below. No renaming is needed; the user doesn't have to do
  anything here.

## 2. The handover folder — always `<repo root>/handover/`, git-ignored
- The repo is the one this session's work is about (`git rev-parse --show-toplevel` from the project folder). The
  folder is always `<repo root>/handover/` — one per repo, never named after a topic.
- Keep it out of git without touching tracked files: if `git check-ignore -q handover/` says it is not ignored, add
  the line `/handover/` to `<repo root>/.git/info/exclude` (local-only; never edit the committed `.gitignore` for this).
- First handover in a repo: create the folder. If older handover notes for this project live elsewhere, mention them
  to the user rather than moving them yourself.
- Record the folder in the project's auto-memory (step 5) so later sessions read it from there instead of searching.

## 3. Write or update the session notes — `SESSION-<YYYY-MM-DD>-<topic>.md`
If a session file for this work already exists, append a dated section instead of starting a new file. Cover:
- **State:** each repo's branch, HEAD, committed / pushed / uncommitted (check `git status` and `git log` yourself —
  never from memory). Local DB/data changes (migrations run locally, test data, probe users).
- **Done:** what was built, one line each, with the key files or classes.
- **Decisions:** every product ruling the user made, marked settled ("don't re-ask").
- **Next:** what's left, with the user's decisions for it and any open questions still to ask.
- **Traps:** anything learned the hard way (bugs found, tooling gotchas, resource limits).
- **Deploy notes:** migrations, manual steps (e.g. service restarts), release steps.
- **Where things are:** screenshots, scratch files worth keeping, the to-do source (e.g. a notes file or issue list).

## 4. Write the opener — `OPENER-<topic>.md` (keep it to ~30 lines)
```
You're picking up <project> work for the user: <one line>.
<State in one or two lines: committed/pushed status, "don't push without the user's go".>

## Read before replying
1. <path to the SESSION file> — state, decisions, next steps.
2. <to-do source, if any> — unchecked = to do, checked = done; tick items off as they're accepted.
3. <project rulebook: AGENTS.md / CLAUDE.md> and the docs for each area before touching it.

## How the user works
<3–6 bullets: the working loop, resource rules, commit/push rules, update style — point at auto-memory for the rest.>

## First reply — one turn for steering
The session that did the previous work is still open as `<name from step 1>`.
1. Check git state and read the files above.
2. Draft your plan and list anything unclear.
3. Send the plan and your questions to `<name>` in ONE SendMessage, and tell the user you've done so.
   Use its answer as steering; the user's word wins.
```

## 5. Update auto-memory
- Update (or create) the project memory entry for this work so its one-line pointer in `MEMORY.md` names the new
  OPENER file by its full path (`<repo root>/handover/OPENER-<topic>.md`). Keep `MEMORY.md` lines short — it only
  loads the first ~200 lines / 25 KB.
- Save any new standing preference the user gave this session as its own feedback memory.

## 6. Tell the user
End with a short message:
- Any uncommitted work (or confirm everything is committed) and anything not pushed.
- The line to paste into a NEW tab:
  `Read <absolute path to OPENER file>`
- A reminder: answer the new session's one steering message from this tab, then close this tab to stop it costing
  tokens.

When the new session's steering message arrives, answer it in one SendMessage reply (facts you've checked marked as
such), then stop.

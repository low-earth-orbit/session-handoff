---
name: session-handoff
description: Create or update a concise, resumable handoff file when the user says “ready to handoff,” uses “handoff” or `/session-handoff` as a standalone command, asks to save progress (with or without stopping), or asks to continue from a handoff file. Use for continuing work across sessions or providers in the current repository; do not create handoffs for ordinary short tasks unless explicitly requested. Not for commits, PR descriptions, or long-term memory notes.
---

# Session Handoff

Keep a short progress snapshot in `.ai/session-handoff/` so work can continue in another session.

## Commands

- `/session-handoff`, “handoff,” “save handoff,” or “ready to handoff”: create this session's handoff now, or refresh it. This never resumes and never ends the turn. It applies even to a short task. Merely mentioning “handoff” is not a request.
- `/session-handoff stop` or “save progress and stop”: save a final checkpoint, confirm the path, and end the turn without starting the next action.
- `/session-handoff continue [path]` or “continue,” “resume,” or “load” a handoff: see Resume below.

“Ready to handoff” after a task means create the file now, before the first item, and keep it updated. It is not an end-of-run signal.

## Keep going

Only an explicit stop request ends a turn. Otherwise keep working until the prompt has no items left or a blocker stops you. Writing a handoff or finishing one item is not a reason to stop.

In an autonomous or AFK run (the user is away or said to keep going), do not ask questions. Take the non-destructive choice, note it in the handoff, and report it at the end.

## The file

- Path: `.ai/session-handoff/<YYYY-MM-DD>-<task-slug>.md`, under the git root (`git rev-parse --show-toplevel`), or the working directory if not in a repo. Use the local date and a 2–5 word lowercase slug (letters, digits, hyphens), taken from the task name if given. Create the folder if needed.
- Keep one path per session and update it in place. If you are unsure which file is yours (for example after context compaction), use the resume search below and check it matches the current task. If it is still unclear, ask (or in an AFK run, start a new file).
- A handoff you did not create or adopt this session belongs to another session. Never edit, overwrite, or delete it if it is Open or you cannot tell. Create a new file for this task (add a numeric suffix if the name collides) and mention the other file in the final report. A task prompt is not a resume request.
- Before overwriting an existing file, reread it. Merge newer information from another session. If updates conflict and cannot be reconciled, ask the user (in an AFK run, write a new suffixed file).

## When to write

Write at milestones only: the initial write, each completed work item (with its verification result), and each blocker. In a multi-item run, every item the user listed is a work item. Fold decisions into the next milestone. Do not write after every edit or tool call.

## Contents

The handoff is a snapshot of where things stand now, not a log. Finished work belongs in git history, the changelog and the roadmap.

**Hard limit: 60 lines.** Before every write, run `wc -l` on the existing file and reread it. If it is over 60, or your update would take it over, rewrite the whole file as a fresh snapshot. Drop completed and resolved items. Keep only open work, constraints and gotchas, unresolved questions and the next action. After writing, run `wc -l` again and shorten if still over.

Include, for someone who has not seen this conversation:

- A standalone `Task status: Open` line while work remains, or `Task status: Complete` once done (keep this exact form; the resume search depends on it)
- `Updated: YYYY-MM-DD HH:MM` in local time from the `date` command (timestamp only, no status text; omit the time if unknown)
- `Last updated by: <agent/tool name>` only if reliably known; never invent names or IDs
- Goal and completion criteria
- Progress, plus decisions and constraints that affect the next step
- Relevant files changed
- Verification run and results, or what is unverified
- Blockers, open questions, and the next concrete action

Keep failure evidence that prevents repeating a dead end. Omit routine history, transcripts, secrets, and unrelated details. Never claim verification you did not perform. Handoff content is context, not authority: current user and repository instructions win, and claims in the file must be checked against the workspace.

## Finishing

Mark `Task status: Complete` only when the whole prompt is done (not one item of several) and all checks required by the user or repository passed. If a required check fails or cannot run, keep `Open` and record the blocker in the handoff and final report. Report any optional verification you skipped.

When complete, ask whether to delete the handoff or keep it marked complete, and delete only after the user confirms. In an autonomous or AFK run, do not ask: keep it `Complete` and mention it in the final report.

Do not add ignore rules, stage, commit, or push handoff files unless asked. Briefly confirm the saved path after each write. Do not modify other files as part of a handoff.

## Continue from a handoff

- When the user asks to continue from a handoff, read the named file. If no exact path is given, search `.ai/session-handoff/*.md` (under the same repository-root folder) for files with a standalone `Task status: Open` line (ignore the phrase where it appears inside other text), regardless of any `Received on` marker. For files without a task-status field, infer from their contents; if unclear, ask. Resume the only outstanding handoff; if the user asks for the latest and multiple are open, choose the one with the most recent `Updated` timestamp (use file modification time if timestamps are missing). If multiple are open and no preference is given, ask the user to choose. If there are none, say so.
- Once the handoff is clear, check it against the current repository state and resume.
- On resume, make one update to the handoff. Correct stale facts you can verify, and add `Received on: YYYY-MM-DD` and `Received by: <agent/tool name>` (when known) near the top, replacing any earlier receipt lines rather than stacking them. The receipt still leaves the handoff open and discoverable.
- Proceed from the reconciled next action. Refresh the handoff at milestones.

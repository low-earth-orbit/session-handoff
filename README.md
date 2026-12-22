# Session Handoff

Session Handoff saves a concise progress file so a new Claude Code or Codex session can pick up ongoing work. Handoff files live in `.ai/session-handoff/` inside the project you’re working on.

## Install

Run the command for your tool in a terminal. These commands install the skill for your user account on this machine.

### Claude Code

```sh
mkdir -p "$HOME/.claude/skills" &&
  git clone https://github.com/low-earth-orbit/session-handoff.git "$HOME/.claude/skills/session-handoff"
```

Open Claude Code in your project and invoke `/session-handoff`. For a project-only install, use `.claude/skills/session-handoff` as the clone destination. [Claude Code skill locations](https://code.claude.com/docs/en/skills#choose-where-skills-live)

### Codex

```sh
mkdir -p "$HOME/.agents/skills" &&
  git clone https://github.com/low-earth-orbit/session-handoff.git "$HOME/.agents/skills/session-handoff"
```

Open Codex in your project and invoke `$session-handoff`. For a project-only install, use `.agents/skills/session-handoff` as the clone destination. [Codex skill locations](https://developers.openai.com/codex/skills#where-codex-loads-local-skills)

## When to use it

Use a handoff when:

- The conversation has grown long or prompt-cache benefits have expired, and restating the full history would be expensive.
- A session may end because of a limit or interruption, and you want the latest checkpoint available to resume.
- You want to continue in a new session or switch providers while keeping the same repository work available.

The skill cannot detect cache expiry or write after a session has stopped. For interruption recovery, create or update a handoff while the session is still active; the file is refreshed at later milestones.

## Commands

| Say | Effect |
| --- | --- |
| `/session-handoff`, “handoff,” “save handoff,” or “do this task; ready to handoff” | Create this session's handoff now, or refresh it. It never resumes and never ends the turn. |
| `/session-handoff stop` or “save progress and stop” | Save a final checkpoint, confirm the path, and end the turn. |
| `/session-handoff continue [path]` or “continue from handoff” | Continue from a named file, or from the one open handoff. |

In Codex, use `$session-handoff` instead of `/session-handoff`. To name the file, add a task name: “Save a handoff as API migration.”

After a task, “ready to handoff” means the file is created before the first item and updated as each item finishes. It is not an end-of-run signal. Only an explicit stop request ends a turn; otherwise the session keeps working through your prompt.

The file is `.ai/session-handoff/YYYY-MM-DD-<task-slug>.md`, kept under 60 lines. It is written at milestones only: the start, each completed item (with its verification result), and each blocker.

## Continue in a new session

The skill searches for open handoffs. If there is one, it resumes immediately. If there are several, it asks which one, or takes the one with the most recent `Updated` timestamp if you ask for the latest.

The new session checks the handoff against the repository, makes a one-time edit to record the receipt and fix stale facts, and refreshes the file at milestones.

## Autonomous runs

If you say you are away or tell the session to keep going, it does not stop to ask questions. It takes the non-destructive choice, records it in the handoff, and reports it at the end.

A handoff from another session is never edited, overwritten, or deleted. If it is open, or the session cannot tell, the session creates a new file (with a numeric suffix if the name collides) and mentions the other file in its report.

## What the file contains

The handoff records the task status, current progress, important decisions and constraints, relevant files, verification results (including anything unverified), blockers, and the next action. It includes the last updater and receiving agent/tool when those names are known.

Keep secrets and unrelated conversation out of the file. Handoff text is context for the task; current user and repository instructions still take precedence.

## When the task is done

The skill marks the handoff complete when the whole task is done and all required checks pass. If a required check fails or cannot run, it keeps the handoff open and records the blocker. It then asks whether to keep or delete the file, and deletes only after you confirm. In an autonomous run it does not ask: it keeps the file marked complete and says so in the final report.

Git visibility is your choice. The skill does not change `.gitignore` or stage, commit, or push handoff files.

## Expected savings

A concise handoff can reduce the context a new session needs compared with replaying a long conversation, especially when the prior discussion is much larger than the handoff. It does not preserve or extend a prompt cache, and it does not guarantee lower total token use or cost: writing and reading the handoff and checking the repository also use context. The benefit is greatest after a long session and may be small for a short task.

## License

This project is licensed under the [MIT License](LICENSE).

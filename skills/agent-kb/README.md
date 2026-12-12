# agent-kb

A skill that gives coding agents a project-level knowledge base, and keeps it up to date with what actually worked.

Agents repeat the same trial and error across sessions. Instruction files cover conventions, but not "this query times out unless you filter by X first" or "field Y is empty in production, use Z". `agent-kb` stores that knowledge as short markdown entries in the project. It records which approach worked, which failed and why, and how to check the entry still holds. Agents read the relevant entries before a task. You add new learnings at the end of a session, after reviewing them.

Works with any agent tool that supports the [Agent Skills](https://agentskills.io/) format, such as GitHub Copilot, Claude Code and OpenAI Codex.

## How it works

- **The KB** is a folder in the project: an `INDEX.md` with one line per entry, plus an `entries/` folder.
- **The read protocol** is a short block in an instruction file. It tells agents to open the index at the start of in-scope tasks and to load only matching entries. Nothing else is loaded by default.
- **The skill** sets up the KB (`init`) and proposes additions from a chat (`capture`). It writes only what you approve. Agents never edit the KB on their own.

```
work -> capture -> review and approve -> next agent reads it -> entry confirmed, fixed, or retired
```

## Install

Put the `agent-kb` folder in a skills location your tool reads:

| Tool | Project (shared with the repo) | Personal (all your projects) |
|---|---|---|
| GitHub Copilot | `.github/skills/agent-kb/` | `~/.copilot/skills/agent-kb/` |
| Claude Code | `.claude/skills/agent-kb/` | `~/.claude/skills/agent-kb/` |
| OpenAI Codex | `.agents/skills/agent-kb/` | `~/.agents/skills/agent-kb/` |

Use a personal install if the KB will be personal (git-ignored). To keep a personal install in sync with this repository, link the folder instead of copying it:
- macOS/Linux: a symlink.
- Windows: a directory junction (`mklink /J`).

If your tool doesn't list the skill as a slash command, add a one-line prompt file that tells the agent to follow the `agent-kb` skill. For Copilot in VS Code that is `.github/prompts/agent-kb.prompt.md`.

## Usage

| Command | What it does |
|---|---|
| `agent-kb init` | Sets up the KB in the current project. Asks: shared or personal, KB path, and which instruction file gets the read protocol. The read rule starts broad; captures narrow it to the task families the KB actually covers. |
| `agent-kb` or `agent-kb capture` | Reviews the current chat, checks how much history is visible, and lists tasks with an evidence level (verified, user-confirmed, unverified). It asks about gaps, offers to re-verify older results, then proposes new entries, section edits, instruction changes, or scope changes for your approval. Works the same in today's chat and in chats from before the KB existed. |
| `agent-kb help` | Shows modes and the current KB status. |

### First run in a project

1. Install the skill.
2. Run `agent-kb init` and approve the setup.
3. Pilot `agent-kb capture` on two old chats you remember well. Check that the agent's account of each chat matches your memory.
4. Run `agent-kb capture` in 10 to 15 recent chats where tasks took several attempts.
5. Start a fresh chat with a matching task and confirm the agent opens the index and the entry.

## What goes in the KB

**In:**
- Approaches that worked on recurring tasks, with exact commands, query shapes and limits.
- Failed approaches and the reason each failed.
- Non-obvious facts about the system or its data.

**Out:**
- Coding conventions (they belong in instruction files).
- Anything a capable agent would get right first time.
- Unverified ideas.
- Sensitive or client data.

Entries that keep getting confirmed eventually graduate out of the KB: into a script, a skill, a test, or an instruction rule.

## Files

```
agent-kb/
  SKILL.md                      Skill instructions (modes, rules, proposal format)
  README.md                     This file
  assets/
    INDEX.template.md           Starting index
    entry.template.md           Entry template
    read-protocol.md            Block that init adds to an instruction file
  references/
    process-guide.md            Setup, the loop, maintenance, troubleshooting
    design-rationale.md         Design decisions and their sources
```

## Status

Draft. Not yet validated on a first fill from past chats and several weeks of use. Expect changes to `SKILL.md` after the first pilot.

## Background

The design draws on Agentic Context Engineering (ICLR 2026), the compound engineering approach, GitHub Copilot Memory, and an ETH Zurich study on AGENTS.md files. The study found that generated context files lowered agent success, while short, human-reviewed ones helped. See [`references/design-rationale.md`](references/design-rationale.md).

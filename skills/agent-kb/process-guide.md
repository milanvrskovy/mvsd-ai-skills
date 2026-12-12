# Agent KB: process guide

How to set up and run the agent knowledge base in a project. For people first; agents read it only when asked how the loop works.

## What it is

- **The KB.** A folder of short markdown entries plus an `INDEX.md`. Each entry records how to get a recurring task done in this project, or a fact about the org or its data. It also records what failed and how to check the entry still holds.
- **The read protocol.** A block in an instruction file. It tells agents to read the index at the start of matching tasks and to open only relevant entries.
- **The `agent-kb` skill.** It sets up the KB (`init`) and adds verified learnings from a chat after you approve them (`capture`).

The aim is fewer attempts on recurring tasks, especially data analysis and tooling work, where instruction files help least.

### What it is not

- **Not a place for conventions.** Rules about how code should look belong in the instruction files.
- **Not a log.** Only verified, reusable, non-obvious knowledge goes in.
- **Not loaded by default.** Agents load only the index, and only for tasks in scope.

## Setting up a new project

1. **Install the skill** where your agent tool finds it:
   - Copilot: `.github/skills/agent-kb/` (shared), or your personal skills location (personal).
   - Claude Code: `.claude/skills/agent-kb/` or `~/.claude/skills/agent-kb/`.
   - A personal KB needs a personal install, or an excluded `.github/skills/agent-kb/`.
2. **Run `agent-kb init`.** Answer three questions:
   - shared or personal;
   - KB path;
   - which instruction file gets the read protocol.

   Approve the proposed files. The read rule starts with a broad scope ("multi-step task"). Captures propose a narrower, accurate scope once the KB has entries, so you don't have to predict your task types up front.
3. **Fill from past chats.** Open 10 to 15 recent chats where tasks took several attempts and run `agent-kb capture` in each. Capture works the same in old and new chats; it handles the age of each result itself. Review every proposal, and expect to skip a lot.
   - **Pilot on two chats first**, picked because you remember what happened in them. Compare the agent's context check and inventory with your memory. If it misses tasks or calls compacted history "full", fix the skill before running the rest.
   - **Answer the gap questions.** The agent asks whether unverified tasks worked. Your memory fills what the transcript lost; "don't know" drops the task.
   - **Accept "Nothing usable".** It's a valid result, not a failure. Long chats are often compacted, so the best material usually comes from the most recent ones.
   - **Take the verify-now offer** when the environment allows it. An old approach that still passes its check today is worth more than one dated six months back.
4. **Check the read protocol works.** Start a fresh chat with a task that matches an entry, and confirm the agent opens the index and the entry. If it doesn't, the read rule is too vague or sits in a file the agent doesn't load.

## The loop

| Step | Who | When |
|---|---|---|
| Read the index, load matching entries, run their Verify step | Agent | Start of an in-scope task |
| Report a failing entry and stop following it | Agent | When an entry's approach fails |
| Suggest a capture | Agent | End of a task that took several attempts |
| Run `agent-kb capture` | You | When the agent suggests it, or when you notice repeated trial and error |
| Approve, edit, or reject proposals | You | During capture |

Capture right after the task, while the chat still holds the full history. A capture in a long, compacted chat misses the early attempts.

## Maintenance

- **Failing entries** are fixed or marked `stale` in the next capture that sees the failure.
- **Confirmations.** Each capture that sees an entry used successfully bumps `last_verified` and `confirmations`. This is how you know an entry earns its place.
- **Graduation.** At 3 or more confirmations with no recent content changes, an entry is a candidate to leave the KB:
  - repeated mechanical steps become a script;
  - a multi-step workflow becomes a skill;
  - a recurring bug becomes a test or lint rule;
  - a convention becomes an instruction-file rule.

  Remove or shorten the entry once the replacement exists.
- **Scope.** Each capture compares the read rule's scope with the task families in the index. It proposes widening the scope when a new family appears, and replacing the broad starting scope once there are 5 or more entries. Expect the first scope proposal while filling from past chats.
- **Pruning.** No scheduled pruning until the index passes about 40 lines. Then review entries with zero confirmations that are older than a few months, and delete what nobody used.

## Checking that it works

After 2 to 4 weeks, check:
- Do agents open the index on in-scope tasks without being reminded?
- Do recurring tasks take fewer attempts than before?
- Are entries getting confirmations, or is the KB write-only?

If entries are never loaded, the problem is usually naming (entries named by technique, not goal) or a scope that is too narrow. Widen it by hand or in the next capture. If entries are loaded but don't help, they're probably too generic; tighten the non-obvious filter.

## Tool notes

- **Ignored files and search.** VS Code search, and often agent search tools, skip git-ignored files. The read protocol therefore points to exact paths. Keep it that way for a personal KB.
- **Personal KB with a committed instruction set.** Put the read-protocol block in your personal instruction file, not in the committed `AGENTS.md`. Teammates won't have the folder.
- **Manual trigger.** If your Copilot version doesn't expose skills as slash commands, add a prompt file (`.github/prompts/agent-kb.prompt.md`, run as `/agent-kb`) that tells the agent to follow the agent-kb skill. Exclude it too if the KB is personal.
- **Built-in tool memory** (Copilot Memory, Claude Code auto memory) can run alongside the KB. It is tool-specific and not reviewed. Don't rely on it for knowledge you want to keep.

## Reusing in another project

The skill folder is generic. The KB content belongs to the project and never travels with the skill. For a new project: install the skill, run `init`, and run `capture` in past chats. Don't copy entries from another project's KB. Org facts and recipes are specific to the org they came from, and client content may not be yours to reuse.

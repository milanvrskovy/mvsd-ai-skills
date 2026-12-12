---
name: agent-kb
description: Maintain a local, project-level knowledge base (KB) of verified task recipes and org/data facts that coding agents read before recurring tasks. Use when the user invokes "agent-kb", "kb-capture", "capture to kb", "add this to the knowledge base", "what should we save from this chat", or "set up the agent knowledge base". Modes - init (set up the KB in a project), capture (default; extract verified learnings from the current chat and propose KB changes), help. Do not use to answer questions from the KB; agents read it through the project's instructions.
---

# Agent KB

A small, file-based knowledge base inside a project. Agents read it before recurring tasks, so they repeat what worked and skip what failed. This skill sets it up (`init`) and adds verified learnings from a chat (`capture`). Agents never write to the KB outside this skill.

Read `references/process-guide.md` if the user asks how the loop works. Read `references/design-rationale.md` only if the user asks why the skill works this way.

## Modes

| Invocation | Mode |
|---|---|
| `agent-kb`, `agent-kb capture`, "capture to kb", "what should we save from this chat" | `capture` (default) |
| `agent-kb init`, "set up the agent knowledge base" | `init` |
| `agent-kb help` | `help` |

## Rules for every mode

1. **No writes without approval.** Show the exact changes, numbered. Write only what the user approves.
2. **Verified only.** Record what worked in this chat and was checked: output inspected, query returned the expected shape, deployment succeeded. Leave out hypotheses, suggestions nobody ran, and approaches abandoned before they were tested.
3. **No client data.** No record IDs, names of people, customers or suppliers, credentials, or values from query results. Object names, field API names, command shapes and query shapes are fine.
4. **Non-obvious only.** If a capable agent with the project's normal instructions would get it right first time, don't record it.
5. **Failures are content.** A failed approach with the reason it failed is as valuable as the working one.
6. **Edit, don't regenerate.** Change only the affected section of an existing entry. Never rewrite a whole entry; rewriting loses detail over time.
7. **Be specific.** Keep exact commands, flags, API names, limits and error messages. Don't summarize them into general advice.
8. **Keep it lean.** The chat may already be close to its context limit. Read only `INDEX.md` and the entries that might match. Don't load `references/` unless asked. If context runs short, propose fewer items rather than shorter ones.

## Locating the KB

The KB location is defined in the read-protocol block that `init` placed in an instruction file. Find it by searching the project's instruction files (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `*.instructions.md`, and any personal instruction file the user names) for the marker `<!-- agent-kb:start -->`. The block names the KB path.

- Open KB files by exact path. A personal KB is git-ignored, and workspace search tools often skip ignored files.
- If no block is found, say so and offer to run `init`.

## Mode: init

1. **Check for an existing KB.** If the marker exists, report its path and stop.
2. **Ask the user, in one message:**
   - Shared (committed with the repo) or personal (git-ignored)?
   - KB path. Default: `docs/agent-kb/`.
   - Which instruction file gets the read-protocol block. Shared: the main committed file, usually `AGENTS.md`. Personal: the user's git-ignored personal instruction file. A personal KB must not be referenced from a committed file, because teammates won't have it.

   Don't ask about task scope. It is set from the KB's contents once captures have run (see "Scope check" under capture).
3. **Propose:**
   - Create `<path>/INDEX.md` from `assets/INDEX.template.md` and an empty `<path>/entries/` folder.
   - The block from `assets/read-protocol.md`, with `{{KB_PATH}}` filled in and `{{TASK_SCOPE}}` set to the starting scope: "multi-step task (anything beyond a single, obvious edit)". Reading a small or empty index costs almost nothing, so starting broad is cheap. Show where the block goes.
   - For personal: add `<path>/` to `.git/info/exclude`. This keeps it ignored without touching the team's `.gitignore`. Use `.gitignore` only if the user prefers it.
4. **Apply** what the user approves.
5. **Tell the user the next step:** run `capture` in recent chats that had a lot of trial and error, to fill the KB from past work.

## Mode: capture (default)

1. **Context check.** Before anything else, report in three lines:
   - **History:** full, or partly compacted. Signs of compaction: a summary instead of early turns, references to work you can't see, tool calls without their output.
   - **Age:** the date range of the work, if the chat shows it. Otherwise "unknown".
   - **Usable:** yes, or no with the reason.

   This works the same in a chat from today and a chat from before the KB existed. Age matters per task (steps 2, 5 and 11), not per chat.
   Stop with "Nothing usable: <reason>" if no task took more than one attempt, or if all such tasks fall in the compacted part.
2. **Inventory.** List each distinct task attempted in the visible history. For each, give its outcome (worked, failed, or abandoned), the date of the evidence (or "unknown"), and an evidence level:
   - **Verified:** the chat shows proof, e.g. tool output with the expected result, a successful deploy or test run, a query returning the expected shape.
   - **User-confirmed:** the user said it worked, e.g. "that works", "deployed", "numbers match".
   - **Unverified:** it looked right, but the chat shows no proof.
3. **Ask about the gaps.** In one message, ask the user about:
   - promising tasks that are unverified or partly hidden by compaction: did they work, and what is missing?
   - evidence dates that are unknown.

   The user was there and often remembers what the transcript lost. Treat their answers as user-confirmed, or drop the task. Don't guess.
4. **Filter.** Apply rules 2 to 4, counting verified and user-confirmed as verified. For each task left, extract:
   - the goal, in one line;
   - the approach that worked;
   - failed approaches, each with its reason;
   - gotchas;
   - how to verify the result.

   Then **separate by reach.** For each gotcha and fact, ask whether it would still hold for a different task in the same project, e.g. another integration, another object, another report.
   - **Yes:** it is a fact about the system (a framework, a shared object, the data, a tool's behaviour in this environment). Propose it as its own `org-fact` entry, or as an addition to an existing fact entry that covers the same subject. The recipe keeps only what is specific to its task and links to the fact in `related`.
   - **No:** it stays in the recipe.

   Don't create fact entries for general knowledge that a capable agent already has. The non-obvious rule still applies.
5. **Re-verify older evidence.** Tools, the system and the data change. For tasks whose evidence is older than this session, offer to run the Verify step now if this session can (a query, a command, a file check). A passing check makes the item verified as of today. A failing check drops the item, or becomes a "Failed approaches" line if the reason is clear.
6. **Check KB usage.** If an entry was used in this chat:
   - It worked: propose bumping `last_verified` and `confirmations`.
   - It failed: propose a fix, or `status: stale` with a one-line reason.
7. **Match against the KB.** Read `INDEX.md`. For each item, decide:
   - update an existing entry (name the section);
   - new entry;
   - skip, with the reason.

   When an item matches an existing entry, merge it:
   - add new failed approaches and gotchas;
   - replace the working approach only if this item's evidence is newer;
   - never drop content already in the entry.

   Apply the reach check from step 4 to every existing entry you open here too. If a recipe holds facts that apply beyond its task, propose a SPLIT: move them to a fact entry (new or existing) and add the link. A split moves content; it never deletes it.
8. **Check the instructions.** If an item is a convention about how code or config should look, propose an edit to the relevant instruction file instead of a KB entry. Never duplicate instruction content in the KB.
9. **Graduation.** Flag entries with `confirmations` of 3 or more and no recent content changes as candidates to become a script, skill, test, or instruction rule. Propose; don't do it.
10. **Present** the proposal in the format below and wait for approval. Mark each item with its evidence level and date.
11. **Write** what is approved:
    - New entries from `assets/entry.template.md`.
    - Add or update their lines in `INDEX.md`.
    - Set `last_verified` to the date of the evidence, or today if re-verified in step 5. If the date is still unknown, use today and add `source: date of original work unknown` under the frontmatter.
12. **Index size.** If `INDEX.md` passes about 40 entry lines, propose grouping it under task-family headings.
13. **Scope check.** Find the read-protocol block and compare its task scope with the task families that `INDEX.md` now covers. A family is a group of entries sharing a kind of work, e.g. "data exports", "deployment errors", "test data setup".
    - **Widen.** If an approved entry belongs to a family the scope doesn't cover, propose adding it.
    - **Narrow.** If the scope is still the starting value and the index has 5 or more entries, propose replacing it with the families the entries actually cover. Agents would otherwise open the index for tasks it can't help with.
    - Propose scope changes as a SCOPE CHANGE item. They take effect from the next chat.

### Proposal format

```
## Context
History: full | partly compacted (<what is missing>)
Age: <date or unknown>

## Proposed KB changes

1. NEW entries/<slug>.md  [verified | user-confirmed, <evidence date>]
   <full entry content>

2. UPDATE entries/<slug>.md, section "<section>"
   Before: <text>
   After:  <text>

3. SPLIT entries/<recipe-slug>.md -> entries/<fact-slug>.md
   Moved: <lines moving to the fact entry>
   Recipe keeps: <what stays>
   Link: related: [<fact-slug>] added to the recipe

4. VERIFY entries/<slug>.md: last_verified -> <date>, confirmations -> <n>

5. INSTRUCTION CHANGE (not KB) <file>, section "<section>"
   <proposed text>

6. SCOPE CHANGE <file>, read-protocol block
   Before: <current scope>
   After:  <proposed scope>
   Why: <families added or removed, with the entries behind them>

## Graduation candidates
- entries/<slug>.md: <proposed target and why>

## Skipped
- <task>: <reason, e.g. not verified, obvious, contains only client data>

Approve all, approve some (list numbers), or change?
```

## Mode: help

Explain the three modes, where this project's KB lives (or that none exists), and how many entries it has. Point to `references/process-guide.md` for the full loop.

## Entry conventions

- **Slug.**
  - Recipes: name by goal in kebab-case, e.g. `export-active-contracts-with-pricing`. Agents match tasks to the index by what they are trying to do, not by technique.
  - Facts: name by subject, e.g. `logging-framework-semantics`.
- **Types.**
  - `recipe`: how to get a task done.
  - `org-fact`: something true about this org or its data that affects many tasks, e.g. which field is actually populated. One subject per fact entry.
- **Links.** `related:` in the frontmatter lists the slugs of entries to load together. Recipes link to the facts they depend on. Facts don't link back.
- **Index line:** `- [<goal>](entries/<slug>.md) | triggers: <keyword>, <keyword>`
- **Length.** Keep entries short. If an entry grows past about 80 lines, propose splitting it by sub-goal.

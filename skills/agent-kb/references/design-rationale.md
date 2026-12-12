# Agent KB: design rationale

Why the skill works the way it does. Research done December 2026.

## Principles and their source

| Principle | Reason | Source |
|---|---|---|
| Only a pointer is always loaded; the index is read for in-scope tasks; entries on demand | Context is finite. Agent tools have converged on a small index plus files loaded when relevant | Claude Code auto memory; Agent Skills standard |
| Human approval before any write | LLM-generated context files lowered task success and raised cost by 20%+; human-written ones helped slightly | Gloaguen et al., "Evaluating AGENTS.md" (ETH Zurich, 2026) |
| Non-obvious content only | The same study traced the harm to generic, redundant content that widened the agent's search | Same |
| Separate capture from curation | Reflection and curation as distinct steps make evolving contexts work | ACE, Agentic Context Engineering (ICLR 2026) |
| Edit sections, never regenerate entries | Repeated full rewrites erode detail over time ("context collapse"); summaries drop domain detail ("brevity bias") | Same |
| Every entry has a Verify step | Copilot Memory checks each fact's code citations before use. Data knowledge has no code to cite, so the entry carries its own check | GitHub Copilot Memory docs |
| Capture as an explicit step after work | Each unit of work should make the next easier; learnings are captured in a dedicated step | Compound engineering (Every) |
| Stable entries graduate out | Once a convention is reviewed and stable, move it into source-controlled docs or instructions and remove the duplicate memory | VS Code agent memory docs |

## Why not built-in tool memory

- **Copilot Memory** stores repository facts validated against code citations, and deletes memories that go unused for 28 days. Knowledge about org data has no code to cite, and recipes for occasional tasks would expire between uses.
- **Copilot dreaming** proposes instruction and skill changes as PRs. It is in preview, needs org enablement, and consumes AI credits.
- **Claude Code auto memory** is per machine and not reviewed.

All three are tool-specific. This KB is plain markdown in the repo, so any agent tool can use it.

## Sources

- [Agentic Context Engineering (arXiv 2510.04618)](https://arxiv.org/abs/2510.04618)
- [Evaluating AGENTS.md (arXiv 2602.11988)](https://arxiv.org/abs/2602.11988)
- [Compound Engineering guide (Every)](https://every.to/guides/compound-engineering)
- [About Copilot Memory (GitHub Docs)](https://docs.github.com/en/copilot/concepts/agents/copilot-memory)
- [GitHub changelog: Copilot Memory GA and dreaming (Oct 2026)](https://github.blog/changelog/2026-10-28-github-intelligence-puts-your-code-context-and-history-to-work)
- [Use memory with agents in VS Code](https://code.visualstudio.com/docs/agents/memory)
- [Claude Code memory docs](https://code.claude.com/docs/en/memory)
- [Agent Skills standard](https://agentskills.io/)

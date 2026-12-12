<!-- agent-kb:start -->
## Agent knowledge base

This project has a knowledge base of verified task recipes and org/data facts at `{{KB_PATH}}`.

- At the start of any {{TASK_SCOPE}}, open `{{KB_PATH}}/INDEX.md` by its exact path and load only the entries that match the task, plus the entries listed in their `related:` field. Don't rely on workspace search to find KB files; they may be excluded from search.
- Run an entry's Verify step before relying on it.
- If an entry's approach fails, say so in chat, name the entry, and stop following it.
- Don't edit KB files. If a task took several attempts, or an entry failed, suggest running the agent-kb skill (capture) at the end of the task.
<!-- agent-kb:end -->

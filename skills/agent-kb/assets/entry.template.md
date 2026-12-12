---
task: <goal in one line>
type: recipe
triggers:
  - <keyword>
last_verified: YYYY-MM-DD
confirmations: 0
status: active
related:
  - <slug of an org-fact entry this recipe depends on, or remove>
---

<!-- type: recipe | org-fact. For org-fact, rename "Approach" to "Fact" and drop empty sections. -->
<!-- status: active | stale. If stale, add one line under the frontmatter saying why. -->

## Approach

Steps, commands and query shapes that worked. Exact flags, API names and limits.

## Failed approaches

- <approach>: <why it failed>

## Gotchas

Data quirks, limits, tool behaviour that cost time.

## Verify

How to check this still holds before relying on it: a query, a command, or a file to inspect.

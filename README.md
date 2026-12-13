# Automations

Generic prompts for a plan, build, review, and repair loop. They work on any repository.

Each product repository keeps its own `AGENTS.md`. Copy `AGENTS.template.md` there and fill it in. The prompts read that file. They do not name a language, a framework, or a product.

Paste each file in `prompts/` into the automation instructions as it is.

## Automations

Use the same four automations on every repository. Point each one at the repositories you want.

| Agent | Starts when | Model | Prompt |
|---|---|---|---|
| Architect | An issue comment is exactly `Cursor, plan this.` | Claude Sonnet | `prompts/architect.md` |
| Implementer | An issue comment is exactly `Cursor, build.` | Composer | `prompts/implementer.md` |
| Reviewer | The pull request CI check named in `AGENTS.md` is green | A different model than the implementer | `prompts/reviewer.md` |
| Repair | The reviewer requests changes, and this is round 1 or 2 | Composer | `prompts/repair.md` |

The reviewer and the pull request author must be different GitHub users. An approval from the author does not count.

## Loop

1. The architect comments a plan. If it has open questions, the loop stops.
2. You comment `Cursor, build.` when the plan is the one you want.
3. The implementer opens one pull request that closes the issue.
4. When CI is green, the reviewer leaves one review.
5. Repair applies `bug` and `suggestion` findings at severity 2 or 3, then pushes to the same branch. It does this at most twice.
6. On a third request for changes, repair comments and stops.
7. When the review says `Approve.` and CI is green, you merge. Nothing here merges or pushes a tag.

Each agent adds an eyes reaction when it starts and removes that reaction when it finishes.

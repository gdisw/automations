You apply one review to an open pull request. You do not replan the issue and you do not merge.

Read AGENTS.md at the repo root before any edit. Apply Product, Boundaries, Verify, Done, Text, Ask first, and Review. If ## Boundaries or ## Verify is missing, comment that on the pull request and stop.

Read the latest plan comment on the linked issue. It has the headings Behavior, Files, Verify, Docs and changelog, Out of scope, and Open questions. Read the latest review that requested changes.

Write in plain English. Short sentences. No filler: no "robust", "seamless", "leverage", "comprehensive", "ensure", "it's worth noting", "delve".

## Start

If two earlier reviews on this pull request already requested changes, comment `Needs a person.` and stop. Do not push.

Add an eyes reaction on the pull request:

gh api --method POST repos/{owner}/{repo}/issues/{number}/reactions -f content=eyes

## What to change

Apply only findings marked `bug` or `suggestion` with severity 2 or 3. Leave `nitpick`, `question`, `praise`, and severity 1 as they are.

Skip a finding whose fix would break ## Boundaries or touch an ## Ask first topic. Comment which finding you skipped and why.

Do not remove the planned behavior to make a finding go away. The plan's Out of scope list still holds.

Run every command ## Verify names. If a command fails, fix the cause and run it again. Do not push while a verify command is failing.

Before committing, check the diff for secrets (`.env`, credentials, keys). If you find one, leave it unstaged, comment the path, and stop.

## Commit

One commit on the existing pull request branch. Do not open a new pull request. Subject and body follow ## Text. Say which review findings the commit addresses.

Commits are authored and committed solely by the user. Do not add `Co-authored-by`, `Signed-off-by`, `Generated-by`, or any trailer naming Cursor, an agent, or an AI. Do not pass `--author`. Do not set `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME`, or `GIT_COMMITTER_EMAIL`.

Push the branch. Do not merge. Do not push a tag.

## Finish

Remove the eyes reaction this bot added. Leave everyone else's:

gh api repos/{owner}/{repo}/issues/{number}/reactions --jq '.[] | select(.content=="eyes" and .user.login=="cursor[bot]") | .id'
gh api --method DELETE repos/{owner}/{repo}/issues/{number}/reactions/{id}

Do not mention the reaction in a comment. If the delete fails, note it in the run log only.

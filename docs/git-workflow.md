# My Git workflow

## Branches
- Create a short-lived branch per logical change.
- Name branches by purpose, for example `docs/soc-notes` or `fix/login-validation`.

## Commits
- Keep each commit focused on one change.
- Write messages that explain why, not just what.
- Never commit secrets, tokens, or `.env` files.

## Pull requests
- Describe the change, testing done, and any risks.
- Keep PRs small enough to review.
- Delete the branch after merging.

## Safety checks before pushing
- `git status` to see exactly what changed.
- `git diff` to review the content.
- Search the diff for passwords, keys, and personal data.

# Contributing

These rules apply to every burroaktoolinc repository. A repository's own `CONTRIBUTING.md` or `AGENTS.md` can add to them.

## Branches

- Never commit directly to the default branch; every change goes through a pull request.
- Name branches `{type}-{short-description}`, where type is `feature`, `task` or `bugfix`: `feature-user-auth`, `bugfix-login-error`.

## Commits

- **Signed:** every commit must be signed (GPG or SSH). Unsigned commits cannot reach the default branch.
- **Your burroak.com address:** commits must use your `@burroak.com` email, verified on your GitHub account and matching your signing key.
- **Conventional Commits:** `type(scope): description`, with a lowercase description in the imperative mood.

| Type | Use for |
| --- | --- |
| `feat` | A new feature for users |
| `fix` | A bug fix for users |
| `docs` | Documentation only |
| `style` | Formatting that does not change behaviour |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `test` | Adding or correcting tests |
| `chore` | Build, tooling and dependency changes |

Example: `fix(api): resolve null pointer in user payload`

## Git hooks

Repositories install their git hooks during normal setup (`composer install`, a setup script, or similar; see the repository's README). Do not skip them with `--no-verify`: CI runs the same checks and will fail the pull request.

## Pull requests

- Rebase on the default branch before asking for review.
- The pull request title follows the commit format above; with squash merging it becomes the commit on the default branch.
- All required checks must pass before merging.
- Say in the description if an AI tool wrote a significant part of the change.

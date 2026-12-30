# Commit message conventions

A short, consistent way to write commit messages so the history stays readable months later. Based on Conventional Commits.

## The shape

```
<type>(<scope>): <what changed>

<optional body: why, not what>
```

- **type** — one of the types below, lowercase.
- **scope** — optional, the part of the project: `auth`, `api`, `client`, `db`, `docs`.
- **what changed** — imperative mood, no full stop, under about 72 characters: "add contract PDF", not "added" or "adds".

## Types

| Type | Use it for |
|---|---|
| `feat` | a new feature |
| `fix` | a bug fix |
| `docs` | documentation only |
| `style` | formatting, no code behaviour change |
| `refactor` | code change that neither adds a feature nor fixes a bug |
| `test` | adding or fixing tests |
| `chore` | dependencies, config, tooling |

## Examples

```
feat(auth): add password reset endpoint
fix(api): reject a transaction that is already approved
docs(readme): document the demo accounts
refactor(client): move the API calls into services/http.js
chore(deps): upgrade express to 4.21.2
```

## Habits worth keeping

- One commit, one idea. If the message needs "and", it is usually two commits.
- The subject says what changed; the body says why, when the reason is not obvious.
- Do not commit commented-out code or temporary files; add them to `.gitignore` instead.
- Commit before switching tasks, so the message still describes one thing.

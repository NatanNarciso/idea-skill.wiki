# Configuration: the project registry

Both skills resolve a project name against a single JSON registry file:

```
~/.claude/idea-projects.json
```

If your own `CLAUDE.md` (or other instructions) point at a different
registry path, the skills use that instead — the default above is just
what `setup.sh` assumes when it prints its paste-in snippet.

## Format

One top-level key per project:

```json
{
  "Billing Service": {
    "aliases": ["billing-service", "billing"],
    "local_path": "/home/you/code/billing-service",
    "github_owner": "your-github-username",
    "github_repo": "billing-service",
    "default_branch": "main",
    "project_number": 11
  }
}
```

| Field | Meaning |
|---|---|
| top-level key | The canonical project name (any casing) |
| `aliases` | Other strings the skill should match against, e.g. `billing-service:` in `/idea billing-service: ...` |
| `local_path` | Absolute path to the repo on disk — used to auto-detect the project when a session's cwd matches it |
| `github_owner` | GitHub user or org that owns the repo |
| `github_repo` | Repo name |
| `default_branch` | Branch `ship` cuts feature branches from (usually `main` or `master`) |
| `project_number` | The GitHub Projects (v2) board number — the trailing number in `https://github.com/users/<owner>/projects/<N>` |

`setup.sh` prints a ready-to-paste block with all of these filled in for
the project it just set up — you generally don't need to write this by
hand.

## Matching rules the skills follow

- The top-level key and every string in `aliases` are matched
  case-insensitively.
- If nothing matches, or the sentence doesn't make the target project
  clear, the skill **asks** before creating anything — filing an issue in
  the wrong repo is worse than a clarifying question.
- If invoked from a session whose working directory matches a registry
  entry's `local_path` and no project name was typed, that entry is
  assumed (with a one-line confirmation if there's any ambiguity).
- If a name matches more than one entry — e.g. a split frontend/backend
  pair sharing a product name — the skill asks which one you mean instead
  of guessing. Give both entries a shared alias (e.g. `"structcore"`) and
  distinct top-level keys to support this.

## Multiple projects

Just add more top-level keys — there's no limit, and projects don't need
anything in common (different owners, different default branches, etc.
all work independently).

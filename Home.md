# idea-skill wiki

**Say an idea, get a tagged GitHub issue on the right Kanban board — and
when a plan is ready to build, let it ride the same board all the way to
a merged PR.**

`idea-skill` is a pair of [Claude Code](https://claude.com/claude-code)
Agent Skills (`/idea` and `ship`) plus a one-shot `setup.sh` that wires
every repo you own into the same lightweight workflow: issue templates,
standard labels, and a GitHub Projects (v2) Kanban board — so a loose
sentence becomes a fully tagged issue, and an approved plan turns into
issue → branch → PR → merge, with zero manual clicking either way.

If you're new here, start with the [README](https://github.com/NatanNarciso/idea-skill#readme)
for the pitch and the 30-second demo, then come back to these pages for
the details the README only summarizes.

## Pages

- **[Installation](Installation)** — requirements, cloning the repo,
  installing the two skills, setting up the registry
- **[Configuration](Configuration)** — the `~/.claude/idea-projects.json`
  registry file, field by field
- **[How It Works](How-It-Works)** — the exact `gh cli`/GraphQL calls
  behind `/idea` and `ship`, including the Status-field rewrite trick
- **[Customizing](Customizing)** — labels, keyword inference, branch
  naming, merge strategy, board columns
- **[FAQ](FAQ)** — common questions about cost, scope, and safety
- **[Troubleshooting](Troubleshooting)** — fixes for the errors you're
  most likely to actually hit

## The two skills, in one line each

- **`/idea`** — say a sentence, get a tagged issue on the Backlog column.
- **`ship`** — approve a plan (or resume a tracked issue), get a merged
  PR and a closed issue, with confirmation gates before anything public
  happens (push, PR, merge).

## Links

- [Repository](https://github.com/NatanNarciso/idea-skill)
- [Issues](https://github.com/NatanNarciso/idea-skill/issues)
- [This project's own board](https://github.com/users/NatanNarciso/projects/10) —
  `idea-skill`'s issues are tracked with `idea-skill` itself
- [License: MIT](https://github.com/NatanNarciso/idea-skill/blob/master/LICENSE)

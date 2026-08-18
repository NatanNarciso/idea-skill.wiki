# Troubleshooting

## `gh project item-add` / `item-edit` fails on permissions

`gh`'s default token scopes don't include Projects access. Fix:

```bash
gh auth refresh -h github.com -s project
```

This opens a device-code flow in your browser to add the `project`
scope, then retry the command.

## The card doesn't show up on the board

`/idea` and `ship` place cards explicitly via
`gh project item-edit --field Status --value <column>` — they don't rely
on GitHub-side "auto-add" automation. If a card is genuinely missing:

1. Confirm the issue was actually created (`gh issue view <owner>/<repo>#<N>`).
2. Confirm `project_number` in the registry matches the board you're
   looking at (`https://github.com/users/<owner>/projects/<N>`).
3. Run `gh project item-list <project_number> --owner <owner>` to check
   whether the item was added but the `Status` edit failed silently
   (usually a scope issue — see above).

## `setup.sh` says "Only custom fields can be deleted"

Expected — that's GitHub Projects refusing to let you delete the default
**Status** field. `setup.sh` doesn't try to delete it; it overwrites its
options via a GraphQL mutation instead. See
[How It Works → The Status-field trick](How-It-Works#the-status-field-trick).
If you're seeing this error yourself while customizing the board, you're
likely trying to `field-delete` the Status field directly — rewrite its
options instead.

## The `Priority` field isn't being set

If the board was created before the `Priority` field existed, run
`setup/migrate-priority-field.sh` against that project to add it
retroactively. If `gh project field-list` still doesn't show `Priority`
after that, `/idea`/`ship` skip the field-set step silently — the
`priority:PN` label is still applied to the issue either way.

## A sentence matched the wrong project, or no project at all

Check the top-level key and `aliases` in
`~/.claude/idea-projects.json` for the project you meant — matching is
case-insensitive but exact-substring, not fuzzy. Add an alias for
whatever phrasing you actually used. See [Configuration](Configuration).

## `ship` cut a branch off the wrong base

Check `default_branch` in the registry entry for that project — `ship`
always branches from whatever is set there, not from whatever branch you
happened to be on.

## Nothing here matches what you're seeing

[Open an issue](https://github.com/NatanNarciso/idea-skill/issues) with
the exact command/output — this project dogfoods its own `/idea` skill,
so it'll land straight on the board.

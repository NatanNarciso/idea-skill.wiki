# Customizing

The whole system is plain files and instructions — no config DSL to
learn. Where to change what:

## Labels

Edit `setup/templates/labels.yml` before running `setup.sh` on a new
project, or edit the per-repo copy at `.github/labels.yml` afterward and
re-run `.github/scripts/sync-labels.sh` to push the change.

## Priority / type keyword inference

The rules that map a sentence's wording ("urgent", "crashes", "add...")
to a `type:*` / `priority:PN` label live directly in `skills/idea/SKILL.md`
as plain instructions — `ship` reuses the same defaults. Edit that file to
change the keyword lists or the defaults used when nothing matches.

## Branch naming

`ship` uses `<type>/<issue-number>-<slug>`, matching the convention baked
into `CONTRIBUTING.md.tmpl`. If you change this, edit **both**
`skills/ship/SKILL.md` and `setup/templates/CONTRIBUTING.md.tmpl` so the
documented convention and the actual behavior stay in sync.

## Merge strategy

`ship` always squash-merges and deletes the branch (`gh pr merge --squash
--delete-branch`). Edit that line in `skills/ship/SKILL.md` if you prefer
merge commits or rebase merges.

## Board columns

Edit the `singleSelectOptions` list inside `setup.sh` before running it
on a new project. Changing the columns on a board that already exists
means re-running that one GraphQL mutation by hand with the new list —
see [How It Works](How-It-Works) for the exact call.

## Adding more board fields

It's a normal GitHub Projects v2 board underneath, so you're not limited
to `Due date` and `Priority`:

```bash
gh project field-create <project_number> --owner <owner> \
  --name "My Field" --data-type TEXT
```

Then reference the new field the same way `SKILL.md` references
`Due date` — a `gh project item-edit --field "My Field" --value ...` call
in the relevant step.

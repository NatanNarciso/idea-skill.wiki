# How it works

Nothing here is magic — it's `gh cli` (and plain `git`) calls a human
would type, sequenced and given a natural-language front end. No extra
infrastructure, no server, no API keys beyond what `gh` already uses.

## `/idea`

Triggered by typing the command (or phrases like "file an issue for...").

1. `gh issue create --label type:X --label priority:PN` — creates the
   issue with the inferred type (`bug`/`feature`/`chore`) and priority
   (`P0`-`P3`)
2. `gh project item-add` — puts the issue on the board
3. `gh project item-edit --field Status --value Backlog` — places the
   card, without depending on any GitHub-side "auto-add" automation
   needing to be configured manually
4. `gh project item-edit --field "Due date" --date ...` — only if a date
   was mentioned in the sentence
5. `gh project item-edit --field Priority --value <Urgente|Alta|Média|Baixa>` —
   mirrors the `priority:PN` label into the board's single-select field
   so the Kanban can be grouped/sorted by it

## `ship`

Triggered by an approved plan (Claude Code plan mode) in a registered
project, or by resuming an issue already tracked on that project's board
— not typed.

1. `gh issue create` + `gh project item-add` + `item-edit --value "In Progress"`
   — same as `/idea`, but skips straight past `Backlog`/`Todo` since work
   starts immediately
2. `git checkout -b <type>/<issue-number>-<slug>` off the project's
   `default_branch`
3. Implementation happens as normal commits on that branch
4. Once you approve the result: `git push`, `gh pr create` with
   `Closes #<N>` in the body, `item-edit --value "In Review"`
5. Once you approve the merge: `gh pr merge --squash --delete-branch`,
   `item-edit --value "Done"` — the issue closes itself via `Closes #<N>`

Pushing, opening the PR, and merging each require an explicit yes from
you — creating the issue and the local branch is the only part that
happens without confirmation, since those don't touch anything public.

## The Status-field trick

The one non-obvious piece of the whole system: GitHub Projects' default
**Status** field ships hardcoded with `Todo / In Progress / Done`, and
`gh cli` refuses to delete it (`Only custom fields can be deleted`). You
can still **overwrite its options wholesale** via the GraphQL API —
that's how `setup.sh` turns those 3 columns into the 5 this workflow
uses, without touching anything else in the project:

```bash
gh api graphql -f query='
mutation($fieldId: ID!) {
  updateProjectV2Field(input: {
    fieldId: $fieldId
    singleSelectOptions: [
      {name: "Backlog", color: GRAY, description: ""},
      {name: "Todo", color: BLUE, description: ""},
      {name: "In Progress", color: YELLOW, description: ""},
      {name: "In Review", color: PURPLE, description: ""},
      {name: "Done", color: GREEN, description: ""}
    ]
  }) { projectV2Field { ... on ProjectV2SingleSelectField { id } } }
}' -f fieldId="$STATUS_FIELD_ID"
```

Worth knowing even if you never use the rest of this repo — it's the
answer to "why can't I just delete the default Status field and make my
own" the next time you hit that wall in any GitHub Projects v2 board.

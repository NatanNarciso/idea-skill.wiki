# FAQ

**Does the board cost anything?**
No — GitHub Projects is free on every plan, public or private repos, no
seat limit for personal use.

**What if I don't use Claude Code?**
`setup/setup.sh` is standalone and useful on its own — it just won't wire
up `/idea` or `ship`, since those are Claude Code skills specifically.

**Will `ship` ever push, open a PR, or merge without asking me first?**
No. Creating the issue and the local branch happens automatically on
plan approval, but pushing, opening the PR, and merging each require you
to explicitly say yes — those touch shared/public state, by design.

**What if I only want one of the two skills?**
They're independent — install just `skills/idea` or just `skills/ship`
(see [Installation](Installation), step 3). `ship` doesn't require
`/idea` to have been used on an issue first.

**Multiple repos with the same product name (e.g. a frontend/backend
pair)?**
Give them distinct registry keys but let both share an alias (e.g.
`"structcore"` on both) — the skill asks which one you mean when a name
matches more than one entry, instead of guessing. See
[Configuration](Configuration).

**Can I use a different date field name / add more fields?**
Yes — see [Customizing → Adding more board fields](Customizing).

**Does this work with GitHub Enterprise / self-hosted GitHub?**
Anywhere `gh cli` itself works — `gh auth login --hostname <your-host>` —
should work here too, since every call in this project is a plain `gh`
or `gh api graphql` invocation. Not independently verified against
Enterprise Server; open an issue if you hit something host-specific.

**What happens if I rename or delete a registered repo?**
Nothing automatically — the registry is just a local JSON file you edit
by hand. Update or remove the corresponding entry in
`~/.claude/idea-projects.json`.

Something not covered here? Check [Troubleshooting](Troubleshooting), or
[open an issue](https://github.com/NatanNarciso/idea-skill/issues) —
fittingly, it'll land on this project's own `/idea`-managed board.

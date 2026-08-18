# Installation

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated: `gh auth login`
- `jq`
- A `project` scope on your `gh` token — if you don't have one yet:
  ```bash
  gh auth refresh -h github.com -s project
  ```
  (opens a device-code flow in your browser)
- [Claude Code](https://claude.com/claude-code), for the `/idea` command
  and the `ship` skill themselves (`setup.sh` alone works without it)

## 1. Clone this repo once, anywhere

```bash
git clone https://github.com/NatanNarciso/idea-skill.git
```

You don't need to keep it inside any particular project — it's a toolbox
you point at other repos.

## 2. Set up each project you want on the workflow

Run this from inside the target project's repo:

```bash
cd ~/code/billing-service
bash /path/to/idea-skill/setup/setup.sh --title "Billing Service"
```

This creates the issue/PR templates, syncs the labels, creates and links
a GitHub Projects board, rewrites the default **Status** field into the
5-column layout (`Backlog → Todo → In Progress → In Review → Done`), adds
the `Due date` and `Priority` fields, and commits everything locally — it
does **not** push, so you can review the diff first.

At the end it prints a ready-to-paste JSON snippet for the registry (see
[Configuration](Configuration)), plus a reminder to group the board by
`Priority` by hand — the one GitHub UI setting that isn't scriptable yet.

## 3. Install the skills

```bash
mkdir -p ~/.claude/skills
cp -r /path/to/idea-skill/skills/idea ~/.claude/skills/idea
cp -r /path/to/idea-skill/skills/ship ~/.claude/skills/ship
```

These install once and work across every repo you register — you don't
re-run this step per project. Install just one of the two folders if you
only want one half of the workflow (they're independent).

## 4. Create the registry

Create `~/.claude/idea-projects.json` and paste in the snippet
`setup.sh` printed for each project. See [Configuration](Configuration)
for the full field reference.

## 5. Use it

```
/idea billing-service: webhook retries need backoff, priority high
```

And when a plan is ready to build, just approve it — `ship` picks it up
from there. See [How It Works](How-It-Works) for what happens under the
hood, and [FAQ](FAQ) / [Troubleshooting](Troubleshooting) if something
doesn't behave as expected.

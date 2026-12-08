# gh board

A gh extension that turns a GitHub Project into a work queue for you, your team and your coding agents

![Two people run gh board claim on the same issue a few seconds apart. The first is tagged WON and gets a worktree and a draft PR, the second is tagged LOST and is told who has the issue](docs/demo.gif)

File issues with their project fields, pick the next one nothing blocks, and claim it with a lock only one claimer can win, whether that's you, a teammate or an agent. The winner gets a branch, a worktree and a draft PR in one go, and everyone else is told who got there first. Everything lives on GitHub, so there's no server to run and no local state to sync between machines.

## Installation

```sh
gh extension install dan-online/gh-board
gh board doctor
```

Upgrade with `gh extension upgrade board`.

Board writes need the `project` scope (`gh auth refresh -s project`), write access to the project and push access to the repo. `gh board doctor` checks all of that.

## Usage

Run `gh board init` in the repo. It uses the project linked to the repo, or offers to create one with Status, Size and Priority fields, then writes `.github/board.yml`. Without a terminal it takes flags instead of asking (`gh board init --help`), and it only creates or changes a project when you pass `--create`.

The config it writes looks like this:

```yaml
repo: owner/repo
remote: origin
project: { owner: owner, number: 1 }
api_version: "2026-03-10"
worktrees: .worktrees
types: [Task, Bug, Feature]
statuses: { new: Inbox, ready: Ready, claimed: In progress }
fields:
  Size: { options: [S, M, L], required: true }
  Priority: { options: [Now, Next], default: Next }
queue: { sort: Priority }
forms:
  - { label: decision, file: decision.yml }
  - { default: true, file: work.yml, require: { Size: [S, M] } }
```

`project.owner` can be an organization or a user. `forms` point at files in `.github/ISSUE_TEMPLATE`, and the first form whose label the issue has wins. `min_version: vX.Y.Z` makes older builds refuse to run in the repo.

Then:

```sh
gh board file --type Task --title "Add the thing" --body-file body.md --field Size=S
gh board ready 42
gh board next
gh board claim 42 "feat(api): add the thing"
gh board status 42 "In review"
```

`claim` prints the worktree path and the draft PR URL. Pass `--refs` to write `Refs #42` instead of `Closes #42` for work that only closes after a deploy.

Each claim takes a lock, the ref `refs/claims/42`, pushed with a lease, so two machines claiming the same issue can't both win. The ref doesn't show up in branch lists or start any workflows. `gh board check` lists locks next to their PRs and Statuses, and `gh board release 42 --sha SHA` clears a lock whose claim died before opening its PR.

If 43 is blocked only by 42 and 42 already has a claim PR, `gh board next` shows `stack on #42`, and `gh board claim 43 "feat: ..." --on 42` builds on 42's branch and puts both PRs in a GitHub stack. Stacked PRs can't be merged with `gh pr merge`, so merge with `gh board merge 42 --sha REVIEWED_HEAD`. It works for any claimed PR, waits for the merge and deletes the branch once nothing targets it.

`gh board graph` draws open issues as sub-issue trees, each line with its Status, fields, open blockers, PRs and claim lock; `gh board graph 42` keeps only what connects to 42, `--mermaid` prints a chart GitHub renders, and `--json` gives the same data for scripts. `gh board show 42` prints one issue the same way, and `gh board link 42 --parent 7 --blocked-by 40` adds relations after filing.

`gh board skill` prints a guide for agents, with the repo's own fields and forms filled in. Point your agent instructions at it rather than copying the commands around.

## Why not just assign the issue?

Assigning is a plain write, so two people or agents can both take the same issue and both start work, and GitHub doesn't document a conditional assign. A claim here is a ref push with a lease that expects the ref not to exist yet, so GitHub accepts one and the rest exit with `issue #42 was claimed first`.

## How is this different from Beads?

[Beads](https://github.com/gastownhall/beads) keeps issues in a Dolt database inside the repo and syncs it between machines through a Dolt remote. gh board keeps the board on GitHub Issues and Projects, next to the PRs, so people and agents work from the same board their reviewers already use.

## Not for you if

One person or one agent working alone doesn't need claims, so a TODO list is less setup. It also assumes GitHub Projects, so a team tracking work in Linear or Jira won't get much from it.

## Development

```sh
nix develop
go test ./...
```

## License

MIT

# claude-skills

Personal [Claude Code](https://claude.ai/code) skills plugin — git workflow helpers that enforce clean commit history, meaningful commit messages, and isolated worktrees.

## Why

Claude's default commit behaviour produces uninformative messages and leaves messy branch history. These skills give Claude structured guidance: write messages that explain *why* a change was made, and land feature branches as a single coherent commit.

## Skills

### `commit-message`

Generates a [Conventional Commits](https://www.conventionalcommits.org/) message from the current staged diff.

- Picks the right type (`feat`, `fix`, `refactor`, `docs`, …) and an optional scope from the changed files.
- Adds a body when the change is non-trivial, explaining the *why* — not what the diff already shows.
- Commits immediately.

Trigger: ask Claude to "commit this", "write a commit message", or invoke `/commit-message`.

### `squash-to-main`

Squashes all commits on the current branch (since diverging from the base branch) into one, then invokes `commit-message` to generate the message.

- Auto-detects the base branch from the remote HEAD; falls back to `main`.
- Guards against no-op squashes (no commits ahead of base).
- Warns before rewriting history and asks for confirmation.
- Requires a force-push if the branch was already pushed.

Trigger: ask Claude to "squash this branch", "clean up my commits before merge", or invoke `/squash-to-main`.

### `create-worktree`

Creates a new git worktree as a sibling directory under the repository root, on a branch prefixed with the project's commit type (`feat/…`, `fix/…`, `docs/…`).

- Detects the repository root from the git common dir (bare-repo layout with side-by-side worktrees).
- Derives a kebab-case slug for the folder and a `type/slug` branch name from the task.
- Guards against existing branches/paths and branches from the repo's default branch.
- Avoids native worktree helpers that bury worktrees under `.claude/` and mangle branch names.

Trigger: ask Claude to "create a worktree", "start a branch in a worktree", or "spin up a worktree for X".

### `pr-description`

Writes a PR/MR description and opens the PR with `gh`, `glab` or `bb`, picked from the `origin` remote.

- Puts a short TL;DR on top, then a detailed breakdown the reviewer can skip.
- Collapses the breakdown in `<details>` on GitHub and GitLab. Bitbucket escapes HTML, so there it goes under a horizontal rule in a blockquote.
- Shows you the title and description and waits for your OK before opening the PR.

Trigger: ask Claude to "open a PR", "write a PR description", or invoke `/pr-description`.

### `address-review-comments`

Goes through the review comments on the current branch's PR/MR, from people or review bots, and applies only the ones that hold up.

- Fetches the comments with `gh`, `glab` or `bb`, picked from the `origin` remote.
- Checks each comment against the current code before changing anything: apply, apply differently, skip or ask.
- Runs the tests, then reports a verdict and a reason per comment. Doesn't commit, reply or resolve threads unless asked.

Trigger: ask Claude to "address the review comments", "fix what the reviewer found", or invoke `/address-review-comments`.

### `pane`

Reads the output of a command you ran yourself in a neighbouring [Rex](https://www.superlogical.com/rex/docs/what-is-rex) shell pane, so you don't have to paste it.

- Captures the tail of every shell pane in Claude's tab, skipping editors and other full-screen programs.
- If the command passed and it was a human step in a plan, ticks the step and updates the progress line.
- If it failed, quotes the error and investigates.

Trigger: tell Claude to "see the output in the pane", "check the pane", or invoke `/pane`.

## Installation

**Prerequisites:** Claude Code with plugin support (`claude plugin` CLI available).

```bash
# 1. Register the marketplace
claude plugin marketplace add https://github.com/oligot/claude-skills

# 2. Install the plugin
claude plugin install user-skills@claude-skills

# 3. Verify
claude plugin list
```

### Dotfiles (re-registration on new machines)

Add to `extraKnownMarketplaces` in your Claude Code settings:

```json
"extraKnownMarketplaces": {
  "claude-skills": {
    "source": {
      "source": "url",
      "url": "https://github.com/oligot/claude-skills.git"
    }
  }
}
```

Then run `claude plugin install user-skills@claude-skills` on each new machine.

## Usage

All skills are invoked automatically when Claude detects the intent, or explicitly via slash commands:

```
/commit-message     — stage your changes first, then invoke
/squash-to-main     — run from the feature branch you want to squash
/create-worktree    — run from anywhere in the repo; describe the work to create the branch
/pr-description     — run from the branch you want to open a PR for
/address-review-comments — run from the branch whose PR has comments
/pane               — run after a command finishes (or stalls) in your shell pane
```

---
name: create-worktree
description: Use when the user wants to start work in a new git worktree, asks to "create a worktree", "start a branch in a worktree", "spin up a worktree for X", or begin an isolated feature/fix/docs change. Creates the worktree as a sibling under the repository root with a branch prefixed by the project's commit type (feat/…, fix/…, docs/…).
allowed-tools: Bash
---

# Create Git Worktree

Create a new git worktree as a sibling directory under the repository root, on a new branch whose name is prefixed with the same type used for [Conventional Commits](https://www.conventionalcommits.org/) — `type/description`.

This assumes the **bare-repo layout**: a `.bare` (or `.git`) common dir whose parent directory holds the worktrees side by side (e.g. `main/`, `feat-x/`). The new worktree goes next to the existing ones — never nested inside another worktree or under `.claude/`.

## Steps

1. **Detect the repository root** (the parent of the git common dir):
   ```bash
   ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")
   ```
   This resolves to the directory that contains the sibling worktrees (e.g. `/path/to/project`).

2. **Choose the `type`** from the nature of the work, using the same Conventional Commits types as the project's commit messages:
   `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `perf`.
   - New capability → `feat`; bug fix → `fix`; documentation → `docs`; etc.
   - If the intent is ambiguous, ask the user which type to use.

3. **Derive a kebab-case `SLUG`** (lowercase, hyphen-separated, no spaces or slashes) summarising the task — e.g. `ensure-secure-file-dest-dir`. The branch is `type/SLUG`; the directory is just `SLUG` (matching the existing sibling worktrees, whose folder names omit the `type/` prefix).

   **Strip a redundant type prefix.** If the slug you derived begins with one of the type words above followed by a hyphen, that leading word *is* the type — promote it to `TYPE` and drop it from `SLUG` so the type never appears twice. This turns a would-be `feat/feat-x` into `feat/x`, and `feat/fix-procedure` into `fix/procedure`:
   ```bash
   case "$SLUG" in
     feat-*|fix-*|docs-*|refactor-*|chore-*|test-*|perf-*)
       TYPE="${SLUG%%-*}"   # leading word becomes the type
       SLUG="${SLUG#*-}"    # drop the redundant "type-" prefix
       ;;
   esac
   ```

4. **Guard against collisions** before creating anything. If this prints anything, **STOP** — ask the user for a different slug or whether to reuse the existing worktree. Do not proceed to step 6:
   ```bash
   git show-ref --verify --quiet "refs/heads/$TYPE/$SLUG" && echo "ABORT: branch $TYPE/$SLUG already exists"
   [ -e "$ROOT/$SLUG" ] && echo "ABORT: path $ROOT/$SLUG already exists"
   ```
   (`git worktree add` would fail on either collision anyway; this check makes the reason explicit first.)

5. **Pick the base branch** (default branch of the repo, no network call):
   ```bash
   BASE=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||')
   BASE=${BASE:-main}
   ```

6. **Create the worktree on a new branch**, then open it in the multiplexer so the user finds it in the project's session:
   ```bash
   git worktree add "$ROOT/$SLUG" -b "$TYPE/$SLUG" "$BASE"

   # One Rex session per project, labelled after $ROOT (same rule as
   # rex-sessionizer: "." -> "_"), so a plan touching three repos does not
   # pile its windows into whatever session this shell runs in.
   if [ -n "$REX_SESSION" ] && command -v rex-windowizer >/dev/null 2>&1; then
     SESSION=$(basename "$ROOT" | tr . _)
     SID=$(rex session ls --json | jq -r --arg l "$SESSION" '.sessions[] | select(.label == $l) | .session_id')
     [ -n "$SID" ] || SID=$(rex session new "$SESSION" --cwd "$ROOT" --json | jq -r '.session_id')
     REX_SESSION=$SID rex-windowizer "$ROOT/$SLUG"
   fi
   ```
   `rex-windowizer` (in `~/bin`, from the dotfiles) opens a window labelled `$SLUG` with nvim on top and two shells below, or focuses it if it already exists. The window is created in the project's session even when you are working from another project's session; the app is not switched to it. Under tmux or outside any multiplexer, the plain `git worktree add` is all that runs.

7. **Report** the created path and branch, then run all subsequent work against `"$ROOT/$SLUG"` (use `git -C "$ROOT/$SLUG" …` or treat it as the new working directory). Confirm with `git worktree list`.

## Notes

- Branch the worktree from `$BASE` to start from the project's mainline. To start from current local HEAD instead, replace `"$BASE"` with `HEAD`; to start from the freshest remote state, `git fetch` first and use `"origin/$BASE"`.
- Do **not** use a native `EnterWorktree`/`--worktree` helper here — those place worktrees under `.claude/worktrees/` and sanitise `/` out of branch names, which breaks both the root-path convention and the `type/SLUG` branch name.
- To remove a worktree later: `git worktree remove "$ROOT/$SLUG"` (keeps the branch), and close its Rex window with `rex window close -s <session> <window>`. Use `git worktree move <old> <new>` to relocate one without losing commits — never delete the branch to "move" it.

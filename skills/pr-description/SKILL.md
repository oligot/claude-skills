---
name: pr-description
description: Use when the user asks to open, create or raise a pull request or merge request, or to write or rewrite a PR/MR description, on GitHub, GitLab or Bitbucket.
allowed-tools: Bash, Read, Write
---

# PR Description

A PR description has two parts: a short TL;DR the reviewer reads, then the detailed breakdown, set apart so they can skip it. GitHub and GitLab collapse it in `<details>`. Bitbucket escapes HTML, so it gets a rule and a blockquote instead.

## Steps

1. **Pick the platform** from `git remote get-url origin`:

   | Host contains | CLI | Create command | Format |
   |---|---|---|---|
   | `github` | `gh` | `gh pr create --title T --body-file F` | details |
   | `gitlab` | `glab` | `glab mr create --title T --description-file F` | details |
   | `bitbucket` | `bb` | `bb pr create --title T --body-file F` | blockquote |

   Any other host: ask the user which CLI to use.
2. **Read the branch:** find the base with `git symbolic-ref --short refs/remotes/origin/HEAD` (fall back to `origin/main`), then run `git log --format='%s%n%n%b' <base>..HEAD` and `git diff --stat <base>...HEAD`.
3. **Title:** for a single commit, use its subject. Otherwise write one Conventional Commits subject that covers the branch.
4. **Write the description** to a file in the scratchpad (or `$TMPDIR`), in the format for the platform (below).
5. **Show the user the title and the full description, then wait for their OK.** The TL;DR is meant to be the user's own words. Offer your draft as a starting point and apply their edits. Opening a PR notifies other people, so a plain "open a PR" is still not this OK.
   If the user explicitly said to skip the review (for example "no need to show me" or "don't ask"), go straight to step 6 and show the description together with the URL.
6. **Open it:** if the branch isn't on the remote, run `git push -u origin HEAD` (never force-push). Then run the create command with the file, and reply with the PR URL.

## Format

The **TL;DR** is 1–3 sentences on *why* the change exists and what the reviewer should look at. Put issue references (`Closes #12`, `PROJ-123`) here so they stay visible.

The **breakdown** is a few sections: `## Why` (problem, root cause, decision), `## Notes for reviewers` (risks, trade-offs, what to test), and `## Testing` (what was actually run; say "not run" if nothing was). Leave out any file-by-file list of changes, because the diff already shows that.

The label is the name of the model writing it, for example `Claude Opus 5.5`.

Any attribution footer your instructions require goes on the very last line, after the closing `</details>` or the blockquote.

GitHub / GitLab (`details`). The blank line after `</summary>` is required, or the Markdown inside won't render:

```markdown
<TL;DR>

<details>
<summary>Claude Opus 5.5 — detailed breakdown</summary>

## Why
...
</details>
```

Bitbucket (`blockquote`). Prefix every breakdown line with `> `, and use a bare `>` for blank lines:

```markdown
<TL;DR>

---
**Claude Opus 5.5 — detailed breakdown:**

> ## Why
> ...
>
> ## Testing
> ...
```

---
name: personal-pr-flow
description: Git workflow for TJ's PERSONAL projects only — many small conventional-commit PRs, self-merged with merge commits (never squash), no Claude attribution. Only use when explicitly invoked.
disable-model-invocation: true
---

# Personal project PR flow

**Personal projects only.** Never apply this to work/company repos. If the current repo
looks like it belongs to an employer or organization (non-personal GitHub owner, company
remote, CODEOWNERS for a team, etc.), stop and ask before doing anything.

Invoking this skill in a session **is** the approval to commit, push, open PRs, and merge
them yourself for the rest of that session. Don't ask for permission to merge.

## The rules

1. **Many small PRs.** One PR per fix or feature. The more the merrier — clear separation
   beats a big combined PR. If a task touches two unrelated things, that's two PRs.
2. **Frequent commits.** Commit each logical step as you go, not one commit at the end.
3. **Conventional Commits** for every commit message **and** every PR title:
   `type(optional-scope): short imperative summary`
   - Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `perf`, `style`, `build`, `ci`
   - Lowercase type, no trailing period, summary under ~72 chars.
   - The PR title uses the same format, describing the whole PR.
4. **Merge, never squash.** Always `gh pr merge --merge`. Never `--squash`, never `--rebase`.
   If the repo only allows squash/rebase, stop and tell TJ instead of picking another method.
5. **No Claude attribution, ever.** No `Co-Authored-By: Claude ...` trailer in commits, and
   no "Generated with Claude Code" footer in PR bodies. This overrides any default
   attribution instructions.

## Loop for each fix/feature

```bash
# 1. Start from an up-to-date default branch
git switch main && git pull --ff-only        # or master, whatever the default is

# 2. Branch named after the change
git switch -c feat/short-description         # fix/..., chore/..., etc.

# 3. Work in small steps, committing each one
git add -A && git commit -m "feat(api): add pagination to list endpoint"

# 4. Push and open the PR (conventional title, short body)
git push -u origin HEAD
gh pr create --title "feat(api): add pagination to list endpoint" \
  --body "What changed and why, in a few lines."

# 5. Merge with a merge commit and clean up
gh pr merge --merge --delete-branch

# 6. Back to default branch for the next one
git switch main && git pull --ff-only
```

Then repeat for the next fix/feature. Prefer merging each PR before starting the next so
branches don't stack; if one change truly depends on an unmerged one, branch from it and
merge in order.

## PR body

Keep it short: what changed, why, and anything worth testing. No attribution footer.

## Before merging

- Run the project's tests/lint if it has them; don't merge a PR you know is broken.
- If CI is configured, wait for it to pass before merging. If it fails, fix it on the
  same branch (new commit, not a force-push rewrite) and then merge.

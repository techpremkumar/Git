# Git Troubleshooting

Start with `git status` and inspect the current branch before attempting a repair.

## Push Rejected: Remote Contains Work You Do Not Have

Fetch and integrate the remote changes:

```bash
git fetch origin
git pull --rebase origin main
git push origin main
```

Resolve any conflicts before continuing. Do not use force-push as the first response to a rejected push.

## Merge Conflict

```bash
git status
```

Edit each conflicted file, remove conflict markers, run tests, then:

```bash
git add <resolved-file>
git commit
```

To cancel the merge:

```bash
git merge --abort
```

## Accidentally Staged a File

```bash
git restore --staged path/to/file
```

This unstages the file but keeps its working-tree changes.

## Wrong Commit Message

For the latest commit, when it has not been shared:

```bash
git commit --amend -m "docs: correct setup instructions"
```

Amending changes the commit ID. Coordinate before changing commits already pushed to a shared branch.

## Detached HEAD

Create a branch if you want to keep commits made in this state:

```bash
git switch -c rescue/my-work
```

## File Is Not Being Tracked

Check ignore rules:

```bash
git status --ignored
git check-ignore -v path/to/file
```

Review `.gitignore` before forcing a file into the repository. Never force-add secrets or generated files that should remain private.

## Find a Previous Commit or Branch Position

```bash
git reflog
git log --oneline --decorate --all
```

Use the reflog to identify a known-good commit before attempting recovery.

## Important Warning

`git reset --hard`, `git clean -fd`, and force-push operations can permanently discard work or disrupt collaborators. Inspect affected files and create a backup before using them.

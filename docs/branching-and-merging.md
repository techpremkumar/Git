# Branching and Merging

Branches let developers work on changes independently. A branch is a movable reference to a commit.

## Common Branch Types

| Branch | Purpose |
|---|---|
| `main` | Stable, releasable code |
| `feature/*` | New functionality |
| `bugfix/*` | Non-urgent bug fixes |
| `hotfix/*` | Urgent production fixes |
| `docs/*` | Documentation-only changes |

Choose a naming convention that your team can apply consistently.

## Create and Switch

```bash
git switch main
git pull origin main
git switch -c feature/user-profile
```

Older repositories may use `git checkout`; `git switch` is clearer for branch operations.

## Merge a Feature Branch

```bash
git switch main
git pull --ff-only origin main
git merge --no-ff feature/user-profile
```

The `--no-ff` option records a merge commit even when a fast-forward would be possible. Use it when the team wants to preserve feature-branch history.

## Understand Merge Conflicts

A conflict occurs when Git cannot automatically combine changes. Typical conflict markers look like:

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature/user-profile
```

Edit the file to the correct final version, remove the markers, test the result, then stage the resolved file.

## Merge vs. Rebase

- **Merge** combines histories and can preserve the branch structure.
- **Rebase** replays commits on a new base and creates new commit IDs.

Rebase can create a linear history, but avoid rewriting commits that others may already have based work on.

## Delete a Merged Branch

```bash
git branch -d feature/user-profile
git push origin --delete feature/user-profile
```

Delete only after confirming the branch is no longer needed.

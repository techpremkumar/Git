# Git Command Reference

A categorized reference for frequently used Git commands. Use `git help <command>` or the [official documentation](https://git-scm.com/docs) for complete options.

## 1. Setup and Configuration

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
git config --global --edit
```

## 2. Create or Copy a Repository

```bash
git init
git clone https://github.com/owner/repository.git
```

## 3. Inspect Changes and History

```bash
git status
git status --short
git diff
git diff --staged
git diff -- path/to/file
git log
git log --oneline --graph --decorate --all
git show HEAD
```

## 4. Stage and Commit

```bash
git add file.txt
git add .
git add -p
git restore --staged file.txt
git commit -m "feat: add user authentication"
git commit --amend
```

Use `git add -p` to stage selected parts of a file. Before using `--amend`, confirm that the commit has not already been shared.

## 5. Branch Management

```bash
git branch
git branch --all
git switch -c feature/login
git switch main
git branch -m old-name new-name
git branch -d feature/login
```

Use `git branch -D` only when you intentionally want to force-delete an unmerged branch.

## 6. Merge and Rebase

```bash
git switch main
git merge feature/login
git rebase main
git merge --abort
git rebase --abort
```

Avoid rebasing a shared branch unless the team has agreed to that workflow.

## 7. Remote Repositories

```bash
git remote -v
git remote add origin https://github.com/owner/repository.git
git remote set-url origin https://github.com/owner/repository.git
git fetch origin
git pull
git pull --rebase
git push -u origin main
git push
git push origin --delete feature/login
```

`fetch` downloads remote history without integrating it into the current branch. `pull` fetches and then integrates changes.

## 8. Undo and Recovery

```bash
git restore file.txt
git restore --staged file.txt
git revert <commit-sha>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reflog
```

- `restore` discards selected working-tree changes; those changes may be difficult to recover.
- `revert` creates a new commit that reverses an earlier commit and is generally safer for shared history.
- `reset` moves the current branch pointer. Be careful, especially with `--hard`, which can discard work.
- `reflog` helps locate recent local HEAD and branch movements.

## 9. Tags

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
git push origin --tags
```

## 10. Useful Inspection Commands

```bash
git show <commit-sha>
git blame path/to/file
git diff main...feature/login
git ls-files
git check-ignore -v path/to/file
```

## Commit Message Convention

A simple Conventional Commits style:

```text
<type>: <short description>

feat: add password reset flow
fix: handle null user input
docs: update installation guide
refactor: simplify token validation
test: add payment service tests
chore: update build configuration
```

Keep commits focused and describe the reason for the change when it is not obvious.

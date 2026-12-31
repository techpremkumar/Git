# Git and GitHub Hands-on Practice

Complete these exercises in a disposable practice repository. Avoid destructive commands in important projects.

## 1. Initialize a repository

~~~bash
mkdir git-practice
cd git-practice
git init
echo "# Git Practice" > README.md
git status
git add README.md
git commit -m "chore: initialize practice repository"
git log --oneline
~~~

Checkpoint: Explain why the file was staged before committing.

## 2. Inspect and stage changes

1. Add two files.
2. Run git status and git diff.
3. Stage only one file.
4. Run git diff --staged.
5. Unstage it with git restore --staged <file>.
6. Stage the intended files and commit.

Checkpoint: Explain the difference between git diff and git diff --staged.

## 3. Create and merge a branch

~~~bash
git switch -c feature/profile
echo "Profile feature" > profile.txt
git add profile.txt
git commit -m "feat: add profile example"
git switch main
git merge feature/profile
git log --oneline --graph --all
~~~

If your default branch is not main, substitute its actual name. Checkpoint: Which branch receives the merge?

## 4. Practice a merge conflict

1. Create feature/conflict-a.
2. Edit the same line in a text file and commit.
3. Switch to the base branch, edit that line differently, and commit.
4. Merge the feature branch.
5. Inspect conflict markers, choose the intended content, remove markers, and test.
6. Stage the resolved file and complete the merge.

Checkpoint: Explain what the conflict markers represent.

## 5. Connect a GitHub remote

Create an empty GitHub repository, then use its URL:

~~~bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git remote -v
git branch -M main
git push -u origin main
~~~

Checkpoint: What does -u configure?

## 6. Pull request workflow

1. Create a feature branch.
2. Make and commit a small change.
3. Push the branch.
4. Open a pull request on GitHub.
5. Review the diff and describe the change.
6. Merge it according to repository rules.

Checkpoint: Why is reviewing the diff important?

## 7. Stash and restore work

~~~bash
# Make an uncommitted change first
git stash push -m "work in progress"
git stash list
git stash apply
~~~

Use git stash pop only when you want to apply and remove the selected stash entry. Checkpoint: What is the difference between apply and pop?

## 8. Revert a commit

In your practice repository, create a commit that adds a harmless file. Then:

~~~bash
git log --oneline
git revert <commit-sha>
git log --oneline
~~~

Checkpoint: Why is revert generally safer than rewriting already-shared history?

## Completion Checklist

- [ ] I can explain the working tree, staging area, and repository.
- [ ] I can create, switch, merge, and delete branches.
- [ ] I can resolve a merge conflict.
- [ ] I can connect a remote and push a branch.
- [ ] I can open and review a pull request.
- [ ] I can use stash, revert, and reflog safely.

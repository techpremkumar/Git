# Practical Git and GitHub Workflows

## 1. Start a New Project

```bash
mkdir sample-project
cd sample-project
git init
echo "# Sample Project" > README.md
git add README.md
git commit -m "chore: initialize repository"
```

Create an empty GitHub repository, then connect it:

```bash
git remote add origin https://github.com/your-username/sample-project.git
git branch -M main
git push -u origin main
```

## 2. Work on a Feature

Start from an up-to-date main branch:

```bash
git switch main
git pull origin main
git switch -c feature/add-search
```

Make changes, inspect them, and commit:

```bash
git status
git diff
git add src/
git diff --staged
git commit -m "feat: add search functionality"
git push -u origin feature/add-search
```

Open a pull request from `feature/add-search` into `main` on GitHub. Explain the change, validation evidence, and any limitations.

## 3. Synchronize an Existing Branch

```bash
git fetch origin
git switch main
git pull --ff-only origin main
git switch feature/add-search
git merge main
```

Resolve conflicts, run project checks, and push the updated feature branch.

## 4. Resolve a Merge Conflict

1. Run `git status` to identify conflicted files.
2. Open each file and inspect the conflict markers.
3. Keep the intended final content and remove all conflict markers.
4. Run tests or other relevant validation.
5. Stage the resolved files and complete the merge.

```bash
git status
# Edit conflicted files
git add path/to/resolved-file
git commit
```

To cancel an in-progress merge before completing it:

```bash
git merge --abort
```

## 5. Work with a Remote Branch

```bash
git fetch origin
git branch -r
git switch --track origin/feature/add-search
```

## 6. Open a Pull Request

A good pull request should include:

- **Purpose:** Why is the change needed?
- **Changes:** What was modified?
- **Validation:** Which tests or checks were run?
- **Evidence:** Add screenshots or logs when useful.
- **Risk:** Mention migrations, configuration changes, or compatibility concerns.

Keep pull requests focused and review the complete diff before requesting approval.

## 7. Safe Practices

- Do not commit passwords, API keys, tokens, certificates, or private configuration.
- Add generated files, local settings, and secrets to an appropriate `.gitignore`.
- Prefer small, meaningful commits.
- Pull or fetch before beginning work on a shared branch.
- Avoid force-pushing shared branches.
- Prefer `git revert` when undoing commits already shared with a team.

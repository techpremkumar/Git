# Git & GitHub Learning Repository

A structured, hands-on reference for learning **Git**, **GitHub**, and collaborative version control. This repository includes command references, practical workflows, branching guidance, troubleshooting notes, and retained practice examples.

## Learning Objectives

- Understand repositories, commits, the staging area, and the working tree.
- Track changes and write meaningful commit messages.
- Create branches, merge changes, and resolve conflicts.
- Connect local repositories to GitHub and work with remotes.
- Collaborate through pull requests and code reviews.
- Recover safely from common mistakes.

## Repository Structure

```text
Git/
├── README.md
├── .gitignore
├── docs/
│   ├── commands.md
│   ├── workflows.md
│   ├── branching-and-merging.md
│   └── troubleshooting.md
└── examples/
    ├── html/
    │   ├── index.html
    │   └── saud.html
    ├── javascript/
    │   └── index.js
    └── notes/
        ├── r.md
        └── ays hu.txt
```

The `examples/` directory retains small practice files from the original repository. They are examples, not application entry points.

## Prerequisites

- Git installed on your machine.
- A GitHub account.
- A terminal such as Git Bash, PowerShell, or the VS Code terminal.

Verify Git:

```bash
git --version
```

## Getting Started

Clone this repository:

```bash
git clone https://github.com/techpremkumar/Git.git
cd Git
```

Configure your Git identity with your own details:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

## The Core Git Workflow

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository (GitHub)
```

Example:

```bash
git status
git add .
git diff --staged
git commit -m "docs: update Git learning materials"
git push
```

## Topics Covered

| Topic | Contents |
|---|---|
| Fundamentals | Repository, working tree, staging area, commits, HEAD |
| Configuration | User identity, default branch, editor, aliases |
| Daily commands | status, add, commit, log, diff, restore |
| Branching | Create, switch, rename, and delete branches |
| Integration | Merge, rebase basics, conflict resolution |
| Remotes | remote, fetch, pull, push, upstream tracking |
| Collaboration | Forks, pull requests, reviews |
| Recovery | Restore, revert, reset, reflog |
| Good practices | Commit conventions, .gitignore, small changes |

## Documentation

- [Git Command Reference](docs/commands.md)
- [Practical Workflows](docs/workflows.md)
- [Branching and Merging](docs/branching-and-merging.md)
- [Troubleshooting](docs/troubleshooting.md)

## Recommended Learning Path

1. Learn the working directory, staging area, and repository.
2. Practice `status`, `add`, `commit`, `log`, and `diff`.
3. Create branches and merge them.
4. Resolve a merge conflict in a test repository.
5. Connect a local repository to GitHub.
6. Open and review pull requests.
7. Learn safe recovery with `revert` and `reflog`; understand the risks of `reset`.

## Practice Workflow

1. Create a feature branch.
2. Make one focused change.
3. Inspect changes with `git diff`.
4. Stage only the intended files.
5. Commit with a descriptive message.
6. Push the branch to GitHub.
7. Open a pull request and review the diff.
8. Merge only after the changes are validated.

## References

- [Git documentation](https://git-scm.com/doc)
- [Pro Git book](https://git-scm.com/book/en/v2)
- [GitHub documentation](https://docs.github.com/)
- [GitHub Skills](https://skills.github.com/)

---

**Maintainer:** [techpremkumar](https://github.com/techpremkumar)

This is a learning repository. Practice destructive commands in a disposable repository before using them on important work.

# Git & GitHub — Practical Learning Repository

A hands-on Git and GitHub reference for developers. Learn version control from the fundamentals through branching, collaboration, troubleshooting, and interview preparation.

[![Git](https://img.shields.io/badge/Version_Control-Git-F05032?logo=git&logoColor=white)](https://git-scm.com/) [![GitHub](https://img.shields.io/badge/Platform-GitHub-181717?logo=github)](https://github.com/) [![Learning](https://img.shields.io/badge/Level-Beginner_to_Intermediate-blue)](#learning-roadmap)

## What You Will Learn

- How Git tracks changes using commits, branches, and references.
- How to stage, commit, inspect, and recover changes.
- How to work with local and remote repositories.
- How to collaborate through forks, pull requests, and code reviews.
- How to resolve merge conflicts and troubleshoot common problems.
- How to explain essential Git concepts in interviews.

## Repository Structure

~~~text
Git/
├── README.md
├── .gitignore
├── docs/
│   ├── commands.md
│   ├── workflows.md
│   ├── branching-and-merging.md
│   ├── troubleshooting.md
│   ├── interview-questions.md
│   └── practice-exercises.md
└── examples/
    ├── html/
    ├── javascript/
    └── notes/
~~~

## Prerequisites

- Git installed.
- GitHub account.
- Terminal: Git Bash, PowerShell, or VS Code terminal.

Verify the installation:

~~~bash
git --version
~~~

## Getting Started

~~~bash
git clone https://github.com/techpremkumar/Git.git
cd Git
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
~~~

Replace the sample identity with your own details.

## The Git Workflow

~~~text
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
~~~

A typical daily workflow:

~~~bash
git status
git diff
git add <file>
git diff --staged
git commit -m "feat: describe your change"
git push
~~~

## Learning Roadmap

| Stage | Topics | Practice |
|---|---|---|
| 1. Fundamentals | Git, repository, working tree, staging, commits | Initialize a repository |
| 2. Daily commands | status, add, diff, log, restore | Make focused commits |
| 3. Branching | switch, merge, rebase | Build a feature branch |
| 4. Remotes | fetch, pull, push, upstream | Publish a branch |
| 5. Collaboration | fork, pull request, code review | Open a pull request |
| 6. Recovery | stash, revert, reset, reflog | Recover in a test repo |

## Documentation

| Guide | Description |
|---|---|
| [Git Command Reference](docs/commands.md) | Common commands grouped by task |
| [Practical Workflows](docs/workflows.md) | Start projects, collaborate, and work with remotes |
| [Branching and Merging](docs/branching-and-merging.md) | Branch strategy, merge, rebase, conflicts |
| [Troubleshooting](docs/troubleshooting.md) | Common errors and safe recovery |
| [Interview Questions](docs/interview-questions.md) | 30 concise Git and GitHub interview answers |
| [Practice Exercises](docs/practice-exercises.md) | Eight hands-on exercises with checkpoints |

## Core Concepts to Remember

- Git is a distributed version control system; GitHub hosts repositories and collaboration features.
- A commit records staged changes.
- A branch provides an independent line of development.
- Fetch downloads remote updates; pull fetches and integrates them.
- Merge combines histories; rebase replays commits on a new base.
- Revert makes a new commit that reverses a previous commit.
- Reflog helps find recent local reference movements.

## Safety Guidelines

- Never commit passwords, API keys, access tokens, or private certificates.
- Review git status and git diff before staging and committing.
- Use git revert for changes already shared with others in most cases.
- Avoid force-pushing shared branches.
- Practice reset --hard and clean -fd only in disposable repositories; they can discard work.
- Keep commits small, focused, and clearly named.

## Recommended Resources

- [Official Git Documentation](https://git-scm.com/doc)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [GitHub Documentation](https://docs.github.com/)
- [GitHub Skills](https://skills.github.com/)

---

**Maintainer:** [@techpremkumar](https://github.com/techpremkumar)

This repository is intended for learning and revision. Practice commands in a disposable repository before applying potentially destructive operations to important work.

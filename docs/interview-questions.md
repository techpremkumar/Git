# Git and GitHub Interview Questions

Short answers for fresher and junior developer interviews.

## Fundamentals

1. **What is Git?** A distributed version control system that tracks source-code changes and supports collaboration.
2. **What is GitHub?** A hosted platform for Git repositories, pull requests, code reviews, and collaboration.
3. **Git vs. GitHub?** Git is the version control tool; GitHub hosts repositories and adds collaboration features.
4. **What is a repository?** A project directory whose history is tracked by Git.
5. **What is a commit?** A recorded snapshot of staged changes with a message and unique identifier.
6. **What is the staging area?** The intermediate area where you select changes for the next commit.
7. **What is HEAD?** The reference to the currently checked-out commit, usually through the current branch.
8. **Working tree vs. staging area vs. repository?** Current files vs. selected next-commit changes vs. committed history.

## Branching and Collaboration

9. **What is a branch?** A movable reference to a commit that supports independent development.
10. **What is merging?** Integrating changes from another branch into the current branch.
11. **Merge vs. rebase?** Merge combines histories; rebase replays commits on a new base and changes their IDs.
12. **What is a merge conflict?** A situation where Git cannot automatically combine changes and a developer must resolve the files.
13. **What is a pull request?** A proposal to merge changes, with discussion, review, and automated checks.
14. **What is a fork?** A personal GitHub copy of another repository, often used to contribute without direct write access.
15. **What is a tag?** A named reference commonly used to mark a release or important commit.

## Remote Operations

16. **What is origin?** The conventional default name for a remote repository.
17. **Fetch vs. pull?** Fetch downloads remote history without integrating it; pull fetches and then integrates changes.
18. **Clone vs. init?** Clone copies an existing repository and its history; init creates a new local repository.
19. **What does push do?** Sends local commits to a remote repository.
20. **What is upstream tracking?** A link between a local branch and its remote branch, allowing Git to infer push and pull targets.

## Undo and Recovery

21. **Revert vs. reset?** Revert creates a new commit that reverses an earlier commit; reset moves the current branch pointer and can change the index or working tree.
22. **Restore vs. reset?** Restore restores file content; reset can move HEAD and update the index or working tree.
23. **What is stash?** A way to temporarily save uncommitted changes while switching tasks.
24. **What is reflog?** A record of recent local HEAD and branch-reference movements that can help locate commits.
25. **What is detached HEAD?** HEAD points directly to a commit instead of a branch. Create a branch to retain new commits.

## Good Practices

26. **Why use .gitignore?** To ignore untracked files such as build output and local environment files.
27. **Why should secrets not be committed?** History can retain exposed credentials even after deletion. Revoke exposed secrets and use secure configuration.
28. **What makes a good commit?** It is focused, validated, and described by a clear message.
29. **Why avoid force-pushing shared branches?** It rewrites remote history and can disrupt collaborators.
30. **How do you contribute safely?** Create a branch, make a focused change, test, push, open a pull request, respond to review, and merge under project rules.

## Quick Revision

- Stage changes: git add
- Record changes: git commit
- Inspect state: git status
- Download remote history: git fetch
- Download and integrate: git pull
- Upload commits: git push
- Reverse a shared commit: git revert
- Inspect local reference history: git reflog

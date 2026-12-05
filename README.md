# Git and GitHub Practical Assignment

## Project Overview

This repository demonstrates practical knowledge of **Git and GitHub**, including version control, repository management, branching, merging, collaboration, and remote repository operations.

The objective of this assignment is to understand how developers use Git and GitHub to manage source code and collaborate on software development projects.

## Objectives

- Understand Git and version control.
- Create and manage local Git repositories.
- Work with branches and commits.
- Synchronize local and remote repositories.
- Resolve merge conflicts.
- Create and manage Pull Requests.
- Fork repositories and contribute to other repositories.
- Use advanced Git commands for version control.

## Technologies Used

- **Git** – Distributed version control system.
- **GitHub** – Cloud-based platform for hosting Git repositories.
- **Git Bash / Terminal** – Command-line interface for Git operations.

## Tasks Performed

### 1. Repository Initialization and Basic Operations

- Initialized a Git repository.
- Created and managed files.
- Added files to the staging area.
- Committed changes.
- Practiced staging and unstaging files.

Commands:
```bash
git init
git status
git add .
git commit -m "Initial commit"
git restore --staged <filename>
git reset
```

### 2. Remote Repository Operations

Connected the local repository to GitHub and practiced synchronizing changes.

Commands:
```bash
git remote add origin <repository-url>
git remote -v
git push origin main
git pull origin main
git fetch origin
git merge
```

### 3. Branching and Merging

Created and managed different branches to work on separate changes.

Commands:
```bash
git branch
git branch <branch-name>
git checkout -b <branch-name>
git switch main
git merge <branch-name>
git push origin <branch-name>
```

### 4. Merge Conflict Resolution

Practiced identifying and resolving merge conflicts when changes from different branches overlap.

Steps:
1. Create changes in different branches.
2. Merge the branches.
3. Identify conflicting files.
4. Resolve conflicts manually.
5. Stage the resolved files.
6. Commit the changes.

### 5. Git Reset Operations

Practiced different reset options to understand how Git manages commit history and the staging area.

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

**Note:** `git reset --hard` discards uncommitted changes and should be used carefully.

### 6. Interactive Staging

Used interactive staging to select specific changes from a file.

```bash
git add -p
```

### 7. Forking and Pull Requests

Practiced contributing to another repository using GitHub.

Activities:
- Forked the original repository.
- Worked with the forked repository.
- Created branches and pushed changes.
- Created Pull Requests.
- Practiced cross-repository collaboration.

### 8. Stashing and Other Git Operations

Practiced additional Git commands:

```bash
git stash
git stash pop
git rm <filename>
git revert <commit-id>
```

These commands help manage temporary changes, remove tracked files, and safely reverse commits.

## Repository Information

| Description | Link |
|---|---|
| Main Repository | [git-assignment](https://github.com/vishantrathi/git-assignment) |
| Forked Repository | [git-assignment-fork](https://github.com/fourierdata/git-assignment-fork) |
| Pull Request 1 | [View PR #1](https://github.com/vishantrathi/git-assignment/pull/1) |
| Pull Request 2 | [View PR #2](https://github.com/vishantrathi/git-assignment/pull/2) |

## Project Structure

```text
git-assignment/
│
├── git-assignment-fork/
├── README.md
├── b2_file.txt
├── challenge.txt
├── challenge.txtjkswn
├── extra.txt
├── file1.txt
├── file2.txt
├── forked.txt
├── g1_file.txt
├── initial.txt
└── temp.txt
```

## Key Learnings

After completing this assignment, I gained practical experience in:

- Understanding Git's version control system.
- Managing repositories and commit history.
- Creating and switching between branches.
- Merging branches and resolving conflicts.
- Working with GitHub remote repositories.
- Forking repositories and submitting Pull Requests.
- Using advanced Git commands.
- Understanding collaborative development workflows.

## Conclusion

This practical assignment helped me understand how Git and GitHub are used in real-world software development.

I learned how to track code changes, maintain different versions of a project, collaborate with other developers, and manage code using branches and Pull Requests.

**Git and GitHub are essential tools for modern software development and DevOps workflows.**

---

**Author:** Vishant Rathi

**Repository:** [GitHub - git-assignment](https://github.com/vishantrathi/git-assignment)

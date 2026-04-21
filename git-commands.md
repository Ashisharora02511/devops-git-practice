# Git Commands Cheat Sheet

| **Category** | **Command** | **Description / Use** | **Example** |
|--------------|------------|---------------------|------------|
| **Setup & Config** | `git init` | Initialize a new Git repository | `git init` |
|  | `git config` | Set username/email or view config | `git config --global user.name "Your Name"`<br>`git config --global user.email "your@email.com"`<br>`git config --global --list` |
| **Basic Workflow** | `git add` | Stage files for commit | `git add file.txt` |
|  | `git commit` | Commit staged changes with a message | `git commit -m "Commit message"` |
|  | `git status` | Check current repository status | `git status` |
|  | `git log` | View commit history | `git log` |
|  | `git log --oneline` | Compact one-line-per-commit log | `git log --oneline` |
|  | `git log --graph` | Visual commit graph | `git log --graph` |
|  | `git diff` | Show unstaged changes | `git diff` |
|  | `git diff --staged` | Show staged changes | `git diff --staged` |
|  | `git show <commit>` | Show details of a commit | `git show <commit-hash>` |
|  | `git restore` | Restore file to last committed state | `git restore file.txt` |
|  | `git rm --cached` | Remove file from tracking but keep it locally | `git rm --cached file.txt` |
| **Branching** | `git branch` | List or create branches | `git branch` |
|  | `git checkout <branch>` | Switch to branch | `git checkout feature-1` |
|  | `git switch <branch>` | Switch to branch (modern) | `git switch feature-1` |
|  | `git checkout -b <branch>` | Create and switch to new branch | `git checkout -b feature-2` |
|  | `git branch -d <branch>` | Delete a local branch | `git branch -d feature-2` |

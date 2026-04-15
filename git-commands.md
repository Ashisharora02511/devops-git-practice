

# Setup and Config

- initializes new git  repository
## Command
  ```bash
   git init

 ```
## git config

- add git user details like user name and email
- view config values
## command
```bash
 git config --global user.name "name"
 git config -- global user.email "email"
 git config --global --list

```
# Basic workflow
## git add
- add file to stage to commit
- you use . to add all files to commit
## command
```bash
 git add git-commands.md
```
## git commit
- saves your stage changes to repostiroty with message
## command
```bash
git commit -m "added git command file"
```
# view chnages
## git status
- show tacked file with modification need to commit
## command
```bash
git status

```
## git log 
- check the commit history with detail ho who when why chnages
## command
```bash
 git log
```
## git log one line
- used to show one line log history
```bash
git log --oneline
```
## git diff
- changes you made but not added yet 
```bash
git diff
```

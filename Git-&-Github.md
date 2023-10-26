# Git
Here are most of the commands needed for using git in a project with multiple people.

All of these should be ran in the shell.

## Git Setup
```bash
git config user.email [github_email]
```
```bash
git config user.name [github_username]
```

This will change your config for the directory (git repo) you are in

## Branches

### Creating Branches
```bash
git checkout -b [branch_name] origin/main
```
Note: the origin/main at the end is what the new branch will be based on, if you do not do this, the changes of the branch you were on will be moved over to the new branch

### Checkout Branch
```bash
git checkout [branch_name]
```

## Managing Remote

### Get Remote
This should be done before you begin coding, it is essential when working on a repo that is having active development by multiple people
```bash
git fetch --all
```
Note: This does not change your current branch, just brings the remote code on github to your local machine.

### Merging Main
When working on projects with multiple people, it is important to always be working with the most recent changes, to avoid issues with conflicts.

This should also be done before you begin a coding session.
```bash
git merge origin/main
```

Note: This *will* modify your current branch, and may result in conflicts if working on code other developers worked on.

## Making Changes

### Staging
Staging is the middle ground between untracked and commited, use the vscode git integration for a visual view of the files being staged/comitted/changed

**Staging all**
```bash
git add -A
```

**Staging specific**
```bash
git add [regex matching files]
```
ie: `git add *.c`


### Committing
```bash
git commit -m "a wonderful commit message describing changes made"
```

### Pushing
```bash
git push origin [branch_name]
```
if there are errors pushing, fetch & then merge all changes.

### Removing Changes
If you have changes you want gone, do the following:
```bash
git reset --hard HEAD
```

## Pull Requests
After pushing your code up, go to Github
- Click pull requests
- Click "New Pull Request"
- Select your branch name on the "compare" side
- Click "Create pull request:

Pull request should be approved by a team member before being merged.

**Team Members**: Do not merge other peoples code, only review the changes and leave merging to the developers discretion

Code should be reviewed, don't just blindly approve and merge.
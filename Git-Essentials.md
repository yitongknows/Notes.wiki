## Overview
1. Download [Git](https://git-scm.com/)
2. Open GitBash
3. cd to a target repository

### create a repo for the current folder
```
git init
```
### create a new repo in the current folder
```
git init {new folder name}
```
### clone a remote repo
```
git clone
```
### create a README file
```
notepad README.md
```
### check staging status
```
git status
```
### add one file in staging
```
git add {file_name}
```
### add all files in staging
```
git add .

// or to include any deleted file

git add --all
```
### to commit
```
git commit
```
### to commit with a message
```
git commit -m"{input message}"
```
 ### check what branch is in your local
```
git branch
```
### create a new branch
```
git branch {branch_name}
```
### switch among branches
```
git checkout {branch_name}

// or create and switch to a branch

git checkout -b {branch_name}
```
### to delete a branch
```
git -d dev
```
### merge with master
```
git merge master
```
### merge with branches
```
git merge {branch_name}
```
### add a remote repo to local
```
git remote add origin {url}
```
### check branches in remote repo
```
git remote
```
### push a local repo to remote repo
```
// -u allow us to track the changes on the remote

git push -u origin master
```
### fetch any changes 
```
git fetch
```
### pull down any changes and merge
```
git pull {remote} {branch}

//

git pull origin master
```
### push the changes to the remote repo
```
git push origin master
```
### clone a repo from remote
```
git clone {url_of_remote_repo}
```
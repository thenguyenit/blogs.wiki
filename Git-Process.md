# My interesting git model

Git model for myself that I think simple for branching, deploy management and understanding.

![Git Model](https://raw.githubusercontent.com/thenguyenit/blogs/master/images/Git-flow.png)

<br>

# Branch information:

## Feature branch 

**Branch name convention:** feature/*

May branch checkout from: **master**

```
$ git checkout -b feature/JIRA-ID origin/master
```

After develope has finished must be verified on an independent environment for functional testing, after that make a pull request or merge to **release/*** branch automatically.

Feature branch and feature environment should run unit test and auto deployment on an independent environment for functional testing http://feature-a.test.env/

## Release branch

**Branch name convention:** release/*

May branch checkout from: **master**

Release branch can use for integration testing and user acceptance test. After finished testing must merge back to **master** via merge request

#### Finishing release branch

When the state of the release branch is ready to become a real release

Must merge back to master and create a tag version:
```
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff release/1.2
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2
```

<br>

### Hotfix branch

**Branch name convention:** hotfix/**

May branch checkout from: **master**

After finished must merge back to **master**

Create a tag version:

```
$ git tag -a 0.6 -m "Version 0.6"
$ git push origin --tags
```

## Undo

**git reset** Commit level
```
git reset [--hard|–soft] HEAD~2
```
Common use cases:
- **Discard commits** in a **private branch** or throw away uncommited changes

**git reset** File level
```
git reset HEAD~2 foo.php
```
Common use cases:
- This command will fetch the version of foo.php in the 2nd-to-last commit and stage it for the next commit
 
**git checkout** Commit level
``` 
git checkout HEAD~2
``` 
Common use cases:
- Switch between branches or inspect old snapshots <br>

```
git checkout HEAD~2 foo.php
```
Common use cases:
- Discard changes in the working directory
- Checking out a file is similar to using git reset with a file path, except it updates the working directory instead of the stage

**git revert** Commit level
```
git revert HEAD~2
```
Common use cases:
- Undo commits in a **public branch**

<br>

**References:**
- [Git tutorial: using branches](https://www.atlassian.com/git/tutorials/using-branches)
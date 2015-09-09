# Source Code and Release Management

## General Git Principles

Git - a modern Source Control System. Here are features of Git that are important to understand for the purpose of this article.
* Git repository contains all the code of the project including all its history
* Git is a graph where nodes are commit points.
* Every commit point (except for original Genesys) has its parent point
* A branch is a sequence of commits. The primary branch (called **master**) is created automatically
* Every new branch is just a new commit. When a branch B is created as a subbranch of A, it is just a new commit. At the time the branch is created, we have 2 different points to the identical code base. However commits for branch A and commits for branch B will have different predecessors, and development in different branches would be maintained simultaneously.
* Size of repository depends on number of commits, not on number of branches. Each branch is a trivial commit without source changes.

### Local and remote repositories

A local repository can be created in any directory. This is a feature of git which is highly overlooked. Once somebody needs to edit text documents and keep history, a local git repository can be created by a simple command
```
git init
```
Once a repository is created it can be used to save and commit changes. The whole history is maintained locally and any previous version can be retrieved. First - use following command to see all commits:
``` 
git log
```

Once the list of commits is specified one can revert to any previous commit by using command
```
git checkout <commit-token>
```


## Proposed structure of Java project

## Proposed structure of non-Java project


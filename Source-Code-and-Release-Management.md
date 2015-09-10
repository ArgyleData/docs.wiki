# Source Code and Release Management

## General Git Principles

Git - a modern Source Control System. Here are features of Git that are important to understand for the purpose of this article.
* Git repository contains all the code of the project including all its history
* Git is a graph where nodes are commit points.
* Every commit point (except for original Genesys) has its parent point
* A branch is a sequence of commits. The primary branch (called **master**) is created automatically
* Every new branch is just a new commit. When a branch B is created as a subbranch of A, it is just a new commit. At the time the branch is created, we have 2 different points to the identical code base. However commits for branch A and commits for branch B will have different predecessors, and development in different branches would be maintained simultaneously.
* Size of repository depends on number of commits, not on number of branches. Each branch is a trivial commit without source changes.
* When a project is supposed to be used as a starting point of another project, it can be forked. Fork creates a separate repository. 

### Local and remote repositories
TBD

## Proposed structure of Java project
There are at least two dimensions upon which we could divide a project into branches.
### Snapshot/Release dimensions
A release is a marked/labeled version of software ready for deployment and distribution. Once a release branch has been created, it is not supposed to be edited. The only changes which are expected are hotfixes, i.e. fixed for detected errors. Every release has its number, say, 1.0.6.

A snapshot represents a prospect for a new release. While code is still is in development, shapshots are built continuously for debugging and testing purposes. A snapshot is supposed to have a version next after the current release. For example, if a current release is 1.0.6, then a snapshot version could be 1.0.7-SNAPSHOT. If next release is supposed to be a major release, then snapshot could be 1.1.0-SNAPSHOT or 2.0.0-SNAPSHOT.

### Team dimension
It is a good practice to keep **master** branch for stable versions of the code. It is not recommended to put untested code into **master**. Ideally there should be no commits to **master** other than merging and hot fixes.

For developers there is normally a designated development branch called **develop**. This is the highest branch whereto developers can commit their changes before full QA cycle. This branch can also be used for QA.

If **develop** branch does not exist yet, it can be created on a local repository and pushed to remote repository.
```
git checkout -b develop
git push origin develop
```
After these two commands **develop** branch will exist on both local and remote repositories and its content will be identical to one on **master**. However from now on commits to **master** and **develop** will be independent.

A few useful commands:
```
To switch between branches
  git checkout develop
    - switch to a branch develop
  git checkout master
    - switch to a branch master
  git branch
    - show branches (highlighting current one)
```

## Rules of proper behavior when working on branch

An ultimate purpose of any branch to get merged into a parent branch. And while working on a sub-branch there is always a chance that a sub-branch may get out of sync with a parent branch. Possible causes could be:
* The parent branch has another sub-branch which got merged into parent branch
* The parent branch undergoes some hotfixes because of production mishaps

Therefore **RULE 1:** Synchronize a branch with a parent branch often. 

At least daily. To do that use a sequence of commands (here we synchronize develop with master):
```
  git checkout master        # switch to parent branch
  git pull                   # get latest changes from remote repository
  git checkout develop       # switch back to development branch
  git merge master           # merge with parent
```

There is a chance that merge fails - normally when changes made to **develop** conflict with changes made independently to **master**. In such case **develop** branch needs to be fixed. A rule of thumb is - take off (logically) changes from **develop** and re-apply them anew on the updated version of **master**.

**RULE 2:** There should be a branch used by QA for testing. There are 2 main scenarios.

Scenario 1: **develop** branch is used to deliver results to QA 

``` master --> develop ```

In such scenario:
* developers check in their code to **develop** branch
* once a **develop** branch is ready for QA, it gets frozen. 
* During freeze time no more pushes are allowed for **develop** except for bug fixes. 
* Once **develop** gets fixed (and presumable merged to **master**), it gets unfrozen and developers can commit to **develop** again
* Once **develop** is unfrozen, every developer needs to pull **develop** to make sure all fixes made to **develop** have been applied to a local repository

Scenario 2: there is a branch between **master** and **develop** (here we call it **stable**)

``` master --> stable --> develop ```

In such scenario:
* branch **stable** belongs to QA
* developers check in their code to **develop** branch
* once the code is ready for testing, QA merges **develop** into **stable** (perhaps freezing **develop** for a brief moment). Then **develop** is given back to developers, while QA tests code on **stable**
* while QA tests in **stable** development takes place. Once **stable** is fully tested, it has to be merged into **develop**
* once **stable** is backmerged to **develop**, every developer should pull **develop** to synchronize one's code with **develop**.

For small development teams Scenario 1 could be more appropriate. With this scenario we have less branches, less merges and therefore less overhead. Of course, freezing **develop** is a restriction, but developers may continue development in local repository without pushing it to remote and stay in development cycle. Besides, if there are errors during QA, developers are likely to be tied up to fix them.

For bigger development teams Scenario 2 could be preferable since it freezes **develop** only for a short time. Developers have their own branch and QA have their own branch. The downside is that when merging **stable** into **develop** may break the latter, and it will be frozen anyway (until the break is fixed)

## Proposed structure of non-Java project


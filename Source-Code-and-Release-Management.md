# Source Code and Release Management

# UNDER CONSTRUCTION
# START OF VERIFIED CHANGES
# Proposed structure of Java project

There are at two states of the codebase - **release** and **snapshot**.

- A release is a marked/labeled version of software ready for deployment and distribution. Once a release branch has been created, it is not supposed to be edited. The only changes which are expected are hotfixes, i.e. fixed for detected errors. Every release has its number, say, 1.0.6.
- A snapshot represents a prospect for a new release. While code is still is in development, shapshots are built continuously for debugging and testing purposes. A snapshot is supposed to have a version next after the current release. For example, if a current release is 1.0.6, then a snapshot version could be 1.0.7-SNAPSHOT. If next release is supposed to be a major release, then snapshot could be 1.1.0-SNAPSHOT or 2.0.0-SNAPSHOT.

**_Example - releases history_**
```
    1.0.0-SNAPSHOT 
                    1.0.0
    1.0.1-SNAPSHOT
                    1.0.1
```

## Actors and roles
There are following 3 roles involved in the project:
- release engineer
- QA engineer
- developer

### Release Engineer

Role of release engineer includes following chores:
- maintaining branch **master**
- creating release tags for **master** commits
- periodically merging **develop** to **master**

### QA Engineer

Role of QA engineer includes following chores:
- freezing **develop** before QA cycle starts
- running QA on **develop** branch
- report bugs detected while testing **develop**
- have developers fix bugs in **develop**
- retest once bug fixes have been pushed to **develop**
- if needed request rollback of features that failed to work in **develop**
- request merging **develop** into master
- run testing in **master**, if needed request fixing bugs there
- if there were fixes in **master**, merge them to **develop** and retest
- at the end of cycle unfreeze **develop**

### Developer
- during every spring define enhancements (changes not requiring any specific testing except for regression) and features (code changes requiring specific extra testing)
- maintain subbranches of **develop** as needed for a project
- by the end of the development cycle push all enhancements to **develop**. Push all completed features into appropriate feature branches (under **develop**). Depending on QA schedule, merge features scheduled for current QA cycle to **develop**.
- once a QA cycle started, **do not push any new developments** to **develop** branch
- promptly fix all bugs detected during QA cycle
- once QA cycle is finished, be ready to fix any possible errors in **master**
- if there are any errors in **master**, downmerge fixes to **develop**, make sure **develop** is not broken
- once **develop** is unfrozen downmerge bug fixes to all sub-branches of **develop**


# Proposed Repository structure 
```
  master   <--   develop  [<-- inProcess
                              [<-- user_klm]
                              [<-- user_pqr]
                          ]
                          [<-- feature_abc
                              [<-- user_efg]
                              [<-- user_jkl]
                          ]
                          [<-- feature_xyz
                              [<-- user_tuv]
                              [<-- user_wxy]
                          ]                          
```

Roles of each branch:
- **master** a branch of deployable versions that belongs to release management.
- **develop** is a meeting point between developers and QA. During development cycle developers push their changes to this branch. During QA cycle developers should not push anything to **develop** except QA-initiated hotfixes.
- **inProcess** is a suggested branch for changes that will definitely make into new release. These include enhancements, refactoring and other work that does not add any new significant testing. All unit-tested changes to **inProcess** will be merged to **develop** for a QA cycle. This branch can have subbranches for whatever reasons, most likely to provide private branches for different developers.
- **feature_xxx** - feature branches for features to add to the product. These features usually require some additional testing. The feature may or may not make it into **develop** during current sprint depending on testing capacities.

The following diagram shows a process flow of development, QA and release management.

```
STAGE     - - - - - - - - BRANCHES - - - - - - - - -

          master    develop  subdevelop1 subdevelop2
DEV         :          * <------merged
DEV         :          * <-----------------merged
QA          :     <FROZEN>        :           :
QA          :        test         :           :
QA          :      fix bugs       :           :
QA          :       tested        :           :
QA          * <-----merged        :           :
QA                <UNFROZEN>      :           :
DEV                 merged------> *           :
DEV                 merged------------------> *      

```

# Git Cheatsheet
While Git has been eloquently documented ([here](https://www.atlassian.com/git/tutorials/) for example), here I explicitly put some commands relevant to our topic.

## Useful Git global commands

These commands set global features for Git. They can be run from any place - all those settings are set per user name.
```
git config --global user.name "First Last"
    Once you let Git know your name, all your changes will be marked by your name rather than you userid.

git config --global push.default current
    This is a very useful setting. It tells Git that your local branch names are identical to those
    on remote repository. Once this is set, you can push your new local branches to remote repositories
    without extra typing.
```
Many other global commands could be found in docs.

## Creating a local repository
Within this document we will not address creating a new remote repository. All local repositories are clones of existing corresponding repositories in Github. It is convenient to keep all local repositories within some generic local space such as ``` ~/git ``` or ``` ~/source ```. The choice of local repository location is not legislated.

To clone existing Github repository to your machine use ```git clone``` command.
```
irving-macpro:git irvingrabin$ pwd
  /Users/irvingrabin/git
irving-macpro:git irvingrabin$ git clone git@github.com:ArgyleData/ML.git
  Cloning into 'ML'...
  remote: Counting objects: 3283, done.
  remote: Compressing objects: 100% (12/12), done.
  remote: Total 3283 (delta 4), reused 0 (delta 0), pack-reused 3271
  Receiving objects: 100% (3283/3283), 426.81 MiB | 1.11 MiB/s, done.
  Resolving deltas: 100% (1684/1684), done.
  Checking connectivity... done.
irving-macpro:git irvingrabin$ cd ML
irving-macpro:ML irvingrabin (master) $
```
Once clone is done, a remote repository address gets recorded and is available from now with the name **origin**.

## Branches management

It is highly recommended to install Git Prompt
- for Mac Os use [https://gist.github.com/trey/2722934](https://gist.github.com/trey/2722934)
- for Linux use [http://code-worrier.com/blog/git-branch-in-bash-prompt/](http://code-worrier.com/blog/git-branch-in-bash-prompt/)

This tool would let you know which branch you are in. Below there is a sample dialog of my console. You can see right away which branch I am currently in.
```
irving-macpro:~ irvingrabin$ cd git/extract
irving-macpro:extract irvingrabin (develop) $
```

### Displaying your current branch
Whether or not you have Git Prompt, the following command will show all the branches you have in your local repository and which branch is currently active.
```
irving-macpro:extract irvingrabin (develop) $ git branch
  * develop
    master
```

### Changing to another existing branch
```
irving-macpro:extract irvingrabin (develop) $ git checkout master
  Switched to branch 'master'
  Your branch is up-to-date with 'origin/master'.
irving-macpro:extract irvingrabin (master) $
```

### Creating a local sub-branch of certain branch
First, you need to be in a parent branch to create its child. Once you are there, use ```checkout -b``` command.
```
irving-macpro:extract irvingrabin (master) $ git checkout develop
  Switched to branch 'develop'
  Your branch is up-to-date with 'origin/develop'.
irving-macpro:extract irvingrabin (develop) $ git checkout -b feature_abc
  Switched to a new branch 'feature_abc'
irving-macpro:extract irvingrabin (feature_abc) $
```

### Saving a local sub-branch to remote repository
```
irving-macpro:extract irvingrabin (feature_abc) $ git push origin feature_abc
  Total 0 (delta 0), reused 0 (delta 0)
  To git@github.com:ArgyleData/extract.git
   * [new branch]      feature_abc -> feature_abc
irving-macpro:extract irvingrabin (feature_abc) $
```
From now on a new branch permanently exists on the remote repository.

NOTE. It is highly recommended to erase local repository and clone it again once in a while. Especially in the situations where you need to delete certain branches, which is much easier to do from Github UI. While this can be done in command line, eventually discrepancies will creep on. It is recommended to find a moment when all local changes have been pushed, simply delete the local repository and re-clone Github again. This is the only way to guarantee that your local copy is identical to the remote repository.

## Development chores

### Morning pull

If you are not the only one developer on the branch, then there is a chance that other developers have pushed their changes to the remote repository. To stay in synch it is recommended to run following command every morning. 
```
irving-macpro:extract irvingrabin (feature_abc) $ git checkout develop
  Switched to branch 'develop'
  Your branch is up-to-date with 'origin/develop'.
irving-macpro:extract irvingrabin (develop) $ git pull
  Already up-to-date.
```
Also always run pull before every push.

NOTE. ```git pull``` pulls data from remote repository only for the current branch. If you are working on multiple branches this command requires accuracy. ```git up``` refreshes all branches, but it is not a part of standard Git and needs to be installed separately.

### Merging down
Without ```git up``` installed, merging down would take following steps 
```
```

# END OF VERIFIED CHANGES

##Sub-develop branches

To create a sub-branch of develop one needs to get into develop branch and then create a sub-branch:
```
git checkout develop
git checkout -b <branch-name>
```
Once a sub-branch exists, from now on one can go directly to that branch by issuing
```
git checkout <branch-name>
```
To push a new branch to a remote repository use following command:
```
git push origin <branch-name>
```

###Branch names
There are 2 most popular conventions to name sub-branches
* by feature. If for example we develop a new database engine for a project, the branch could be **feature-database**. These branches usually get disposed of once a new feature has been incorporated into a parent branch.
* by developer. If a developer wants to have a personal branch, recommended convention is **user-jdoe**. These branches tend to persist after multiple merges into a parent branch, but it is important to proactively synchronize them.

While those naming conventions may be optional in small groups of developers, it is a good habit to use them.

## A typical behavior pattern for a developer during Sprint cycle

###Rule 1. Merge down

Every developer should stay in one's branch. It could be **develop**. It could be **feature-abc** or **user-xyz**. If there is more than one developer on a branch then it is a good idea to start a day with merging from the parent branch. 
```
   git merge <parent>
```

There is a chance that changes made to a parent branch conflict with your local commits (not pushed yet). While this may be an obstacle, there is no way around - our changes need to be consistent with other people's changes. The rule of thumb is - first commit takes priority, and new changes need to be fixed to be in accord with old ones. It is always a good idea for developers to cooperate on the best way of merging changes. Having this synchronization frequent is the best way to detect and resolve conflicts fast. 

###Rule 2 - always provide meaningful messages to local commits

When we look at the branch history (```git log``` or ```git log --graph```) we can see the commits with their opaque IDs and messages created for each commit. It is a good idea to make those messages descriptive. Even better, if the task is documented int Issue Tracking system, it could be a good idea to put a reference to the ticked directly into the message. For example, if we have a Pivotal Tracker item 12345678, then a commit command could be like this:
```
   git commit -m '[#12345678] - adding consistency check on ...'
```

###Rule 3 - pulling before pushing

If there is a chance that somebody else may be working on the same branch, always use pull before pushing. Pull will merge your changes with other people changes, and if there is no conflicts, you can push right away. If there is a conflict, it needs to be resolved before pushing to your branch.


###Rule 4 - pull requests

If the parent branch is owned by another developer (group) that the current branch, the developer pushes into one's own branch and creates a pull request - for parent branch owner to pull developer's changes. This is also a way to make one's changes visible for code reviews and discussions.

A pull request can be created from command line by using ```git request-pull``` command. However **github** offers a more intuitive way of creating pulling requests, and this is a recommended course of actions.

##Rule 5 - merging up

Whoever owns the parent branch (the same developer or another one who received a pull request) eventually merges a sub-branch to the parent branch. After the merge a parent branch contains all info from the sub-branch including full commit history.
```
   git checkout <parent>
   git merge <sub-branch>
```

Of course, conflicts need to be resolved and fixed in parent branch. If a sub-branch has been created to deliver a feature, we might not need to keep it. In such case we could use **github** to delete a sub-branch. If this is a well known branch, then we may need to get back to it and continue our development.
```
   git checkout <sub-branch>
```

_NOTE. If we merge up to or down from **master**, there will be conflicts in **pom.xml** files, because **master** contains release version and any sub-branch contains SNAPSHOT versions. These conflicts need to be resolved manually and committed/pushed immediately after merge._ 
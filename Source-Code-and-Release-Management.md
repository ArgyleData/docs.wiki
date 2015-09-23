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
- **master** a branch of deployable versions that belongs to **Release Engineer**.
- **develop** is a meeting point between developers and QA. During development cycle developers push their changes to this branch. During QA cycle developers should not push anything to **develop** except QA-initiated hotfixes.
- **inProcess** is a suggested branch for changes that will definitely make into new release. These include enhancements, refactoring and other work that does not add any new significant testing. All unit-tested changes to **inProcess** will be merged to **develop** for a QA cycle. This branch can have subbranches for whatever reasons, most likely to provide private branches for different developers.
- **feature_xxx** - feature branches for features to add to the product. These features usually require some additional testing. The feature may or may not make it into **develop** depending on testing capacities.


# END OF VERIFIED CHANGES

We will have two fixed branches for every repository - **master** and **develop**.

These branches will have very specific functions. These functions need to be understood very precisely, because generic words are interpreted by different people differently. Furthermore, different companies used different policies and it is not our goal to follow policies from past lives. We need to agree on new meanings of the words and use them consistently.

**master** branch is used for fully tested release-ready code. Ideally every commit to **master** should be eligible for deployment. Practically there is a chance that merge fails or some errors make a commit to master broken. Once **master** branch is fixed, it is eligible for release cut.  

**develop** branch is the highest branch whereto developers can commit their changes before full QA cycle. If there is one or a handful of developers, they could work in parallel in the **develop** branch. 

Sometimes it might make sense to have sub-branches under **develop** with **develop** as a merging point. Once development in the sub-branch is finished, the code is either directly merged into **develop** or a pull request is made to owner of **develop** to merge changes.

**develop** branch will be used for testing during QA cycle. During this time it will be frozen and unavailable for pushing.

Below **develop** branch there could be as many branches as developers deem necessary. _**The important thing to know is that this branch is frozen whenever QA cycle starts.**_ 








Once the code in **develop** is ready for testing, there are 2 main options:

* If we have a **stable** branch between **master** and **develop**, it is frozen for changes most of the time. During QA cycle **stable** gets unfrozen, **develop** gets merged into **stable**, and **stable** gets frozen again (no changes except for bug fixes). During QA cycle **develop** branch is fully available for further development, while all bug fixes are made directly to **stable**. Once QA is completed, all **stable** changes are pulled and committed back to **develop**, then it is a responsibility of each developer to merge changes in **develop** into an individual branch. Once **stable** is indeed stable it gets merged to **master**.
```
   master    stable    develop   subbranch1  subbranch2
     :          :          * <------merged
     :          :          * <-----------------merged
     :     <UNFROZEN>      :          :           :
     :          * <-----merged        :           :
     :        test         :          :           :
     :      fix bugs       :          :           :
     :       tested        :          :           :
     :     <FROZEN>        :          :           :
     * <-----merged        :          :           :
             merged------> *          :           :
                        merged------> *           :
                        merged------------------> *      
```

* if we use **develop** for both development and testing, then during QA cycle **develop** is frozen and developers don't commit their changes to **develop** until freeze is cancelled. For a small development team (especially for a single developer working on the project) this is a much simpler and usually a sufficient arrangement. However **develop** needs to be merged to **master** immediately before unfreezing, otherwise we may lose a tested version.
```
   master    develop   subbranch1  subbranch2
     :          * <------merged
     :          * <-----------------merged
     :     <FROZEN>        :           :
     :        test         :           :
     :      fix bugs       :           :
     :       tested        :           :
     * <-----merged        :           :
           <UNFROZEN>      :           :
             merged------> *           :
             merged------------------> *      
```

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

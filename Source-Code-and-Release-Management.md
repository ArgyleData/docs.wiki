# Source Code and Release Management

## Proposed structure of Java project
There are at least two dimensions upon which we could divide a project into branches.

### Snapshot/Release dimensions
A release is a marked/labeled version of software ready for deployment and distribution. Once a release branch has been created, it is not supposed to be edited. The only changes which are expected are hotfixes, i.e. fixed for detected errors. Every release has its number, say, 1.0.6.

A snapshot represents a prospect for a new release. While code is still is in development, shapshots are built continuously for debugging and testing purposes. A snapshot is supposed to have a version next after the current release. For example, if a current release is 1.0.6, then a snapshot version could be 1.0.7-SNAPSHOT. If next release is supposed to be a major release, then snapshot could be 1.1.0-SNAPSHOT or 2.0.0-SNAPSHOT.

**_Example - releases history_**
```
    1.0.0-SNAPSHOT 
                    1.0.0
    1.0.1-SNAPSHOT
                    1.0.1
```

### Team dimension
It is a good practice to keep **master** branch for stable versions of the code. It is not recommended to put untested code into **master**. Ideally there should be no commits to **master** other than merging and hot fixes.

Below **master** there should be a branch for testing where QA engineers test the code. Traditionally this branch (if exists) is called **stable** because most of the time it contains the latest fully tested code. This could is supposed to be merged into **master**. It is still a good idea to keep this branch separately from **master** which is supposed to have latest fully tested code all the time.

```
   master <-- stable <-- develop [ <-- userbranch ] 
```

Sometimes **stable** is combined with **develop** and then the name **develop** prevails.

If there is more than one developer on the project, it might make sense to have sub-branches under **develop** with **develop** as a merging point.
```
   master <-- develop [ <-- userbranch ] 
```

**_ PROPOSAL - let's keep only releases on **master** and only snapshots everywhere else. This would greatly simplify the process._**

### Repository structure 

For developers there is normally a designated development branch called **develop**. This is the highest branch whereto developers can commit their changes before full QA cycle. 

When there is just a handful of developers, they could work in parallel in the **develop** branch. 

For a bigger team it may make sense to have sub-branches of **develop** for either features or individual developers. 

Once development in the sub-branch is finished, the code is either directly merged into **develop** or a pull request is made to owner of **develop** to merge changes.

Once the code in **develop** is ready for testing, there are 2 main options:

* if we have a **stable** branch between **master** and **develop**, **develop** gets merged into **stable**, **stable** gets frozen (no changes except for bug fixes). During QA cycle **develop** branch is fully available for further development, while all bug fixes are made directly to **stable**. Once QA is completed, all **stable** changes are pulled and committed back to **develop**, then it is a responsibility of each developer to merge changes in **develop** into an individual branch. Once **stable** is indeed stable it gets unfrozen and eventually merged to **master**.
```
   master    stable    develop   subbranch1  subbranch2
     :          :          * <------merged
     :          :          * <-----------------merged
     :          * <-----merged        :           :
     :     <FROZEN>        :          :           :
     :        test         :          :           :
     :      fix bugs       :          :           :
     :       tested        :          :           :
     :     <UNFROZEN>      :          :           :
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




=======
Actual development may happen directly in the **develop** branch or in sub-branches.

For QA there should be a branch wherefrom QA engineers would get their code for testing. Depending on the size of the project there are 2 main strategies:
1. QA works in **develop** branch. This is the most economical solution since it minimizes branch management. However this usually makes **develop** branch unavailable for developers during QA cycle.









This branch can also be used for QA.

If **develop** branch does not exist yet, it can be created on a local repository and pushed to remote repository.
```
git checkout -b develop
git push origin develop
```
After these two commands **develop** branch will exist on both local and remote repositories and its content will be identical to one on **master**. However from now on commits to **master** and **develop** will be independent.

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

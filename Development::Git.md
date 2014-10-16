# Development on Git #

[Documentation on Git](http://git-scm.com/book)

    example/
    ├── README.md
    └── example-module
        ├── CHANGELOG.md
        └── README.md

## Version Control ##

Git provides us with a way to track the history of a project. Git manages a series of changes known as commits. A series of commits are also known as a branch. An additional construct is known as a tag which points to a specific commit.

Once you have a commit or collection of commits, you can push those changes to the current branch via a `git push`

## Working with the Repository ##
[Documentation on Recording Changes](http://git-scm.com/book/en/Git-Basics-Recording-Changes-to-the-Repository)

See documentation on working with the repository.

## Committing ##
[Documentation on Recording Changes](http://git-scm.com/book/en/Git-Basics-Recording-Changes-to-the-Repository)

Each commit has a hash associated with it (i.e., `dff1311205bffa40ae2bc2276606c31261d8f4ab` ). When referencing a commit, you only need to type the number of characters that would uniquely identify it against the total set of commits of a repository.

Once all the changes that are needed, you can commit your code with the command `git commit`. If your commit consists of only file changes, you can use the command `git commit -a`.

Each commit also has an associated message. That message should pertain to a single bugfix or feature request. Meaning, that when you are working on the code, you should only be working on a single task. Use the issue reporting format for the message contents.

### Branching ###

[Documentation on Branching](http://git-scm.com/book/en/Git-Branching-What-a-Branch-Is)

Branches are a subset of the total collection of commits. Branches have an anchor point from when it was created. It then collects a list of commits that occur from the anchor point. All git repositories start with an initial branch called `master`.

    MASTER:   A -> B -> C  #Arrows represent transition, and not the pointer

We can create a new branch with the command `git branch example`

    master:   A ─> B ─> C  #Arrows represent transition, and not the pointer
    example:       └──> D

We can also switch which branch we are currently using with the command `git checkout example`


For our purposes, our branches will be reserved for our SNAPSHOT versions. And the branch names should be the version string for that version.

### Tagging ###
[Documentation on Tagging](http://git-scm.com/book/en/Git-Basics-Tagging)

Tagging is like branching, except it points to a specific commit.

                       tag1
                        |
    master:   A ─> B ─> C
    example:       └──> D

We can create a lightweight tag using `git tag tag1`.

Tags should be used for releases, and should be the version string (i.e., `2.3.5`).
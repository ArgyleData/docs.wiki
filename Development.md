Project Development
===================

Overview
--------

In the end, there should be a repository for each ArgyleData product or component. Each repo should also have a lead who performs the version control chores at the end of every sprint.

Each project should contain the following to reach maturity: 
  * [Version Control](#version-control)
  * [Building](#building)
  * [Testing](#testing)
  * [Deployment](#deployment)

When a project reaches maturity, the 1.0.0 version can be tagged.

The method for performing each of these steps will be different depending on the tools or language being used. 

Each project should outline the tools being used, and any differences from the Standard Operating Procedures.

## Version Control ##

Version Control means that a project can maintain one or more versions. Recall the code of a particular version. And Documents those versions. There are several tools used by the project that have documented strategies. A project is not required to document how it is implementing version control if that project is using one of the documented strategies. 

  * [Git](/ArgyleData/docs/wiki/Development::Git)
  * [Maven](/ArgyleData/docs/wiki/Development::Maven)

### Version String ###

#### Extra Tags ####

1.2.3-**extra** &mdash; **Marks something is different about this version compared to the standard release**. this can be dependency differences or special releases.

#### Snapshots ####

1.2.3-**SNAPSHOT** &mdash; **Marked with a _extra tag_ "SNAPSHOT" denotes a version currently being developed**. Snapshots should be not be considered for general consumption and should not be considered finished or stable.

#### Bugfix Release ####

1.2.**3** &mdash; **The third version number denotes a Bugfix release**. All Bugfix releases need to include a changelog of changes between versions. A Bugfix usually only responds to bugfix issues, and does not contain changes to the feature set.

#### Minor Release ####

1.**2**.3 &mdash; **The second version number denotes a feature or minor release**. Feature releases can include bug fixes and Feature Requests. This release should also include a changelog.

#### Major Release ####

**1**.2.3 &mdash; **The first version number denotes a major release**. This usually only happens when management it pushing a new version of the product and should include major differences between the previous major release. A major release can also be triggered by a time period from the last major release. Major Releases can start a new changelog if desired.

### Changelog ###

**When you release a new version, a changelog should be generated.** Currently, issue tracking should be done on **Pivotal Tracker**, which provides a little button next to the issueID for a link directly to the Feature or Bugfix. Issue tracking could also be done using **GitHub's Issue Tracker**, just be sure to include a link to the issue no matter which issue tracking method used.  Features and Bugfixes should also provide a brief description on the bug or feature. These reports should be mentioned in the commit message and logged on the changelog.

**A Changelog can either be a list of _Issue References_ or _Issue Reports_** 

**A Commit Report should contain an _Issue Report_**

**Issue Reference**

     [BUG-13435321](https://www.pivotaltracker.com/story/show/13435321)

or

     [REQ-100423](https://github.com/ArgyleData/docs/issues/100432)

**Issue Report**

     BUG-13435321: Record not Recorded
     ---------------------------------
     [Link](https://www.pivotaltracker.com/story/show/13435321)
     
     Resolved issue when insertion would result in a record being corrupted when
     the rowId was not unique.

or

     REQ-100423: Button to Solve Problems
     ------------------------------------
     [Link](https://github.com/ArgyleData/docs/issues/100432)
     
     Added Button that would solve all our problems with a click. Its using the Infinite Improbability Drive
     So a testing harness couldn't be created as the results were unable to be determined.

## Building ##

Building denotes that a project should include instructions on requirements and instructions on how to build the project. There are a few build tools used, with deployment strategies that can be implemented.

* [Rake](/ArgyleData/docs/wiki/Development::Rake)
* [Maven](/ArgyleData/docs/wiki/Development::Maven)

## Testing ##

  Testing means that there are procedures and/or methods for a project to ensure against regression and functionality loss. All projects should have either documentation to test and/or a testing suite. **Testing should always occur before committing code and before deployment**.

* [Maven](/ArgyleData/docs/wiki/Development::Maven)

## Deployment ##

  Deployment means that a project not only can package itself into either a Jar, RPM, or tar.gz file(s). But can upload that into a repository. Projects need to document the deployment strategy implemented as well as how to use the resulting file(s).

* [Maven](/ArgyleData/docs/wiki/Development::Maven)
* [Artifactory](/ArgyleData/docs/wiki/Development::Artifactory)

### Jar ###

  A Jar deployment is when the project is compiled as a collection of jars and uploaded into a repository to be pulled by other projects as dependencies. We currently only use Artifactory as the repository for deployment. A jar file should be defined by the project-name, if a module then a dash followed by the module name, a dash and the version string, and ending with the file extension (i.e., `example-core-1.0.1.jar`).

### Tarball ###

  A tarball is typically used when the project results in a collection of generic folders, files, and executable files. When packaging a tarball it should follow a typical pattern of project name followed by a dash and the version string and ending with the file extension (i.e., `ExampleProject-1.0.0.tar.gz`).

### RPM ###

  RPM (RPM Package Manager) is a file used for installing software onto a system. There are several tools for creating RPM's including plugins for Maven. However, due to the level of expertise needed for working with RPM files, it is highly encouraged to document in the project the method invoked on how the rpm was developed.
Development with Rake
---------------------

Rake is useful for when we develop scripts or need to change or manipulate a binary. Rake uses functions called "tasks" and are called from the command line( i.e., `rake task` )

It is suggested to make a few common tasks,

**prep**: should download any files and dependencies need to perform your build, or detect missing packages needed to perform the build.

**build**: should build the final layout of a system. It doesn't need to be packaged at this step.

**dist**: create the package in a way that is ready to be distributed, either a tar.gz, jar, or rpm file(s).

**deploy**: should perform the deployment of the tar.gz, jar, or rpm file(s)

**clean**: should clean up all the files from the build and dist tasks.

**clean_all**: should clean up all the files in clean, and also clean up the prep files.

**test**: (optional) its not always easy to test these projects or rake files; however there are tools to check source code (i.e., _puppet-lint_ to check puppet rules) and such tools should be called here along with any other methods to test the project.

Documentation should be included in the project describing how to perform all these steps.
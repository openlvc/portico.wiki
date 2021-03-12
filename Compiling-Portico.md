# Compiling Portico

Portico uses a Ant-based build system to manage the process of compiling the source, running unit tests and generating installers. All the artifacts you need to use this are located in the repository, with the exception of the JDK itself.

## Project Layout

On clone, the Portico project will have the following layout:

```
[PROJECT ROOT]
  |-- codebase/
      `-- ant                    // Bash shell script to run the build)
      `-- ant.bat                // Windows batch file to run the build)
      `-- build.xml              // Main Ant build file - subordinate build files are in "profiles")
      `-- build.properties       // Build properties overrides
      `-- build.local            // [GIT IGNORED] File you can create to locally override build properties
      `-- LICENSE.portico
      |-- lib/                   // Contains all dependency libraries)
      |-- profiles/              // Contains set of Ant build files that manage the build process)
      |-- resources/             // Contains build resources: test-data, static content for installers, ...)
      |-- src
          |-- cpp/               // C++ interface, tests and examples
          |-- java/              // Main RTI implementation, tests and examples
      |-- system/                // Contains supporting binaries for the build system)
```

By and large, you won't need to worry about any of this to compile Portico, but it is useful to know where top-level directories and files are, and what content they should contain.

## Running Ant
When running the Ant build you _must use_ the build scripts that are provided. We have some custom extensions that are used in the build, and using the scripts will ensure everything is set up as it should be.

Two scripts are provided. `/codebase/ant` for Linux/Bash, and `/codebase/ant.bat` for Windows Command Prompt. If you are using the Bash script, you must be cd'd into the same directory as the script and then run `./ant <args>`. To ensure your build is working properly, you can call Ant with the project-info flag. This will list the main targets in the build:

```
[tim@nibbler:codebase]$ ./ant -projecthelp
Buildfile: C:\Users\tim\Developer\workspace\opensource\portico\codebase\build.xml
     [echo] Build Version: portico-2.0.4 (build 0)
 [platform] Operating System platform is: win64
[verifyJdk] Verified JDK (x86): c:/Program Files (x86)/Java/jdk1.8.0_144
[verifyJdk] Verified JDK (amd64): c:/Program Files/Java/jdk1.8.0_144
[verifyJdk] Verified JDK (x86): c:/Program Files (x86)/Java/jdk1.8.0_144
[verifyJdk] Verified JDK (amd64): c:/Program Files/Java/jdk1.8.0_144

        Open source, extensible HLA Run Time Infrastructure implementation.

Main targets:

 clean                  Removes all generated build artefacts
 compile                Compile all the production code
 cpp.compile            Compile all C++ interfaces and tests
 cpp.hla13.compile      Compile the full HLA v1.3 interface
 cpp.ieee1516e.compile  Compile the full IEEE-1516e interface
 cpp.strict             Fail the build if required compiler is not installed
 installer              Create an installer package from the sandbox
 java.compile           Compile the core RTI, HLA interfaces, Java test suite and examples
 java.sandbox.jre       Copy JRE into place in sandbox
 release                Clean, run all test sand generate a standard release package
 release.thin           Generate a standard release package, but skip the tests
 sandbox                Create a sandbox environment to test and validate in
 sandbox.full           Build a complete sandbox, JRE included
 test                   Compile and run the automated test suite
Default target: sandbox
```

## Just Build It!

If you just want to get Portico compiled as quickly as possible, all you need to do is the following:

  1. Have JDK v1.8.x installed, with `java` and `javac` available on your command line
  2. Move into the `codebase` directory in a prompt
  3. Run `./ant release.thin`

This will compile all the source code for Java and C++, will generate a "sandbox" (move info below) and
from that sandbox will generate an installer. The resulting products will be in the `codebase/dist` directory.

_Note that `release.thin` will not run the unit tests._


## Major Build Targets

There are five main targets you will need to know about

 * `clean`    Removes all generated artefacts
 * `compile`  Compiles all Java and C++ source (including tests)
 * `sandbox`  Generates a "Sandbox" install
 * `test`     Runs the Unit Tests
 * `release`  Call the clean, compile and test targets, and then generates installers

### Compiling Portico

The compilation step in Portico will compile the relevant source and put it somewhere in the
`codebase/build` directory, depending on its language and type (main source, tests, ...).

You typically won't just compile Portico, but generate a sandbox or an installer instead. However,
if you do want to just run the compilation step, your major targets are:

 * `compile`               Compile ALL portico and source tests (java and c++)
 * `java.compile`          Compile ALL java code (portico and tests)
   ** `java.compile.portico`  Compile just the main portico code for Java
   ** `java.compile.tests`    Compile just the portico Java tests
 * `cpp.compile`           
   ** `java.compile.portico`  Compile just the main portico code for Java
   ** `java.compile.tests`    Compile just the portico Java tests

### Building a Sandbox

In our build system, a sandbox is a directory that contains the equivalent of what would be a
complete installation. Rather than having to generate an installer and run it, the sandbox gives
you the equivalent of what you would get if you installed the application. In fact, all the installer
does is compress this directory and package it as a single file!

You will often use a sandbox for testing. You might point your `RTI_HOME` environment variable at
your local sandbox so that you can quickly test any build changes.

When you build a sandbox, a directory will be created under `codebase/dist/{version}/` that contains
the contents of the installation.

```
[tim@nibbler:codebase]$ ./ant sandbox
Buildfile: C:\Users\tim\Developer\workspace\opensource\portico\codebase\build.xml
     [echo] Build Version: portico-2.0.4 (build 0)

     ...omitted...

BUILD SUCCESSFUL
Total time: 8 seconds
[tim@nibbler:codebase]$ cd dist/portico-2.0.4/
[tim@nibbler:portico-2.0.4]$ ls
Changelog.md  documentation  etc  examples  lib  LICENSE.portico  plugins  README  README-examples  RTI.rid  SOURCE_CODE

^^^ Contents of an installed version of Portico ^^^
```


### Selectively Building for Languages and Interfaces

Within the build system there is a name-spaced set of targets that will let you perform any of the
major top-level build targets, but only for a subset of the HLA interfaces.

 * `java.sandbox`
 * `cpp.sandbox`


### Questions

**Q: How do I build Portico with just the Java interface?**
**A:** `./ant java.sandbox`


**Q: How do I only compile a specific C++ interface, say VC14.1**
**A:** You must set the `compilers` system property from the Ant command line. This should be a comma-separated string of compilers that you want to support. Any `.` characters should be replaced with `_` (eg `vc14.1` should be `vc14_1`):

```./ant -Dcompilers="vc14_1" <task>```

You can also pass `debug` and `release` if you want to restrict which versions are built. Just add them to the list:

```./ant -Dcompilers="vc14_1,debug" cpp.sandbox`

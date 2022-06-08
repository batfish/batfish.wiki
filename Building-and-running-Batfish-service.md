## :warning: This is a guide for Batfish developers to install, build, and run the Batfish service. :warning:

**If you are interested in trying out Batfish on your network, check out our [instructions for getting started](https://pybatfish.readthedocs.io/en/latest/getting_started.html) instead.**

Batfish runs as a service that can be accessed via RESTful APIs. A [Python client](https://github.com/batfish/batfish/wiki/Batfish-clients#pybatfish) comes bundled with the [suggested allinone Docker container](https://github.com/batfish/batfish#how-do-i-get-started) or can be [set up separately](https://github.com/batfish/pybatfish#how-do-i-get-started).

**Cygwin:** Read [Cygwin notes](#cygwin-notes) first

**macOS:** Read [macOS notes](#macos-notes) first

### Prerequisites
  - Java 11 JDK
  - git
  - [bazelisk](https://github.com/bazelbuild/bazelisk#installation)

### Installation steps

1. Clone batfish
    - `git clone https://github.com/batfish/batfish.git`
    - `cd batfish`

2. Compile batfish
    - `bazel build //projects/allinone:allinone_main`

3. Run the batfish service
    - `./bazel-bin/projects/allinone/allinone_main -runclient false -coordinatorargs "-templatedirs questions" -runclient false -coordinatorargs "-templatedirs questions"` will start Batfish in service mode using the library of questions within the Batfish repository.

    The service will create a folder called 'containers' where it stores the submitted network data and analysis output.
>Note: The `containers` folder won't be created until you create a snapshot via pybatfish.


    If you wish to provide Java arguments, use the `--jvm_args` option:

    To set the RAM:
    ```
    --jvm_flag=-Xmx2g
    ```

    To turn on assertions and enable a debugger to attach:
    ```
    --jvm_flag=-ea --jvm_flag=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5009
    ```

    For more info, see the Bazel documentation.

4. Explore using Pybatfish

    Once the service is running, you can use [Pybatfish](https://github.com/batfish/batfish/wiki/Batfish-clients#pybatfish) to analyze your network.

***

### macOS notes

Do the following before doing anything

1. Install [XCode from Apple Store](https://itunes.apple.com/us/app/xcode/id497799835)

2. Install Homebrew. Follow [these steps](https://brew.sh/).

3. Open a fresh terminal to ensure the utilities are correctly picked up.

4. If you don't already have the Java 11 JDK installed, first install homebrew cask and then Java 11 using the following commands.
    - `brew tap AdoptOpenJDK/openjdk `
    - `brew install adoptopenjdk11`

5. If you don't already have it, install Bazelisk.
    - `brew install bazelisk`

***

### Cygwin notes

Do the following before building Batfish

1. Handling line-endings

    Windows uses different line endings. To handle these differences gracefully, add the following lines to the [core] section of ~/.gitconfig (global settings) or .git/config (repository settings):

        autocrlf = false

![Analytics](https://ga-beacon.appspot.com/UA-100596389-3/open-source/batfish/wiki/build?pixel&useReferer)

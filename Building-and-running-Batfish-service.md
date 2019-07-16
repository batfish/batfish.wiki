**This is a guide for Batfish developers to install, build, and run the Batfish service.** If you are interested in trying out Batfish on your network, check out our [instructions for getting started](https://github.com/batfish/batfish/#how-do-i-get-started) instead.

Batfish runs as a service that can be accessed via RESTful APIs. A [Python client](https://github.com/batfish/batfish/wiki/Batfish-clients#pybatfish) comes bundled with the [suggested allinone Docker container](https://github.com/batfish/batfish#how-do-i-get-started) or can be [set up separately](https://github.com/batfish/pybatfish#how-do-i-get-started).

**Cygwin:** Read [Cygwin notes](#cygwin-notes) first

**macOS:** Read [macOS notes](#macos-notes) first

### Prerequisites
  - Java 8 JDK (untested with Java 9, and known incompatibilities with Java 10)
  - maven (3.3.9+)
  - wget (Linux only)
  - unzip (Linux only)
  - git
  - binutils (strip for install_z3.sh)

### Installation steps

1. Clone batfish
    - `git clone https://github.com/batfish/batfish.git`
    - `cd batfish`

2. Installing z3

    ##### macOS, ubuntu (16.04, 14.04)
    - `sudo tools/install_z3.sh`

    ##### Windows (64-bit only)
    - download https://github.com/batfish/z3/releases/download/z3-2018-01-31-ad9d6482e3a4fc78165db3cc77ffa16aed2691d4/z3-2018-01-31-ad9d6482e3a4fc78165db3cc77ffa16aed2691d4-windows-x64.zip
    - unpack
    - put extracted `.dll` files into some directory in your `%PATH%`, e.g. `C:\Windows\System32`

3. Give your shell access to batfish functions
    - `source tools/batfish_functions.sh`

    Include this command in your .bashrc or equivalent or run it manually each time.

4. Compile batfish
    - `batfish_build_all`

    If you need to delete all generated output and rebuild, use `batfish_rebuild_all`.

5. Run the batfish service
    - `allinone -runclient false`

    The service can be directed to provide a library of questions to the clients by passing in the argument `-coordinatorargs "-templatedirs <questions_dir>"`, `questions_dir` can be set to the `questions` directory within the batfish repository.

    The service will create a folder called 'containers' where it stores the submitted network data and analysis output.

6. Explore using Pybatfish

    Once the service is running, you can use [Pybatfish](https://github.com/batfish/batfish/wiki/Batfish-clients#pybatfish) to analyze your network.

***

### macOS notes

Do the following before doing anything

1. Install [XCode from Apple Store](https://itunes.apple.com/us/app/xcode/id497799835)

2. Install Homebrew and GNU utilities. Follow [these steps](https://www.topbug.net/blog/2013/04/14/install-and-use-gnu-command-line-tools-in-mac-os-x/). After all the commands that don't begin with 'brew install', you can run the script provided at the bottom of the linked page under 'Update 2'.

3. If you don't already have the Java 8 JDK installed, first install homebrew cask and then Java 8.
    - brew tap caskroom/cask
    - brew cask install caskroom/versions/java8

java8 is no longer on brew. I used `brew cask install adoptopenjdk8` instead and it seems to work.

4. If you don't already have it, install Maven.
    - brew install maven

KNOWN ISSUE: Open a fresh terminal after step 2, or the utilities you installed will not be on the path

***

### Cygwin notes

Do the following before building Batfish

1. Handling line-endings

    Windows uses different line endings. To handle these differences gracefully, add the following lines to the [core] section of ~/.gitconfig (global settings) or .git/config (repository settings):

        autocrlf = false

![Analytics](https://ga-beacon.appspot.com/UA-100596389-3/open-source/batfish/wiki/build?pixel&useReferer)
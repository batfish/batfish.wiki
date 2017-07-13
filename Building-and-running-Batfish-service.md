
Batfish runs as a service that can be accessed via RESTful APIs. A [Java client](https://github.com/batfish/batfish/wiki/Built-in-Java-client) is bundled in the repository, and [other clients](https://github.com/batfish/batfish/wiki/Other-clients) are also available. 

This page contains instructions on building and running the service.

**Cygwin:** Read [Cygwin notes](#cygwin-notes) first

**OSX:** Read [OSX notes](#osx-notes) first

### Prerequisites
  - maven (3.3.9+)
  - Java 8 JDK
  - z3 (instructions below)
  - python 2.7
  - wget
  - git

### Installation steps

1. Clone batfish
    - git clone https://github.com/intentionet/batfish.git
    - cd batfish

2. Installing z3

    Doing this correctly can be tricky. We provide some recommended platform-specific instructions and scripts. If you know what you are doing or your platform is not included below, use the manual method below. 
       
    ##### ubuntu 14.04
    - sudo tools/install_z3_ubuntu_14.04.sh /usr

    ##### ubuntu 16.04
    - sudo apt-get install gcc g++ make automake autoconf libtool 
    - sudo tools/install_z3_ubuntu_16.04.sh /usr

    ##### 64-bit centos/RHEL 6.7 (and up): 
    - sudo yum install gcc g++ make automake autoconf libtool
    - install python 2.7 if it is not already there
    - sudo tools/install_z3_rhel_x86_64.sh /usr

    ##### OSX
    - sudo tools/install_z3_osx.sh
 
    ##### Cygwin
    - install _both_ 32- and 64-bit "Visual C++ Redistributable for Visual Studio 2012 Update 4" from [here](https://www.microsoft.com/en-us/download/details.aspx?id=30679)
    - under a Cygwin shell _as administrator_: tools/install_z3_cygwin.sh

    ##### Manual instructions (run in a different directory)
    - git clone https://github.com/Z3Prover/z3
    - git checkout z3-4.5.0
    - cd z3
    - python scripts/mk_make.py --java
    - cd build
    - make -j<number-of-jobs>
    - make install # as administrator (sudo or whatever)

3. Give your shell access to batfish functions
    - source tools/batfish_functions.sh

    Include this command in your .bashrc or equivalent or run it manually each time.

4. Compile batfish
    - batfish_build_all

    To clean all generated output, run 'batfish_clean'.

5. Run tests from the root of the batfish repository
    - allinone -cmdfile tests/basic/commands

6. Run the batfish service
    - allinone -runclient false

    Running with '-runmode interactive' will run the service and bring up the Java client. Running with '-help' will display other options.
  
    The service will create a folder called 'containers' where it stored the submitted configurations as well as analysis output.

7. Explore using a client

    Once the service is running, you can use either the Java client or Python scripts to analyze your configurations. 

***

### OSX notes

Do the following before doing anything

1. Install [XCode from Apple Store](https://itunes.apple.com/us/app/xcode/id497799835)

2. Install Homebrew and GNU utilities. Follow [these steps](https://www.topbug.net/blog/2013/04/14/install-and-use-gnu-command-line-tools-in-mac-os-x/). After all the commands that don't begin with 'brew install', you can run the script provided at the bottom of the linked page under 'Update 2'. If you don't already have it, Maven is available via `brew install maven` as well.

KNOWN ISSUE: Open a fresh terminal after step 2, or the utilities you installed will not be on the path

***

### Cygwin notes

Do the following before building Batfish

1. Install [GNU parallel](https://www.gnu.org/software/parallel/)
    - Extract
    - ./configure
    - make
    - make install


2. Handling symlinks and line-endings

    Java (and therefore ant) under Cygwin does not understand symlinks, and Windows uses different line endings. To handle these differences gracefully, add the following lines to the [core] section of ~/.gitconfig (global settings) or .git/config (repository settings):

        symlinks = true
        autocrlf = false

# Coding Batfish in an IDE

We have provided default projects for both Eclipse and IntelliJ IDEs.

## Eclipse:

Note: You must have the m2eclipse plugins installed (often installed by default, but not always)

1. Ensure that `batfish_build_all` has run successfully on the command line before opening Eclipse.
1. Open Eclipse
1. Open the project (`File` > `Open Projects from Filesystem`) dialog.
1. In that dialog, choose the `projects` folder in cloned git repository as the source `Directory`. Eclipse should autodetect several nested projects, including `projects/allinone`, `projects/batfish`, ...
1. Click `Finish`. Now wait as Eclipse rebuilds the project in several rounds, with the number of build errors varying wildly. Eventually, it should finish compiling with zero or few warnings, and no errors.

When running `org.batfish.allinone.Main` via Eclipse, you will need to add some settings to set up the environment correctly:

* VM Arguments: `-DbatfishQuestionPluginDir=${workspace_loc:/question}/target`

## IntelliJ:

1. Ensure that `batfish_build_all` has run successfully on the command line before opening IntelliJ.
1. Open IntellJ and choose `Open` (from the main splash screen) or `File` > `Open` (from the IDE).
1. In the file dialog that results, choose the `batfish` directory that is the root of the cloned git repository. This should open an IntelliJ IDE window, but you will see no code modules.
1. Add code modules.

    1. Open `File` > `Project Structure`.
        ![](screenshots/project_structure_1.png)
    1. Under `Modules` hit `+` and choose `Import Module`.
        ![](screenshots/project_structure_2.png)
    1. Choose the `projects` folder inside of `batfish`, choose `Import module from external model` > `Maven`; hit `Next`.
        ![](screenshots/project_structure_3.png)
    1. Turn off recursive search and enable automatic updating. Hit `Next`.
        ![](screenshots/project_structure_4.png)
    1. Finally, IntelliJ should only want to import `org.batfish:batfish-parent:0.28.1` (or whatever version your project uses). Hit `Finish` to complete importing the modules, and `OK` to close the project structure view.
        ![](screenshots/project_structure_5.png)

1. When complete, back in the IDE under the `Project` view (top left by default) you should see `projects [batfish-parent]` and several bold modules (`allinone`, `batfish`, ...) underneath it.
1. Right-click on `projects [batfish-parent]` and choose `Maven` > `Reimport`. Then choose `Build` > `Build Project` from the menu bar. Hopefully, this should compile without errors.

Please send bug reports for these instructions to dan@intentionet.com.


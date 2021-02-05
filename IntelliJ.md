# Setup the IntelliJ IDE

There are a few steps to make sure that IntelliJ can build Batfish correctly.

## Pre-requisites

* Cloned and compiled Batfish per [these instructions](Building-and-running-Batfish-service)

## 1. Install IntelliJ plugins

Install the following plugins by opening `Preferences` > `Plugins` > `Browse Repositories` and then searching for the relevant plugin:

![](screenshots/intellij_install_plugins.png)

### google-java-format
Batfish uses the `google-java-format` plugin to format the code, so that all users end up with code the same style (in IntelliJ as well as other editors such as Eclipse).

### Checkstyle-IDEA
Batfish uses `checkstyle` to validate that code is formatted correctly and that variable names, method names, etc. match the expected schemas.

## 2. Raise the default IDE file size limits

The ANTLR4-generated Java files that contain configuration parsers are very large. To enable IntelliJ to compile and index them, we need to raise IntelliJ's default file size limits.

From the menu bar, choose `Help` > `Edit Custom Properties` and then enter the following in the `idea.properties` file that is opened.

```
# custom IntelliJ IDEA properties

idea.max.intellisense.file.length=500000

#---------------------------------------------------------------------
# Maximum file size (kilobytes) IDE should provide code assistance for.
# The larger file is the slower its editor works and higher overall system memory requirements are
# if code assistance is enabled. Remove this property or set to very large number if you need
# code assistance for any files available regardless their size.
#---------------------------------------------------------------------
idea.max.intellisense.filesize=50000
```

## 3. Import the Batfish Maven project

### Compile first
Ensure that you have compiled batfish before opening IntelliJ. This step is important to ensure that your system is properly configured and the project properly built, to prevent IntelliJ corrupting the project settings open import.

### Open the project in IntelliJ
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

If you see an outofmemory error during compilation, increase the heap size `Preferences` > `Build, ..` > `Compiler` and edit `Build process heap size`, increase to 1024 MB or more

## 4. Running Batfish from inside IntelliJ

Often, users want to run the command-line utilities (such as `allinone`) from within the IDE. We ship a default `Allinone` configuration that runs the coordinator and worker in client mode.

The configuration is shown in the following screenshot.

![](screenshots/intellij_allinone_configuration.png)

Key points to note about this configuration:

* The `Single instance only` box at the top right is checked. This means that IntelliJ will only run a single copy of this application at once, and will kill a running process if a new one is started. We chose this because multiple copies of Batfish will typically conflict on reserved ports.

* We added a `Before launch` step to `package` the `question` project. This is because Batfish currently can only load questions from the jar file, and we need Maven to compile the questions. By running `mvn package` on the Question project (`-pl question`) we ensure that the question jar is up to date (and so is everything it depends on `-am`) before running Batfish.

![Analytics](https://ga-beacon.appspot.com/UA-100596389-3/open-source/batfish/wiki/intellij?pixel&useReferer)
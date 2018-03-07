We have provided default projects for both Eclipse and IntelliJ IDEs.

# Eclipse:

Note: You must have the `m2eclipse` and `m2e-apt` plugins installed.

1. Ensure that `batfish_build_all` has run successfully on the command line before opening Eclipse.
1. Open Eclipse
1. Open the project (`File` > `Open Projects from Filesystem`) dialog.
1. In that dialog, choose the `projects` folder in cloned git repository as the source `Directory`. Eclipse should autodetect several nested projects, including `projects/allinone`, `projects/batfish`, ...
1. Click `Finish`. Now wait as Eclipse rebuilds the project in several rounds, with the number of build errors varying wildly. Eventually, it should finish compiling with zero or few warnings, and no errors.

When running `org.batfish.allinone.Main` via Eclipse, you will need to add some settings to set up the environment correctly:

* WINDOWS ONLY: Also add '-Djline.terminal=none' (without quotes) to default VM arguments.

# IntelliJ:

See the dedicated page for [IntelliJ](IntelliJ).

Please send bug reports for these instructions to dan@intentionet.com.


Batfish is structured as a service that may be hosted locally or on a remote machine. The service can be accessed via RESTful APIs using any client language. Java and Python clients are included in the repository.

This page provides instructions on installing and running the service. Go [here] (https://github.com/arifogel/batfish/wiki/Java-client) for instructions on the Java client, and [here] (https://github.com/arifogel/batfish/wiki/Python-client) for the Python client. 

Except where otherwise noted, everything in this repository is provided under the terms of the Apache 2.0 License.

######Cygwin: Read README.CYGWIN before continuing
######OSX: Read README.OSX before continuing

###Prerequisites
  - ant
  - Java 8 JDK
  - python
  - z3 (instructions below)

### Installation steps

*After any step involving modifications to .bashrc or equivalent, make sure to reload your shell or take other action to load the changes.*

1. Install z3 - use master branch
  - git clone https://github.com/Z3Prover/z3
  - cd z3
  - python scripts/mk_make.py --java
  - cd build
  - make -j<number-of-jobs>
  - make install # as administrator (sudo or whatever)

2. Clone batfish
  - git clone https://github.com/arifogel/batfish.git

3. Prepare your environment by adding the following to your .bashrc or equivalent
  - source <batfish-root>/tools/batfish_functions.sh

    Sourcing batfish_functions.sh will give your shell access to batfish functions. You may prefer to source it manually if you do not want to clutter up your environment in every interactive bash session.

4. Compile batfish
  - batfish_build_all

    This command runs 'ant' in each batfish project directory with corresponding args. You can clean all generated output with 'batfish_build_all distclean'.

5. Run tests from the root of the batfish repository
  - allinone -cmdfile tests/java/commands

6. Run the batfish service
  - allinone -runclient false

  Running with '-runmode interactive' will run the service and bring up the Java client. Running with '-help' will display other options.
  
  The service will create a folder called 'containers' where it stored the submitted configurations as well as analysis output.

7. Explore using a client

   Once the service is running, you can use either the Java client or Python scripts to analyze your configurations. 

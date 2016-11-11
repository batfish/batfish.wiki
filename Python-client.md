Using Python to analyze configurations requires access to a running Batfish service (which could be localhost). See [here] (https://github.com/arifogel/batfish/wiki/Building-and-running-Batfish-service) for building and running Batfish service.

Python-based analysis can be done either interactively or non-interactively. A sequence of commands that you might use for interactive analysis are below. For non-interactive analysis, the same commands can be embedded in any Python script. See the [Python demo] (https://github.com/arifogel/batfish/blob/master/demos/python/commands.py) for an example script.

### Prerequisites

1. Install the dependencies (e.g., using pip):
   - requests
   - requests_toolbelt

2. Ensure that your PYTHONPATH variable includes the root folder for Batfish's python module (or put Batfish's module in your default PYTHONPATH). If you used git clone to get the module, this folder will be \<repository_root>/projects/pybatfish. 

   To start the Python interpreter with this folder included in the path, you can run the command pybatfish, after sourcing  \<repository_root>/tools/batfish_functions.sh.

### Commands

You may use the following sequence to analyze your configurations.

1. Import Batfish's python module
   - from org.batfish.client.commands import *

2. Point the client to where the Batfish service is running
   - bf_session.coordinatorHost = \<service host>

   The default is localhost. 

3. See the list of all available commands and get help on using them
   - bf_help()

4. Upload the testrig
   - bf_init_testrig(\<location of testrig>)

   The location can be a folder or a zip of that folder. See [here] (https://github.com/arifogel/batfish/wiki/Packaging-testrigs-for-analysis) for how to package a testrig. 
   
   Use \<repository_root>/test_rigs/example if you need an example to play with.

5. Ask a question
  - bf_answer(\<question type>, [param1, [param2] ...])

  See [here] (https://github.com/arifogel/batfish/wiki/Questions) for the list of questions you can ask and their parameters. 

  See the [Python demo] (https://github.com/arifogel/batfish/blob/master/demos/python/commands.py) for example uses of this command. 

6. Delta testrigs and failure analysis ... coming soon.
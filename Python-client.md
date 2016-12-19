Using Python to analyze configurations requires access to a running Batfish service (which could be localhost). See [here] (https://github.com/arifogel/batfish/wiki/Building-and-running-Batfish-service) for building and running Batfish service.

Python-based analysis can be done either interactively or non-interactively. A sequence of commands that you might use for interactive analysis are below. For non-interactive analysis, the same commands can be embedded in any Python script. See the [Python demo] (https://github.com/arifogel/batfish/blob/master/demos/python/commands.py) for an example script.

### Installation

The simplest way is to run the following from the top-level directory of the repository:
   - pip install projects/pybatfish

This will install the python module as a site package. If you do not want that, manually install the dependencies using pip (requests and requests_toolbelt) and ensure that projects/pybatfish is in your PYTHONPATH.

### Common commands

You may use the following sequence to analyze your configurations.

1. Import Batfish's python module
   - from pybatfish.client.commands import *

2. Point the client to where the Batfish service is running
   - bf_session.coordinatorHost = \<service host>

   The default is localhost. 

3. Upload a "base" testrig
   - bf_init_testrig(\<location of testrig>)

   The location can be a folder or a zip of that folder. See [here] (https://github.com/arifogel/batfish/wiki/Packaging-testrigs-for-analysis) for how to package a testrig. 
   
   Use \<repository_root>/test_rigs/example if you need an example testrig to play with.

4. Ask a question
  - bf_answer(\<question type>, [param1, [param2] ...])

  See [here] (https://github.com/arifogel/batfish/wiki/Questions) for the list of questions you can ask and their parameters. 

  See the [Python demo] (https://github.com/arifogel/batfish/blob/master/demos/python/commands.py) for example uses of this command. 

5. Upload a "delta" testrig to enable comparison of two testrigs (e.g., before and after configuration changes)
   - bf_init_testrig(\<location of delta testrig>, doDelta=True)

   Delta testrigs are packaged in the same way as base testrigs (see above). You may include all the files or only those that have changed. 

6. Any question that you can ask about the base testrig can be asked about the delta testrig
  - bf_answer(\<question type>, doDelta=True, [param1, [param2] ...])

7. Ask a question about the delta testrig
  - bf_answer(\<question type>, doDelta=True, [param1, [param2] ...])

   Any question that you can ask about the base testrig can be asked about the delta testrig in this manner.

8. Ask a question about the difference between the base and delta testrigs
  - bf_answer(\<question type>, differential=True, [param1, [param2] ...])

   Any question that you can ask about the base testrig can be asked in this manner, to find how the answer differs for the two testrigs.

   A particularly useful question is "reachability," to see which packets, successfully carried by the base testrig are dropped by the delta testrig. To find that out, use
  - bf_answer("reachability", differential=True, type=reduced)

   (Strictly speaking, an explicit "differential=True" is not needed here; reachability with type=reduced is an inherently differential question.)

9. Analyze the impact of a failure
   - bf_init_environment(interfaceBlacklist=[{"hostname" : "\<name>", "interface" : "\<interface>"}])

  This create an implicit delta testrig in which the specified interface is assumed dead. As with explicitly specified delta testrigs, you can ask questions about this testrig using "doDelta=True" parameter and ask for difference from base using "differential=True" parameter.

   You can specify multiple interfaces in interfaceBlacklist, and you can also specify failed nodes, using nodeBlacklist
   - bf_init_environment(nodeBlacklist=[{"hostname" : "\<name>"}])

   The paramters interfaceBlacklist and nodeBlacklist can be used together as well.

### Other tips 

- To list all available commands and get help on usage
   - bf_help()
   - bf_help_advanced()
   - help(func_name)

- To pretty print answers
  - bf_set_pretty_print_answers(True)




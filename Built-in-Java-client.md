This page provides instructions on using the Java client that is bundled in the repository to consume Batfish analysis. 

Instructions for building the client are the same as [instructions for the service](https://github.com/arifogel/batfish/wiki/Building-and-running-Batfish-service), except that you do not need z3 if the local PC is used only as a client.  

_Make sure that tools/batfish_functions.sh has been sourced in shell session before you try things below._

## Interactive usage 

There are two modes for using Batfish interactively.

* Running the client and service together (same PC)
  - allinone -runmode interactive

* Running the client independently
  - batfish_client -coordinatorhost \<service host> -runmode interactive
  
    Replace \<service host> with the hostname of the machine that runs the service.
     
Each will bring up an interactive console using which you can analyze configurations. Type 'help' to see the list of available commands. 

The [Java demo] (https://github.com/batfish/batfish/blob/master/demos/example/commands) contains an example analysis workflow over the configuration test rig included in the repository. 

## Non-interactive (batch) usage

For non-interactive analysis, all commands that the client accepts on the console can be put in a file and provided to the client as input.
* Running the client and service together
   - allinone -cmdfile \<command file>  

* Running the client independently 
   - batfish_client -coordinatorhost \<service host> -cmdfile \<command file>

The [Java demo] (https://github.com/batfish/batfish/blob/master/demos/example/commands) is a valid command file that you can use as an example input.
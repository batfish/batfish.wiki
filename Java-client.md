This page provides instructions on using the Java client in the repository to consume Batfish analysis. 

Instructions for building the client are the same as [instructions for the service](https://github.com/arifogel/batfish/wiki/Building-and-running-Batfish-service), except that you do not need z3 if the local PC is used only as a client.  

Make sure that tools/batfish_functions.sh has been sourced in shell session before you try things below.

There are two common modes for using Batfish.

* Running the client and service together (same PC)
  - allinone -runmode interactive

* Running the client independently
  - batfish_client -coordinatorhost \<service host> -runmode interactive

Each will bring up an interactive console using which you can analyze configurations. Type 'help' to see the list of available commands. 

The [Java demo] (https://github.com/arifogel/batfish/blob/master/demos/java/commands) contains an example analysis workflow over the configuration test rig included in the repository. 

For non-interactive analysis, all commands that the client accepts on the console can be put in a file and provided to the client as input
   - allinone -cmdfile \<command file> //when running client/service together 
   - batfish_client -coordinatorhost \<service host> -cmdfile \<command file> //when running client independently

The Java demo file is a valid command file that you can use as an example input.
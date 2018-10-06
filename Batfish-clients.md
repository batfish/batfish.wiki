To analyze your network using a running Batfish service, you can use [Pybatfish]((https://github.com/batfish/pybatfish), a Python-based client, or the builtin Java client.

![Analytics](https://ga-beacon.appspot.com/UA-100596389-3/open-source/batfish/wiki/java_client?pixel&useReferer)

## Pybatfish 

We recommend using Pybatfish, a powerful and flexible Batfish client with better [documentation](https://pybatfish.readthedocs.io/en/latest), [examples](https://github.com/batfish/pybatfish/tree/master/jupyter_notebooks), and [demos](https://www.youtube.com/channel/UCA-OUW_3IOt9U_s60KvmJYA). 

To get started with Pybatfish, go [here](https://github.com/batfish/pybatfish).

## Builtin Java client

Instructions for the Java client are below. This client will be deprecated in the future.

_Make sure that tools/batfish_functions.sh has been sourced in shell session before you try things below._

### Interactive usage 

There are two modes for using Batfish interactively.

* Running the client and service together (same machine)
  - allinone -runmode interactive

* Running the client independently
  - batfish_client -coordinatorhost \<service host> -runmode interactive
  
    Replace \<service host> with the hostname of the machine that runs the service.
     
Each will bring up an interactive console using which you can analyze configurations. Type 'help' to see the list of available commands. 

We recommend you start with the [example network](https://github.com/batfish/batfish/tree/master/networks/example) included in the Batfish repository.

### Non-interactive (batch) usage

For non-interactive analysis, all commands that the client accepts on the console can be put in a file and provided to the client as input.
* Running the client and service together
   - allinone -cmdfile \<command file>  

* Running the client independently 
   - batfish_client -coordinatorhost \<service host> -cmdfile \<command file>

Some example command files (all named `commands`) can be found in the `tests` directory in Batfish.
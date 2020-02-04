## :warning: This page is outdated. See [new version here](https://pybatfish.readthedocs.io/en/latest/formats.html#f5-big-ip) :warning: 
Batfish service expects all of the configuration for a device to be in a single file. 

F5 Big-Ip systems typically have 3 configuration files:
* Base
* LTM
* Routing [There are 2 formats for this routing configuration. Legacy `imish` and the newer structured format]

These files are typically in a folder named "config" as:
* Base: `bigip_base.conf`
* LTM: `bigip.conf`
* Routing: `bigip_routing.conf`

For Batfish to correctly process the F5 configuration, the 3 files need to be combined into a single file in a specific order.

As an example, let's say you have these 3 files:
* `site1-f5-a-base.conf`
* `site1-f5-a.conf`
* `site1-f5-a-routing.conf`

On any unix machine, simply do this:

`cat site1-f5-a-base.conf >> site1-f5-a-concat.cfg`

`cat site1-f5-a.conf >> site1-f5-a-concat.cfg`

`cat site1-f5-a-routing.conf >> site1-f5-a-concat.cfg`

NOTE: The routing configuration MUST be the last thing copied into the file, otherwise Batfish will not be able to correctly parse the file.

Add `site1-f5-a-concat.cfg` to the configs folder with the rest of the devices.

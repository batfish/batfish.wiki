![Analytics](https://ga-beacon.appspot.com/UA-100596389-3/open-source/batfish/wiki/questions?pixel&useReferer)
## Question categories

  - [Questions about configuration of individual nodes](#questions-about-configuration-of-individual-nodes)
  - [Questions about consistency of configuration across nodes](#questions-about-consistency-of-configuration-across-nodes)
  - [Questions about RIBs and FIBs](#questions-about-ribs-and-fibs)
  - [Miscellaneous](#miscellaneous)


## Questions about configuration of individual nodes
[AclReachability(aclNameRegex, nodeRegex)](#aclreachability)
 * Identifies unreachable lines in ACLs.

[IsisLoopbacks(nodeRegex)](#isisloopbacks)
 * Lists which loopbacks interfaces are being announced into ISIS.

[Nodes(nodeRegex, nodeType, summary)](#nodes)
 * Outputs the configuration of nodes in the network.

[NodesPath(paths)](#nodespath)
 * Runs JsonPath <https://github.com/jayway/JsonPath> queries on the JSON
data model that is the output of the 'Nodes' question.

[OspfLoopbacks(nodeRegex)](#ospfloopbacks)
 * Lists which loopbacks interfaces are being announced into OSPF.

[SelfAdjacencies(nodeRegex)](#selfadjacencies)
 * Outputs cases where two interfaces on the same node are in the same
subnet.

[UndefinedReferences(nodeRegex)](#undefinedreferences)
 * Outputs cases where undefined structures (e.g., ACL, routemaps) are
referenced.

[UnusedStructures(nodeRegex)](#unusedstructures)
 * Outputs cases where structures (e.g., ACL, routemaps) are defined but not
used.

## Questions about consistency of configuration across nodes
[BgpSessionCheck(foreignBgpGroups, node1Regex, node2Regex)](#bgpsessioncheck)
 * Checks if BGP sessions are correctly configured.

[CompareSameName(namedStructType, nodeRegex, singletons)](#comparesamename)
 * Compares named structures with identical names across multiple nodes.

[IpsecVpnCheck(node1Regex, node2Regex)](#ipsecvpncheck)
 * Checks if IPSec VPNs are correctly configured.

[Neighbors(neighborType, node1Regex, node2Regex)](#neighbors)
 * Lists neighbor relationships in the testrig.

[PairwiseVpnConnectivity(node1Regex, node2Regex)](#pairwisevpnconnectivity)
 * Checks if VPN connectivity between pairs of nodes is correctly configured.

[UniqueBgpPrefixOrigination(nodeRegex)](#uniquebgpprefixorigination)
 * Lists cases where the same prefix is originated by multiple BGP speakers.

[UniqueIpAssignments(nodeRegex, verbose)](#uniqueipassignments)
 * Lists IP addresses that are assigned to multiple interfaces.

## Questions about RIBs and FIBs
[BgpAdvertisements(ebgp, ibgp, nodeRegex, prefixRange, received, sent)](#bgpadvertisements)
 * Lists BGP adverstisements in the network.

[Reachability(DetailsComing)](#reachability)
 * Details coming.

[Routes(nodeRegex)](#routes)
 * Outputs all routes (RIB) at nodes in the network.

[Traceroute(ingressNode, dscp, dstIp, dstPort, ecn, icmpCode, icmpType, ipProtocol, srcIp, srcPort, stateVar, tcpAck, tcpAck, tcpAck, tcpCwr, tcpEce, tcpFin, tcpPsh, tcpRst, tcpSyn, tcpUrg)](#traceroute)
 * Perform a traceroute.

## Miscellaneous
[Assert(assertions)](#assert)
 * Checks assertions.



***



### Detailed Descriptions
#### AclReachability


Identifies unreachable lines in ACLs.
<p>
Report ACLs with unreachable lines, as well as reachability of each line
within the ACL. Unreachable lines can indicate erroneous configuration.


*Parameter(s):*
* *aclNameRegex*: 
Regular expression for names of the ACLs to analyze. Default
value is '.*' (i.e., all ACLs).
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("AclReachability", aclNameRegex='OUTSIDE_TO_INSIDE.*')

  Analyzes only ACLs whose names start with 'OUTSIDE_TO_INSIDE'.


***

#### Assert


Checks assertions.


*Parameter(s):*
* *assertions*: 
List of assertions


***

#### BgpAdvertisements


Lists BGP adverstisements in the network.
<p>
It can output all eBGP/iBGP advertisements that are exchanged in the
network.


*Parameter(s):*
* *ebgp*: 
(True|False) which indicates if eBGP advertisements should be
included. Default is True.
* *ibgp*: 
(True|False) which indicates if iBGP advertisements should be
included. Default is True.
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).
* *prefixRange*: 
Details coming. Default is entire range.
* *received*: 
(True|False) which indicates if received advertisements should
be included. Default is True.
* *sent*: 
(True|False) which indicates if sent advertisements should be
included. Default is True.

*Example(s):*
* bf_answer("BgpAdvertisements", sent='False', nodeRegex='as1.*')

  Lists all BGP advertisements received (not sent) by nodes whose
names start with 'as1'.


***

#### BgpSessionCheck


Checks if BGP sessions are correctly configured.
<p>
Details coming


*Parameter(s):*
* *foreignBgpGroups*: 
Details coming.
* *node1Regex*: 
Regular expression to match the nodes names for one end of the
sessions. Default is '.*' (all nodes).
* *node2Regex*: 
Regular expression to match the nodes names for the other end of
the sessions. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("BgpSessionCheck", node1Regex="as1.*",

  node2Regex="as2.*") Checks all BGP sessions between nodes that
start with as1 and those that start with as2.


***

#### CompareSameName


Compares named structures with identical names across multiple nodes.
<p>
Named structures refer to constructs like route-maps and access-control
lists. Often, identical functionality is needed on multiple routers and it
is common to have the same name for those structures across routers. We
compare the contents of structures with the same name across different
routers. When the contents of a same-named structure differ across
routers, it usually indicates a configuration error. For instance, if the
ACL named ``\verb|block_non_http_ssh|'' has identical content on nine out
of ten routers, but is different in the tenth router, the ACL is likely
misconfigured on the tenth router.


*Parameter(s):*
* *namedStructType*: 
Set of structure types to analyze drawn from ( AsPathAccessList,
CommunityList, IkeGateway, IkePolicies, IkeProposal,
IpAccessList, IpsecPolicy, IpsecProposal, IpsecVpn,
RouteFilterList, RoutingPolicy) Default value is '[]' (which
denotes all structure types).
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).
* *singletons*: 
Defaults to false. Specifies whether or not to include named
structures for which there is only one equivalence class.


***

#### IpsecVpnCheck


Checks if IPSec VPNs are correctly configured.
<p>
Details coming on what it means to be correctly configured.


*Parameter(s):*
* *node1Regex*: 
Regular expression to match the nodes names for one end of the
sessions. Default is '.*' (all nodes).
* *node2Regex*: 
Regular expression to match the nodes names for the other end of
the sessions. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("IpsecVpnCheck", node1Regex="as1.*",

  node2Regex="as2.*") Checks all IPSec VPN sessions between nodes
that start with as1 and those that start with as2.


***

#### IsisLoopbacks


Lists which loopbacks interfaces are being announced into ISIS.
<p>
When running ISIS, it is a good practice to announce loopbacks interface
IPs into ISIS. This question produces the list of nodes for which such
announcements are happening.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("IsisLoopbacks", nodeRegex='as2.*') Answers the

  question only for nodes whose names start with 'as2'.


***

#### Neighbors


Lists neighbor relationships in the testrig.
<p>
Details coming


*Parameter(s):*
* *neighborType*: 
The type(s) of neighbor relationships to focus on among (eBGP,
iBGP, IP). Default is IP.
* *node1Regex*: 
Regular expression to match the nodes names for one end of pair.
Default is '.*' (all nodes).
* *node2Regex*: 
Regular expression to match the nodes names for the other end of
the pair. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("Neighbors", neighborType=["ebgp", "ibgp"]

  node1Regex="as1.*", node2Regex="as2.*") Shows all eBGP and iBGP
neighbor relationships between nodes that start with as1 and
those that start with as2.


***

#### Nodes


Outputs the configuration of nodes in the network.
<p>
This question may be used to extract the configuration of the node in the
Batfish datamodel or a summary of it.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).
* *nodeType*: 
Set of nodes to focus on among (BGP, ISIS, OSPF). Default is
empty set ('[]') which indicates all types.
* *summary*: 
(True|False) which indicates if the full configuration or a
summarized view should be output. Default is True.

*Example(s):*
* bf_answer("Nodes", nodeType=["bgp"], nodeRegex="as1.*",

  summary=False) Outputs the full configuration of all nodes whose
names begin with "as1" and run BGP.


***

#### NodesPath


Runs JsonPath <https://github.com/jayway/JsonPath> queries on the JSON
data model that is the output of the 'Nodes' question.
<p>
This query can be used to perform server-side queries for the presence or
absence of specified patterns in the data model induced by the
configurations supplied in the test-rig.


*Parameter(s):*
* *paths*: 
A JSON list of path queries, each of which is a JSON object
containing the remaining documented fields (path, suffix,
summary). For each specified path query, the question returns a
list of paths in the data model matching the criteria of the
query.
* *path*:  (Property of each element of 'paths') The JsonPath query to
execute.
* *suffix*:  (Property of each element of 'paths') Defaults to false. If
true, then each path in the returned list will map to the
remaining content of the datamodel at the end of that path. This
can be useful for debugging, but can also be very verbose. If
false, then each path will map to a null value.
* *summary*:  (Property of each element of 'paths') Defaults to false.
If true, then instead of outputting each matching path, only the
count of matching paths will be output.

*Example(s):*
* bf_answer("NodesPath",paths=[{"path":"$.nodes[*].interfaces[*][?(@.mtu!=1500)].mtu"}])

  Return all interfaces with MTUs not equal to 1500


***

#### OspfLoopbacks


Lists which loopbacks interfaces are being announced into OSPF.
<p>
When running OSPF, it is a good practice to announce loopbacks interface
IPs into OSPF. This question produces the list of nodes for which such
announcements are happening.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("OspfLoopbacks", nodeRegex='as2.*') Answers the

  question only for nodes whose names start with 'as2'.


***

#### PairwiseVpnConnectivity


Checks if VPN connectivity between pairs of nodes is correctly configured.
<p>
Details coming on what it means to be correctly configured.


*Parameter(s):*
* *node1Regex*: 
Regular expression to match the nodes names for one end of the
sessions. Default is '.*' (all nodes).
* *node2Regex*: 
Regular expression to match the nodes names for the other end of
the sessions. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("PairwiseVpnConnectivity", node1Regex="as1.*",

  node2Regex="as2.*") Checks pairwise VPN connectivity between
nodes that start with as1 and those that start with as2.


***

#### Reachability


Details coming.
<p>
More details coming.


*Parameter(s):*
* *DetailsComing*: 
Details coming.

*Example(s):*
* bf_answer("Reachability", dstIps=["2.128.0.101"], dstPorts=[53],

  ipProtocols=["UDP"], actions=["drop"]) Finds all (starting node,
packet header) combinations that cannot reach (action=drop) the
2.128.0.101 using a DNS (UDP on port 53) packet.
* bf_answer_type("Reachability", actions=["ACCEPT"],

  dstIps=["2.128.1.101"], notDstPorts=[22], notIpProtocols=["TCP"])
Finds all (starting node, packet header) combinations that can
reach (action=drop) 2.128.1.101 using non-SSH packets.


***

#### Routes


Outputs all routes (RIB) at nodes in the network.
<p>
It produces routes from all protocols (e.g., BGP, OSPF, static, and
connected).


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("Nodes", nodeRegex="as1.*") Outputs the routes for all

  nodes whose names begin with "as1".


***

#### SelfAdjacencies


Outputs cases where two interfaces on the same node are in the same
subnet.
<p>
This occurrence likely indicates an error in IP address announcement.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("SelfAdjacencies", nodeRegex="as1.*") Analyze nodes

  whose names begin with "as1".


***

#### Traceroute


Perform a traceroute.
<p>
This question performs a virtual traceroute in the network from a starting
node. The destination IP is randomly picked if not explicitly specified.
Other IP headers are also randomly picked if unspecified, with a bias
toward generating packets similar to a real traceroute (see below).
<p>
Unlike a real traceroute, this traceroute is directional. That is, for it
to succeed, the reverse connectivity is not needed. This feature can help
debug connectivity issues by decoupling the two directions.


*Parameter(s):*
* *ingressNode*: 
Name of the node where the traceroute should be done from. This
parameter is mandatory and has no default value.
* *dscp*: 
Details coming
* *dstIp*: 
Destination IP for the traceroute. The default is to pick one
randomly.
* *dstPort*: 
Destination port for the traceroute. The default is Details
coming.
* *ecn*: 
Details coming
* *icmpCode*: 
Details coming
* *icmpType*: 
Details coming
* *ipProtocol*: 
Details coming
* *srcIp*: 
Details coming
* *srcPort*: 
Details coming
* *stateVar*: 
Details coming
* *tcpAck*: 
Details coming
* *tcpAck*: 
Details coming
* *tcpAck*: 
Details coming
* *tcpCwr*: 
Details coming
* *tcpEce*: 
Details coming
* *tcpFin*: 
Details coming
* *tcpPsh*: 
Details coming
* *tcpRst*: 
Details coming
* *tcpSyn*: 
Details coming
* *tcpUrg*: 
Details coming

*Example(s):*
* bf_answer("Traceroute", ingressNode="as2border1",

  dstIp="2.128.0.101", dstPort=53, ipProtocol="UDP") Show the path
of a DNS packet (UDP to port 53) from as2border1


***

#### UndefinedReferences


Outputs cases where undefined structures (e.g., ACL, routemaps) are
referenced.
<p>
Such occurrences indicate configuration errors and can have serious
consequences with some vendors.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("Nodes", nodeRegex="as1.*") Analyze all nodes whose

  names begin with "as1".


***

#### UniqueBgpPrefixOrigination


Lists cases where the same prefix is originated by multiple BGP speakers.
<p>
Except in cases of anycast or a multihoming arrangement, a prefix be
originated by only one BGP speakers. This question produces the list of
prefixes for which this condition does not hold.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("UniqueBgpPrefixOrigination", nodeRegex='as2.*')

  Answers the question only for nodes whose names start with 'as2'.


***

#### UniqueIpAssignments


Lists IP addresses that are assigned to multiple interfaces.
<p>
Except in cases of anycast, an IP address should be assigned to only one
interface. This question produces the list of IP addresses for which this
condition does not hold.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).
* *verbose*: 
Details coming

*Example(s):*
* bf_answer("UniqueIpAssignments", nodeRegex='as2.*') Answers the

  question only for nodes whose names start with 'as2'.


***

#### UnusedStructures


Outputs cases where structures (e.g., ACL, routemaps) are defined but not
used.
<p>
Such occurrences could be configuration errors or leftover cruft.


*Parameter(s):*
* *nodeRegex*: 
Regular expression for names of nodes to include. Default value
is '.*' (all nodes).

*Example(s):*
* bf_answer("Nodes", nodeRegex="as1.*") Analyze all nodes whose

  names begin with "as1".


***



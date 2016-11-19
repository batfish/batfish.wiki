## Batfish Questions

### Summary
[AclReachability(aclNameRegex, nodeRegex)] (#aclreachability)
 * Identifies unreachable lines in ACLs.

[AssertQuestionPlugin.java(assertions)] (#assertquestionplugin.java)
 * Checks assertions.

[BgpAdvertisements(ebgp, ibgp, nodeRegex, prefixRange, received, sent)] (#bgpadvertisements)
 * Lists BGP adverstisements in the network.

[BgpSessionCheck(foreignBgpGroups, node1Regex, node2Regex)] (#bgpsessioncheck)
 * Checks if BGP sessions are correctly configured.

[CompareSameName(namedStructType, nodeRegex)] (#comparesamename)
 * Compares named structures with identical names across multiple nodes.

[EnvironmentCreation()] (#environmentcreation)
 * Details coming


[IpsecVpnCheck(node1Regex, node2Regex)] (#ipsecvpncheck)
 * Checks if IPSec VPNs are correctly configured
<p>
Details coming


[IsisLoopbacks(nodeRegex)] (#isisloopbacks)
 * Lists which loopbacks interfaces are being announced into ISIS
<p>
Details coming


[Neighbors(neighborType, node1Regex, node2Regex)] (#neighbors)
 * Lists neighbor relationships in the testrig
<p>
Details coming


[NodesPathQuestionPlugin.java()] (#nodespathquestionplugin.java)
 * Details coming


[NodesQuestionPlugin.java()] (#nodesquestionplugin.java)
 * Details coming


[OspfLoopbacksQuestionPlugin.java()] (#ospfloopbacksquestionplugin.java)
 * Details coming


[PairwiseVpnConnectivityQuestionPlugin.java()] (#pairwisevpnconnectivityquestionplugin.java)
 * Details coming


[ReachabilityQuestionPlugin.java()] (#reachabilityquestionplugin.java)
 * Details coming


[RoutesQuestionPlugin.java()] (#routesquestionplugin.java)
 * Details coming


[SelfAdjacenciesQuestionPlugin.java()] (#selfadjacenciesquestionplugin.java)
 * Details coming


[TracerouteQuestionPlugin.java()] (#traceroutequestionplugin.java)
 * Details coming


[UndefinedReferencesQuestionPlugin.java()] (#undefinedreferencesquestionplugin.java)
 * Details coming


[UniqueBgpPrefixOriginationQuestionPlugin.java()] (#uniquebgpprefixoriginationquestionplugin.java)
 * Details coming


[UniqueIpAssignmentsQuestionPlugin.java()] (#uniqueipassignmentsquestionplugin.java)
 * Details coming


[UnusedStructuresQuestionPlugin.java()] (#unusedstructuresquestionplugin.java)
 * Details coming




### Detailed Descriptions
#### AclReachability


Identifies unreachable lines in ACLs.
<p>
Report ACLs with unreachable lines, as well as reachability of each line within the ACL. 
Unreachable lines can indicate erroneous configuration.


*Parameter(s):*
* *aclNameRegex*:  Regular expression for names of the ACLs to analyze. 
Default value is '.*' (i.e., all ACLs).
* *nodeRegex*:  Regular expression for names of nodes to include. 
Default value is '.*' (all nodes).

*Example(s):*
* bf_answer("AclReachability", aclNameRegex='OUTSIDE_TO_INSIDE.*')

  Analyzes only ACLs whose names start with 'OUTSIDE_TO_INSIDE'.


***

#### AssertQuestionPlugin.java


Checks assertions.


*Parameter(s):*
* *assertions*:  List of assertions


***

#### BgpAdvertisements


Lists BGP adverstisements in the network. 
<p>
It can output all eBGP/iBGP advertisements that are exchanged in the network.


*Parameter(s):*
* *ebgp*:  (True|False) which indicates if eBGP advertisements should be included. Default is True.
* *ibgp*:  (True|False) which indicates if iBGP advertisements should be included. Default is True.
* *nodeRegex*:  Regular expression for names of nodes to include. Default value is '.*' (all nodes).
* *prefixRange*:  Details coming. Default is entire range.
* *received*:  (True|False) which indicates if received advertisements should be included. Default is True.
* *sent*:  (True|False) which indicates if sent advertisements should be included. Default is True.

*Example(s):*
* bf_answer("BgpAdvertisements", sent='False', nodeRegex='as1.*')

  Lists all BGP advertisements received (not sent) by nodes whose names start with 'as1'.


***

#### BgpSessionCheck


Checks if BGP sessions are correctly configured.
<p>
Details coming


*Parameter(s):*
* *foreignBgpGroups*:  Details coming.
* *node1Regex*:  Regular expression to match the nodes names for one end of the sessions. Default is '.*' (all nodes).
* *node2Regex*:  Regular expression to match the nodes names for the other end of the sessions. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("BgpSessionCheck", node1Regex="as1.*", node2Regex="as2.*")

  Checks all BGP sessions between nodes that start with as1 and those that start with as2.


***

#### CompareSameName


Compares named structures with identical names across multiple nodes.
<p>
Named structures refer to constructs like route-maps and access-control lists. 
Often, identical functionality is needed on multiple routers and it is common to have the same name for those structures across routers. 
We compare the contents of structures with the same name across different routers. When the contents of a same-named structure differ across routers, it usually indicates a configuration error. For instance, if the ACL named ``\verb|block_non_http_ssh|'' has identical content on nine out of ten routers, but is different in the tenth router, the ACL is likely misconfigured on the tenth router.


*Parameter(s):*
* *namedStructType*:  Set of structure types to analyze drawn from (
AsPathAccessList, 
CommunityList, 
IkeGateway, 
IkePolicies,
IkeProposal,
IpAccessList,
IpsecPolicy,
IpsecProposal,
IpsecVpn,
RouteFilterList,
RoutingPolicy) 
Default value is '[]' (which denotes all structure types).
* *nodeRegex*:  Regular expression for names of nodes to include. Default value is '.*' (all nodes).


***

#### EnvironmentCreation


Details coming



***

#### IpsecVpnCheck


Checks if IPSec VPNs are correctly configured
<p>
Details coming


*Parameter(s):*
* *node1Regex*:  Regular expression to match the nodes names for one end of the sessions. Default is '.*' (all nodes).
* *node2Regex*:  Regular expression to match the nodes names for the other end of the sessions. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("IpsecVpnCheck", node1Regex="as1.*", node2Regex="as2.*")

  Checks all IPSec VPN sessions between nodes that start with as1 and those that start with as2.


***

#### IsisLoopbacks


Lists which loopbacks interfaces are being announced into ISIS
<p>
Details coming


*Parameter(s):*
* *nodeRegex*:  Regular expression for names of nodes to include. 
Default value is '.*' (all nodes).

*Example(s):*
* bf_answer("IsisLoopbacks", nodeRegex='as2.*')

  Answers the question only for nodes whose names start with 'as2'.


***

#### Neighbors


Lists neighbor relationships in the testrig
<p>
Details coming


*Parameter(s):*
* *neighborType*:  The type(s) of neighbor relationships to focus on among (eBGP, iBGP, IP). Default is IP.
* *node1Regex*:  Regular expression to match the nodes names for one end of pair. Default is '.*' (all nodes).
* *node2Regex*:  Regular expression to match the nodes names for the other end of the pair. Default is '.*' (all nodes).

*Example(s):*
* bf_answer("Neighbors", neighborType=["ebgp", "ibgp"] node1Regex="as1.*", node2Regex="as2.*")

  Shows all eBGP and iBGP neighbor relationships between nodes that start with as1 and those that start with as2.


***

#### NodesPathQuestionPlugin.java


Details coming



***

#### NodesQuestionPlugin.java


Details coming



***

#### OspfLoopbacksQuestionPlugin.java


Details coming



***

#### PairwiseVpnConnectivityQuestionPlugin.java


Details coming



***

#### ReachabilityQuestionPlugin.java


Details coming



***

#### RoutesQuestionPlugin.java


Details coming



***

#### SelfAdjacenciesQuestionPlugin.java


Details coming



***

#### TracerouteQuestionPlugin.java


Details coming



***

#### UndefinedReferencesQuestionPlugin.java


Details coming



***

#### UniqueBgpPrefixOriginationQuestionPlugin.java


Details coming



***

#### UniqueIpAssignmentsQuestionPlugin.java


Details coming



***

#### UnusedStructuresQuestionPlugin.java


Details coming



***



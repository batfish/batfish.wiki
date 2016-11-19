## Batfish Questions

### Summary
[AclReachability(aclNameRegex, nodeRegex)] (#aclreachability)
 * Identifies unreachable lines in ACLs.

[CompareSameName(namedStructType, nodeRegex)] (#comparesamename)
 * Compares named structures with identical names across multiple nodes.



### Detailed Descriptions
#### AclReachability


Identifies unreachable lines in ACLs.
<p>
Report ACLs with unreachable lines, as well as reachability of each line within the ACL. 
Unreachable lines can indicate erroneous configuration.

*Parameters:*
* aclNameRegex:  Regular expression for names of the ACLs to analyze. Default value is '.*' (i.e., all ACLs).
* nodeRegex:  Regular expression for names of nodes to analyze. Default value is '.*' (i.e., all nodes).


***

#### CompareSameName


Compares named structures with identical names across multiple nodes.
<p>
Named structures refer to constructs like route-maps and access-control lists. 
Often, identical functionality is needed on multiple routers and it is common to have the same name for those structures across routers. 
We compare the contents of structures with the same name across different routers. When the contents of a same-named structure differ across routers, it usually indicates a configuration error. For instance, if the ACL named ``\verb|block_non_http_ssh|'' has identical content on nine out of ten routers, but is different in the tenth router, the ACL is likely misconfigured on the tenth router.

*Parameters:*
* namedStructType:  Set of structure types to analyze drawn from (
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
* nodeRegex:  Regular expression for the set of nodes to analyze. Default value is '.*' (i.e., all nodes).


***



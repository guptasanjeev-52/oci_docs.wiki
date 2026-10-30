# Hub-Spoke & Mesh Topology (Assymetric Routing)...

1.) **Hub-Spoke Topology** ::-
Hub-Spoke is a network design in which multiple networks (Spokes) connect to one central network (Hub). The Hub helps manage communication between the Spokes and shared network resources.

**Example**: If three Spoke VCNs need to communicate with each other, their traffic can pass through a central Hub VCN using a DRG and proper routing configuration.
Key Point: Centralized network management and better control.

2.) **Mesh Topology** ::-
Mesh Topology is a network design in which networks connect directly to each other instead of depending on one central Hub.

**Example**: If three VCNs are connected in a full mesh, each VCN has a direct connection to the other two VCNs.
Key Point: Direct communication, but managing many connections becomes more complex as the network grows.

## Asymmetric Routing in OCI ::-
 Asymmetric Routing occurs when network traffic goes from Source to Destination through one path but returns through a different path.

**Example:** A request from a Spoke VCN reaches a server through a firewall, but the response returns through another route that bypasses the firewall. This can cause the connection to fail because the firewall may not see both sides of the communication.

**Common Causes**::-
Incorrect route table configuration.
Different forward and return paths.
Improper firewall or DRG routing configuration.

**How to Avoid It**::-
Configure route tables correctly.
Ensure forward and return traffic follow compatible paths.
Check DRG route tables, VCN route tables, and firewall rules.

**Conclusion **::-
Hub-Spoke uses a central Hub to manage network connectivity, while Mesh allows direct connections between networks. Asymmetric Routing happens when outgoing and return traffic follow different paths. Proper routing configuration helps maintain reliable communication in OCI.

# THANKYOU!

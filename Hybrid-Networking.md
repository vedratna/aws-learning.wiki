* Link Aggregation Group (LAG): hard limit 4. has to be of same bandwidth
* You can use multiple connections for redundancy. A link aggregation group (LAG) is a logical interface that uses the Link Aggregation Control Protocol (LACP) to aggregate multiple dedicated connections at a single AWS Direct Connect endpoint, allowing you to treat them as a single, managed connection. LAGs streamline configuration because the LAG configuration applies to all connections in the group.
* You can create a LAG from existing dedicated connections, or you can provision new dedicated connections. After you create the LAG, you can associate existing dedicated connections (whether standalone or part of another LAG) with the LAG.
The following rules apply:
> * All connections must be dedicated connections and have a port speed of 1 Gbps, 10 Gbps, or 100 Gbps.
> * All connections in the LAG must use the same bandwidth.
> * You can have a maximum of two 100G connections, or four connections with a port speed less than 100G in a LAG. Each connection in the LAG counts towards your overall connection limit for the Region.
> * All connections in the LAG must terminate at the same AWS Direct Connect endpoint.
* Direct Connect Gateway: It's global, used to connect customer location to many vpcs spread acrosss regions using single Private VIF
* Transit Gateway: It's regional. Used for transitive vpc peering in the same region. all vpcs within same region can connect to transit gateway to talk to each other, they can also connect to customer location if customer vpn link is connected to transit gateway. Vpc, vpn and direct connect gateway can connect to transit gateway. Direct connect can't.
* Direct connect gateway doesn't allow connected vpcs to talk to each other. vpcs from same region can connect to transit gateway and transit gateway can connect to direct connect gateway to enable regional vpcs to direct connect to customer as well as to each other.
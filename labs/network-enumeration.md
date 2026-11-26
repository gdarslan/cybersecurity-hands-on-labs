# Network scanning and enumeration

## Objective
Understand how network discovery reveals reachable hosts, exposed services and the effects of filtering.

## Observations
In the authorized virtual lab, Nmap results showed a mixture of open and filtered TCP ports on a Windows host, including RPC, NetBIOS and SMB services. UDP enumeration also identified a NetBIOS name service response. Connectivity within the test VLAN was confirmed.

## Analysis
Open ports indicate responding services; filtered results indicate that probes did not establish a definite open/closed state. Results depend on scan method, host policy and network path. A port number alone is not evidence of a vulnerability.

## Defensive follow-up
Review whether discovered services are necessary, restrict management and SMB reachability to approved segments, and correlate scan observations with firewall and IDS logs. Exact lab addresses and commands from the source are excluded.

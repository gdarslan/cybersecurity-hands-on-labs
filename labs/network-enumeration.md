# Network scanning and enumeration

## Objective
Understand how network discovery reveals reachable hosts, exposed services and the effects of filtering.

## Observations
In the authorized virtual lab, Nmap results showed a mixture of open and filtered TCP ports on a Windows host, including RPC, NetBIOS and SMB services. UDP enumeration also identified a NetBIOS name service response. Connectivity within the test VLAN was confirmed.

## Analysis
Open ports indicate responding services; filtered results indicate that probes did not establish a definite open/closed state. Results depend on scan method, host policy and network path. A port number alone is not evidence of a vulnerability.

## Defensive follow-up
Review whether discovered services are necessary, restrict management and SMB reachability to approved segments, and correlate scan observations with firewall and IDS logs. Exact lab addresses and commands from the source are excluded.

## Comparison of scan results

| Exercise | Reported observation |
| --- | --- |
| Host discovery | Test machines reachable within the VLAN |
| TCP SYN enumeration | RPC, NetBIOS/SMB and additional Windows services responded |
| TCP connect comparison | NetBIOS/SMB reachable; several other services filtered |
| UDP enumeration | NetBIOS name service response; ambiguous results on other ports |
| Service/OS identification | Explored service-version information and OS fingerprinting |

Different discovery methods may produce different evidence because connection behavior, protocol semantics and firewall rules affect the response. UDP silence should not automatically be interpreted as an open port; it may be ambiguous.

The original exercise included scanning snapshots and service identification. The public version omits exact host addresses and does not attribute uncertain operating-system detections to a confirmed host. In a security review, I would validate service ownership and business purpose with the system administrator before recommending restrictions.

## Enumeration interpretation

```mermaid
flowchart LR
    S["Authorized lab scan"] --> P["Port-state observations"]
    P --> O["Open: service reachable"]
    P --> F["Filtered: response restricted"]
    O --> R["Review service exposure"]
    F --> R
```

*Conceptual diagram of defensive port-state interpretation, not actual scan output.*

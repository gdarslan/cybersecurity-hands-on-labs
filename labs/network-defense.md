# Network segmentation and secure remote access

## Objective
Apply network zoning and least-privilege firewall policy, then validate secure remote access.

## Environment
A pfSense lab with WAN, DMZ and internal LAN zones, workstations and a DMZ web server. Three pfSense routers were described in the source network segmentation exercise.

```mermaid
flowchart LR
    W["WAN"] --> F["pfSense filtering"]
    F --> D["DMZ / web server"]
    F --> L["Internal LAN / workstations"]
    V["Authorized remote client"] -->|OpenVPN| F
```

## Implementation and validation
- Verified internet and DMZ connectivity from the workstation.
- Applied specific filtering rather than unrestricted LAN access; documented default-deny policy for other traffic.
- Configured OpenVPN with local user authentication and routing to internal subnets.
- Verified a remote VPN connection, ICMP reachability, access to the management web interface, Windows file shares and Linux SSH.

## Lessons
Segmentation limits unnecessary network paths. VPN encryption does not replace authorization: management access and shared resources still need least-privilege rules. The lab demonstrated reachability, not a comprehensive negative-access matrix. Future validation should explicitly test blocked inter-zone and unauthorized VPN paths.

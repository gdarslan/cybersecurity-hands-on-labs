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

## Firewall design rationale

The WAN, DMZ and internal segments represent different trust boundaries. Replacing the default permissive LAN rule was part of the exercise: business traffic should be allowed on the basis of need rather than granting every internal host unrestricted connectivity. The report describes allowing public services on the DMZ from the WAN and permitting management of the DMZ from the LAN while preventing direct initiation in the reverse direction.

| Source / destination | Intended policy |
| --- | --- |
| WAN to DMZ | Only intended public services |
| WAN to internal LAN | No direct access |
| LAN to DMZ | Necessary application and management traffic |
| DMZ to LAN | Restrict unsolicited access |
| Remote VPN to internal resources | Authorized routes and services |

The table represents the intended lab policy, not a complete exported firewall rule set.

## Remote-access validation

| Test | Reported result | What it demonstrated |
| --- | --- | --- |
| OpenVPN status | Active connection visible | Remote client established a tunnel |
| Reach internal host | ICMP response received | Routing and permitted traffic worked |
| pfSense administration interface | Web interface reachable | Management access was possible through the tunnel |
| Windows internal shares | Shares visible | Internal file access available to the remote client |
| Linux host | SSH connection successful | Remote administration path functional |

The report's screenshots substantiate these positive-path observations. A production design should additionally restrict management interfaces, specify per-role VPN authorization, use stronger identity controls where applicable, and test unauthorized routes.

## Segmentation verification

```mermaid
flowchart LR
    R["Authorized remote client"] --> V["VPN tunnel"]
    V --> F["Firewall policy"]
    F --> I["Permitted internal resources"]
    F -.-> B["Unauthorized paths restricted"]
```

*Illustrative intended access policy; the source documents positive connectivity checks, not exhaustive testing of blocked paths.*

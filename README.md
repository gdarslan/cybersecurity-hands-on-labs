# Cybersecurity Hands-on Labs

### Network defense, security monitoring, identity management and application security

**Görkem Deniz Arslan** · Fontys University of Applied Sciences · Academic cybersecurity lab portfolio (2025)

`pfSense` · `Suricata` · `FastNetMon` · `OpenVPN` · `Active Directory` · `Nmap` · `Docker` · `ModSecurity`

## Project overview

A portfolio of practical cybersecurity exercises carried out in controlled educational environments. The focus was on understanding how security controls behave in real systems: implementing network infrastructure, checking access and connectivity, observing security events, identifying weaknesses and evaluating defensive measures.

The exercises span network and system administration, detection engineering fundamentals, web application security, identity management and incident-response reasoning. Each lab documents its objective, implementation, observations, lessons and limitations. The FastNetMon monitoring exercise included group work; the portfolio also distinguishes practical testing from research and fictional scenarios.

## Practical highlights

| Competency | What I worked on | Recorded outcome |
| --- | --- | --- |
| Network security | pfSense zoning, firewall rules and OpenVPN | Remote access to internal resources verified |
| Security monitoring | Suricata IDS, rule tuning and EVE JSON; FastNetMon traffic monitoring | Test-traffic alerts and traffic-volume anomalies observed |
| Identity and systems | Windows Server, AD DS and DNS | Domain membership, sign-in and standard shares verified |
| Web security | DVWA, secure input handling and ModSecurity | Compared a blocked request with a remaining application weakness; validated an input-handling fix |
| Network enumeration | Authorized Nmap and protocol observation | Identified reachable services and interpreted filtered ports |
| Availability | Controlled private-network traffic experiment | Increased latency and intermittent loss observed |

## Technical coverage

```mermaid
flowchart TD
    L["Cybersecurity laboratory portfolio"] --> N["Network defense"]
    L --> M["Detection and monitoring"]
    L --> I["Identity and access"]
    L --> A["Application security"]
    L --> H["System hardening"]
    N --> V["pfSense / OpenVPN"]
    M --> S["Suricata / FastNetMon"]
    I --> D["AD DS / DNS"]
    A --> W["DVWA / ModSecurity"]
    H --> F["Windows Update / Firewall"]
```

*Logical overview of the exercises, not a single integrated production environment.*

## Lab documentation

### Network infrastructure and defensive security

| Lab | Technologies | Implementation and evidence |
| --- | --- | --- |
| [Network segmentation and secure remote access](labs/network-defense.md) | pfSense, VLANs, OpenVPN | Segmented LAN, DMZ and WAN zones; configured firewall policy and verified remote connectivity to internal services |
| [Intrusion detection and traffic monitoring](labs/security-monitoring.md) | Suricata, FastNetMon | Configured monitoring interfaces, event logging and ruleset tuning; examined alerts and unusual traffic patterns |
| [Network scanning and enumeration](labs/network-enumeration.md) | Nmap, Wireshark | Investigated service exposure and differences between open and filtered ports in an authorized virtual lab |

### Identity, endpoints and application security

| Lab | Technologies | Implementation and evidence |
| --- | --- | --- |
| [Identity and access management](labs/identity-management.md) | Windows Server, AD DS, DNS | Established a laboratory domain and validated client membership, authentication and access to domain shares |
| [Web application security and WAF evaluation](labs/web-security.md) | DVWA, Docker, PHP, ModSecurity, OWASP CRS | Explored application vulnerabilities, evaluated WAF behavior and tested an input-validation improvement |
| [System hardening and availability](labs/system-hardening.md) | Windows Defender, firewalls, private VLAN | Reviewed endpoint protections and examined the effects of abnormal traffic on network availability |

### Additional research and exercises

| Lab | Focus |
| --- | --- |
| [Risk analysis and incident response](labs/risk-and-response.md) | Vulnerability research, CIA principles, qualitative risk analysis and a fictional ransomware response |
| [Wireless and authentication security](labs/wireless-and-authentication.md) | Controlled WPA2-Personal and application authentication observations |
| [Security workshops and research](labs/security-workshops.md) | Information exposure research, physical security awareness and supervised practical workshops |

## Example: network detection and monitoring

```mermaid
flowchart LR
    T["Laboratory traffic"] --> S["Suricata: signature-based detection"]
    T --> F["FastNetMon: traffic-volume visibility"]
    S --> A["Review alerts and context"]
    F --> A
    A --> R["Investigate, tune and document"]
```

The monitoring labs taught me that an IDS alert is an investigative lead rather than automatic proof of compromise. Comparing signature-based alerts with traffic-volume observations helped me understand why security analysts need context, meaningful rules and an awareness of false positives.

The diagram illustrates the analysis approach; it does not claim a fully integrated SOC or automated response pipeline was deployed. See [the monitoring lab](labs/security-monitoring.md) for configuration decisions and limitations.

## Technical lessons

- **Network defense:** segmentation and explicit authorization matter even when traffic is encrypted by a VPN.
- **Detection:** start with visibility and meaningful alerts before considering inline prevention; review legitimate traffic to understand false positives.
- **Identity:** centralized authentication relies on correctly functioning directory services, DNS and client configuration.
- **Application security:** a WAF adds defense in depth but does not replace secure application code. A blocked request does not establish complete protection.
- **Troubleshooting and availability:** validate actual service behavior, distinguish symptoms from causes and avoid overstating the coverage of a small-scale test.

## Skills demonstrated

| Domain | Practical skills |
| --- | --- |
| Networking | TCP/IP, VLANs, routing concepts, firewall policies, VPN connectivity |
| Security operations | IDS alert interpretation, traffic monitoring, rule tuning, security reasoning |
| Systems | Windows Server administration, AD DS, DNS, endpoint hardening |
| Application security | Vulnerability assessment, defensive input handling, WAF evaluation |
| Professional practice | Documenting implementations, communicating results, identifying limitations and proposing follow-up tests |

## Evidence and responsible use

This collection is adapted from my original academic Body of Knowledge portfolio. Reported results are historical lab observations, not a fresh re-test or proof of production readiness. Research-based exercises and fictional incidents are labelled accordingly. Diagrams illustrate the documented designs and workflows; they are not fabricated screenshots. Raw captures, passwords, internal network identifiers and identifying material are excluded from the public edition.

For deeper individual research on enterprise authentication and wireless security, see my [WPA2-Enterprise Security Research](https://github.com/gdarslan/wpa2-enterprise-security-research).

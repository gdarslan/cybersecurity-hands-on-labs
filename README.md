# Cybersecurity Hands-on Labs

**Görkem Deniz Arslan | Fontys University of Applied Sciences | 2025**

A collection of practical cybersecurity exercises and case studies covering network defense, security monitoring, identity management, web application security and incident response. The material is adapted from an academic Body of Knowledge portfolio, with measured observations kept separate from fictional scenarios and recommendations.

## Lab index

| Area | Technologies | Evidence |
| --- | --- | --- |
| [Network segmentation and secure access](labs/network-defense.md) | pfSense, VLANs, OpenVPN | Firewall zoning and VPN connectivity tests |
| [Detection and traffic monitoring](labs/security-monitoring.md) | Suricata, FastNetMon | IDS alerts, rule tuning, traffic spikes |
| [Network enumeration](labs/network-enumeration.md) | Nmap, Wireshark | Port-state interpretation and lab network discovery |
| [Web application security](labs/web-security.md) | DVWA, ModSecurity, OWASP CRS | Vulnerability observations and WAF comparison |
| [Identity and access management](labs/identity-management.md) | Windows Server, Active Directory, DNS | Domain controller and client domain join |
| [Hardening and availability](labs/system-hardening.md) | Windows Defender, firewalls, private VLAN | Hardening checklist and availability observations |
| [Risk and incident response](labs/risk-and-response.md) | CVE/CVSS, CIA, incident management | Literature analysis and fictional ransomware exercise |
| [Wireless and authentication](labs/wireless-and-authentication.md) | WPA2-Personal, Burp Suite, DVWA | Handshake observation and weak test login |
| [Research and workshops](labs/security-workshops.md) | Public information exposure, physical security | Research and supervised workshop |

## Selected practical outcomes

- Built a multi-zone pfSense lab and verified OpenVPN remote connectivity to Windows shares, Linux SSH and internal management resources.
- Configured network sensors, tuned alert categories and observed test traffic with Suricata and FastNetMon.
- Deployed Active Directory Domain Services and DNS; joined a client workstation and verified domain sign-in.
- Compared an intentionally vulnerable application before and after WAF deployment; observed both a blocked request and a remaining application weakness.
- Modified vulnerable PHP input handling during a Docker-based coding workshop and validated both a legitimate input and a rejected invalid input.
- Documented availability changes during a private-VLAN test, then related the observations to traffic controls and monitoring.

## Lab coverage at a glance

```mermaid
flowchart TD
    L["Cybersecurity laboratory portfolio"] --> N["Network defense"]
    L --> M["Monitoring and detection"]
    L --> I["Identity and access"]
    L --> A["Application security"]
    L --> H["System hardening"]
    N --> V["pfSense / OpenVPN"]
    M --> S["Suricata / FastNetMon"]
    I --> D["AD DS / DNS"]
    A --> W["DVWA / ModSecurity"]
    H --> F["Windows Update / Firewall"]
```

*Illustrative overview of the exercises, not a single deployed network.* Detailed diagrams and results appear in the linked lab notes.

## How to read these labs

Each linked document identifies its objective, environment, implementation, observed results, security reasoning and limitations. Risk analysis and incident-response scenarios are identified as research or fictional exercises, not actual incidents. Historical observations come from the submitted BoK; the public summary is not a fresh re-test.

## Portfolio scope

These labs demonstrate foundational networking, troubleshooting and defensive security skills. Offensive tests were carried out within educational or controlled laboratory environments as documented in the source portfolio. The notes describe outcomes and lessons without publishing attack recipes, raw captures, passwords, institutional network identifiers or screenshots containing network identifiers or private information. They are historical lab summaries rather than production-ready configuration or independently repeated tests.

My related [individual wireless research](https://github.com/gdarslan/wpa2-enterprise-security-research) covers WPA2-Enterprise, 802.1X and Evil Twin resilience.

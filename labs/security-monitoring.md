# Intrusion detection and traffic monitoring

## Suricata on pfSense
Configured Suricata across LAN/DMZ and workstation segments in the educational network. The report records IDS-first configuration, EVE JSON event logging, automatic updates, and selection of relevant Emerging Threats categories (scanning, exploitation, web servers, malware and DNS).

### Tuning and findings
- Observed alerts for simulated scans and suspicious application traffic.
- Reviewed false positives from ordinary Windows-related DNS traffic.
- Experimented with a custom ICMP-volume detection rule.
- Documented IDS versus IPS and network versus host-based monitoring.

A detection alert is an investigative lead, not proof of compromise. Rule changes should be reviewed and tested before enabling inline blocking. IPS mode was discussed/tested in the source, but quantitative prevention coverage was not established.

## FastNetMon
Set up a traffic-monitoring server as part of a group assignment. The source records detections of internal ICMP flooding, scan-related traffic spikes and unusual traffic patterns. This complemented Suricata's packet/signature-based detection with traffic-volume visibility.

## Next steps
Collect sanitized event samples, establish normal traffic baselines and validate alert-to-response workflows using controlled test traffic.

## Detection architecture and configuration decisions

```mermaid
flowchart TD
    A["WAN / DMZ / LAN traffic"] --> P["pfSense interfaces"]
    P --> S["Suricata IDS"]
    S --> E["EVE JSON alerts and events"]
    T["Network traffic measurements"] --> F["FastNetMon"]
    E --> R["Analyst review"]
    F --> R
```

This is a logical overview of the monitoring approaches used across the exercises, not a claim that a unified production SOC pipeline was deployed.

| Area | Recorded configuration / decision |
| --- | --- |
| Sensor placement | LAN, DMZ and workstation VLAN interfaces |
| Engine settings | Promiscuous mode and Hyperscan pattern matcher |
| Logging | EVE JSON: alert, flow, DNS, HTTP and TLS event categories |
| Updates | Automatic ruleset updates enabled |
| Ruleset focus | Scans, exploitation, malware, web servers and suspicious DNS |
| Noise review | Irrelevant application categories disabled; normal Windows DNS traffic reviewed |
| Custom signature | High-rate ICMP pattern used to investigate anomalous activity |

### Detection versus prevention

The exercise started in IDS mode so that a rule match would lead to observation rather than accidental interruption of legitimate services. The report distinguishes passive alerting from inline IPS blocking. My goal was to identify meaningful events first, review expected traffic and then consider moving selected controls into prevention mode.

FastNetMon introduced a different perspective: anomalous traffic rates may be relevant even when no payload signature matches. A traffic-volume alert can indicate legitimate load, misconfiguration or malicious activity; it should be investigated rather than automatically treated as an attack.

## Verification and limitations

The documented results include detections of test network scans, unusual remote-access/application traffic, internal ICMP flooding and traffic spikes. They do not include a measured false-positive rate, complete packet-loss statistics or a validated automatic mitigation pipeline. The next iteration would collect labeled test events, record expected/actual alerts and measure prevention behavior with a safe rollback plan.

## Detection review workflow

```mermaid
flowchart LR
    T["Lab traffic"] --> S["Suricata alerts"]
    T --> F["FastNetMon traffic metrics"]
    S --> A["Review context"]
    F --> A
    A --> C["Investigate and tune"]
```

*Conceptual analyst workflow informed by the monitoring labs; it is not an automated response pipeline.*

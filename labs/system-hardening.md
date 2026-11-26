# System hardening and availability

## Endpoint hardening
The source portfolio documents automated operating system updates, least-privilege account use, disabling unnecessary Remote Desktop access, application/startup minimization, and active Microsoft Defender protection. Dedicated monitoring and stronger backup practices were identified as improvement areas.

## Availability test
A controlled traffic-volume experiment in a private VLAN was used to observe availability effects. Reported ping latency increased from approximately 0.3–1 ms to 30–100 ms, with intermittent timeouts and packet loss. Other network services were also reported to slow down.

These are recorded lab observations, not a benchmark or production capacity result. The source describes firewall filtering and rate limiting as mitigation measures; it does not provide a rigorous before/after statistical evaluation.

## Lessons
Limit unnecessary services, monitor resource and network usage, test restore procedures, and design network-level availability defenses with the expected traffic patterns in mind. No traffic-generation commands are published.

## CIA perspective

| Control / action | Main benefit |
| --- | --- |
| Security updates and supported software | Reduce exposure to known vulnerabilities |
| Least-privilege account use | Limit impact of compromised or misused credentials |
| Disable unused remote services | Reduce exposed service surface |
| Endpoint protection | Detect and respond to suspicious software |
| Backup and restore testing | Recover critical information and service availability |
| Firewall filtering and traffic monitoring | Reduce unnecessary connectivity and identify unusual traffic |

The supporting research covered ransomware, worms and botnet threats, including WannaCry, Emotet and Conficker. Those cases were literature-based examples; they were not malware samples executed in the lab.

## Availability engineering observation

The isolated traffic exercise deliberately stressed a private lab segment. The before/during latency ranges, timeouts and unstable service behavior provide qualitative evidence of the impact of network congestion. It is important to distinguish this demonstration from an actual distributed botnet attack or an enterprise-scale performance benchmark.

The report proposes filtering and limiting suspicious UDP traffic to protect availability. A stronger validation would compare representative legitimate workloads with and without protective controls and record latency, loss, throughput and alert behavior.

## Endpoint hardening checks

```mermaid
flowchart TD
    E["Windows lab endpoint"] --> U["Update status"]
    E --> F["Firewall status"]
    E --> R["Review enabled services and exposure"]
    U --> V["Baseline security review"]
    F --> V
    R --> V
```

*Illustrative checklist based on the original endpoint hardening exercise.*

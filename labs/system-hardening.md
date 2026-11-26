# System hardening and availability

## Endpoint hardening
The source portfolio documents automated operating system updates, least-privilege account use, disabling unnecessary Remote Desktop access, application/startup minimization, and active Microsoft Defender protection. Dedicated monitoring and stronger backup practices were identified as improvement areas.

## Availability test
A controlled traffic-volume experiment in a private VLAN was used to observe availability effects. Reported ping latency increased from approximately 0.3–1 ms to 30–100 ms, with intermittent timeouts and packet loss. Other network services were also reported to slow down.

These are recorded lab observations, not a benchmark or production capacity result. The source describes firewall filtering and rate limiting as mitigation measures; it does not provide a rigorous before/after statistical evaluation.

## Lessons
Limit unnecessary services, monitor resource and network usage, test restore procedures, and design network-level availability defenses with the expected traffic patterns in mind. No traffic-generation commands are published.

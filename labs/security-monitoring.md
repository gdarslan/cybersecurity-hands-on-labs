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

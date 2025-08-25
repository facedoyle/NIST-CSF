# Incident Report Analysis

| Summary | A Distributed Denial of Service (DDoS) attack using ICMP flood traffic disrupted network operations for two hours. The attack exploited an unconfigured firewall, overwhelming resources. The incident was contained by blocking ICMP packets, stopping non-critical services, and restoring critical services. Permanent fixes included firewall rules, source IP verification, IDS/IPS, and network monitoring to prevent recurrence. |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identify** | Unconfigured firewall allowed ICMP flood traffic. No rate-limiting or filtering on ICMP. Lack of monitoring for abnormal traffic patterns. |
| **Protect** | Implemented firewall rules to limit ICMP packets and verify source IP addresses. Policies for firewall configuration reviews. Staff training on availability incidents and escalation procedures. |
| **Detect** | Deployed network monitoring tools for abnormal ICMP traffic. Installed IDS/IPS to filter suspicious ICMP packets. Configured alerts for traffic spikes. |
| **Respond** | Blocked incoming ICMP packets during the attack. Shut down non-critical services to preserve resources. Performed post-incident analysis and improved playbooks. |
| **Recover** | Restored critical services first, followed by non-critical services. Verified network stability. Documented lessons learned and updated procedures. |

**Reflections/Notes:**  
This incident highlights the need for proactive firewall configurations, continuous monitoring, and layered defenses. Following the NIST CSF provided a structured approach that improved protection, sped up detection, and streamlined recovery from the attack.

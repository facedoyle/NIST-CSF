# Incident Report Analysis – DDoS Case Study- Google Course

## Overview
This repository contains an analysis of a Distributed Denial of Service (DDoS) attack scenario using the NIST Cybersecurity Framework (CSF).  
The case study demonstrates how to identify, protect, detect, respond, and recover from a network security incident, and serves as a reference for applying structured hardening practices.

## Scenario
- A DDoS attack using ICMP flood traffic disrupted the company’s network for two hours.  
- The attack exploited an unconfigured firewall, overwhelming resources and preventing normal internal traffic.  
- The security team responded by blocking ICMP packets, shutting down non-critical services, and restoring critical ones.  

### Root Cause
An unconfigured firewall allowed unlimited ICMP packets with no filtering, no rate limits, and no monitoring.

---



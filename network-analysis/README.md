# Network Analysis — NIST CSF Incident Report

Incident report analysis for a multimedia company's denial-of-service (DoS) attack (ICMP ping flood, 2-hour internal network impact), structured around the five core functions of the NIST Cybersecurity Framework (CSF).

- **Artifact:** [NIST-CSF-Incident-Report-Analysis.docx](./NIST-CSF-Incident-Report-Analysis.docx)
- **Root Cause:** Unconfigured firewall allowing an incoming ICMP ping flood
- **Key Controls:** ICMP rate limiting, source IP verification, network monitoring, IDS/IPS filtering, and prioritizing critical vs. non-critical services during containment and recovery

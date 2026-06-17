# Day 37 : Cyber Threat Intelligence Investigation & Attribution Project

## Overview

This project simulates a real-world Cyber Threat Intelligence (CTI) investigation where a sophisticated cyber attack is analyzed using available evidence to identify the most likely threat actor responsible for the intrusion.

The investigation includes attack timeline reconstruction, IOC analysis, MITRE ATT&CK mapping, malware behavior profiling, threat actor attribution, business impact assessment, and security recommendations.

---

## Project Objectives

- Reconstruct the complete attack timeline
- Identify Indicators of Compromise (IOCs)
- Map attacker activities to MITRE ATT&CK
- Analyze malware behavior
- Determine attacker objectives
- Compare threat actor profiles
- Perform threat attribution
- Assess business impact
- Provide security recommendations

---

## Scenario

A sophisticated cyber attack targeted an organization through a phishing campaign, resulting in:

- PowerShell abuse
- Credential theft
- Unauthorized VPN access
- Privilege escalation
- Persistence establishment
- Data collection
- Data exfiltration

---

## Attack Timeline

| Time | Activity |
|--------|----------|
| 08:15 | Employee receives phishing email |
| 08:17 | Malicious attachment opened |
| 08:18 | PowerShell execution observed |
| 08:21 | Encoded PowerShell command detected |
| 08:25 | LSASS process accessed |
| 08:40 | Successful VPN login from external IP |
| 09:05 | New administrator account created |
| 09:15 | Scheduled task created |
| 09:30 | Data archive generated |
| 09:45 | Outbound data transfer detected |

---

## Attack Flow

```text
Phishing Email
      ↓
Malicious Attachment
      ↓
PowerShell Execution
      ↓
Credential Dumping
      ↓
VPN Access
      ↓
Privilege Escalation
      ↓
Persistence
      ↓
Data Collection
      ↓
Data Exfiltration
```

---

## MITRE ATT&CK Mapping

| Activity | Technique ID | Technique |
|-----------|-------------|------------|
| Phishing Email | T1566.001 | Spearphishing Attachment |
| User Execution | T1204.002 | Malicious File |
| PowerShell Execution | T1059.001 | PowerShell |
| Obfuscated Commands | T1027 | Obfuscated Files/Information |
| Credential Dumping | T1003.001 | LSASS Memory |
| VPN Access | T1133 | External Remote Services |
| Admin Account Creation | T1136 | Create Account |
| Scheduled Task | T1053.005 | Scheduled Task |
| Archive Data | T1560 | Archive Collected Data |
| Data Exfiltration | T1041 | Exfiltration Over C2 Channel |

---

## Indicators of Compromise (IOCs)

### Network IOCs

| IOC Type | Value |
|-----------|--------|
| Source IP | 185.44.91.77 |
| Destination IP | 45.77.122.18 |
| Domain | secure-update-check.com |
| Protocol | HTTPS |
| Beacon Frequency | Every 10 Minutes |

### Host IOCs

- powershell.exe
- Encoded PowerShell Commands
- LSASS Access
- New Administrator Account
- Scheduled Task Creation
- Data Archive Generation
- External Data Transfer

---

## Malware Behavior Profile

### Observed Capabilities

- PowerShell Execution
- Command Obfuscation
- Credential Theft
- Privilege Escalation
- Persistence Mechanisms
- VPN Abuse
- Data Collection
- Data Compression
- Data Exfiltration

---

## Threat Actor Attribution

### Most Likely Threat Actor

**Threat Group Charlie**

### Confidence Level

**High**

### Supporting Evidence

- VPN abuse observed
- Persistence mechanisms established
- Credential theft activity detected
- Data archive creation prior to exfiltration
- Strategic intelligence collection behavior
- External data transfer activity

---

## Threat Group Comparison

| Characteristic | Alpha | Bravo | Charlie |
|----------------|--------|--------|----------|
| PowerShell Abuse | ✅ | ✅ |         ✅ |
| Credential Theft | ✅ | ✅ | ✅ |
| VPN Abuse        | ❌ | ❌ | ✅ |
| Persistence      | ❌ | Limited | ✅ |
| Data Exfiltration| Limited | Limited | ✅ |
| Ransomware       | ❌ | ✅ | ❌ |
| Intelligence Collection | ✅ | ❌ | ✅ |

---

## Business Impact Assessment

### Operational Impact

- User productivity disruption
- Security investigation effort
- Potential downtime

### Financial Impact

- Incident response costs
- Recovery expenses
- Forensic investigation costs

### Reputation Impact

- Customer trust concerns
- Potential public disclosure

### Regulatory Impact

- Potential exposure of sensitive data
- Compliance implications

### Overall Risk Rating

**CRITICAL**

---

## Security Recommendations

### Immediate Actions

- Isolate affected systems
- Reset compromised credentials
- Remove malicious scheduled tasks
- Block malicious IP addresses
- Block malicious domains

### Short-Term Improvements

- Enable PowerShell Logging
- Deploy Sysmon
- Implement Multi-Factor Authentication (MFA)
- Monitor VPN activity

### Long-Term Improvements

- Deploy EDR/XDR
- Implement UEBA
- Integrate Threat Intelligence
- Adopt Zero Trust Architecture
- Conduct Continuous Threat Hunting

---

## Executive Summary

The investigation identified a sophisticated cyber intrusion that began with a phishing email and progressed through credential theft, privilege escalation, persistence establishment, and data exfiltration.

Based on MITRE ATT&CK analysis, malware behavior, attack infrastructure, and threat actor profiling, the attack most closely aligns with **Threat Group Charlie**.

The attack demonstrates characteristics of an intelligence-gathering operation focused on long-term access and data theft rather than ransomware deployment.

---

## Conclusion

This Cyber Threat Intelligence Investigation successfully reconstructed the attack lifecycle, identified critical Indicators of Compromise, mapped attacker activities to MITRE ATT&CK techniques, and attributed the intrusion to **Threat Group Charlie** with **High Confidence**.

The findings highlight the importance of proactive monitoring, endpoint visibility, credential protection, threat intelligence integration, and advanced SOC detection capabilities to defend against modern cyber threats.

---
Author: Adithya Raj K R  

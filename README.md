# Wazuh-XDR-SIEM-Deployment
Wazuh as a full XDR/SIEM platform to monitor endpoints, detect threats, and map findings to MITRE ATT&amp;CK.

**Objective:** Deploy Wazuh as a full XDR/SIEM platform to monitor endpoints, detect threats, and map findings to MITRE ATT&CK.

**Environment:**
- Host: Windows 11 (VirtualBox)
- Wazuh Server: Official OVA (v4.13.0)
- Agent: Kali Linux VM (v4.11.2)

**What I built:**
- Deployed Wazuh OVA in VirtualBox and configured agent enrollment on Kali Linux
- Set up File Integrity Monitoring (FIM) on `/etc/` and `/vault/` directories
- Monitored real-time alerts across severity levels (Low → Critical)
- Mapped detected tactics to MITRE ATT&CK (Defense Evasion, Privilege Escalation, Initial Access)
- Ran Security Configuration Assessment (SCA) against CIS Linux Benchmark v2.0.0

**Key findings:**
- 190 security checks run → 87 passed, 96 failed → 47% compliance score
- Detected anomalous event spike at 23:30 (48 events in 30 min window)
- FIM flagged `/etc/ld.so.cache` checksum change — potential library tampering indicator
- `/etc/resolv.conf` modification detected — possible DNS config change or hijacking
- PCI DSS compliance mapped across requirements 2.2, 10.2.5, 10.2.7, 10.6.1, 11.5

**MITRE ATT&CK Mapping:**

| Tactic | Technique ID | Description |
|--------|-------------|-------------|
| Defense Evasion | T1078 | Valid account — PAM login session |
| Privilege Escalation | T1548.003 | Sudo to ROOT executed |
| Impact | T1565.001 | File integrity checksum changed |
| Persistence | T1078 | PAM login session opened |

**Tools:** Wazuh 4.13.0, VirtualBox, Kali Linux, Kibana Dashboard

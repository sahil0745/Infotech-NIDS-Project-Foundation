# Project 1 Report: NIDS Foundation

## 1. Introduction
The objective of this phase was to establish a working NIDS environment using Snort. This serves as the platform for future security monitoring and rule development.

## 2. Environment Setup
- **OS**: Ubuntu 22.04 LTS (running via Windows Subsystem for Linux).
- **NIDS Engine**: Snort 2.9.x.

### Installation Steps
```bash
sudo apt-get update
sudo apt-get install snort
snort --version
```
*Screenshot placeholder: Terminal showing Snort Version text.*

## 3. Configuration
Modified `/etc/snort/snort.conf`:
- Set `HOME_NET` to `192.168.1.0/24`.
- Set `EXTERNAL_NET` to `!$HOME_NET`.
- Validated config using `snort -T -c /etc/snort/snort.conf`.

## 4. Traffic Monitoring & Testing
To verify functionality, we performed a basic **ICMP Ping Test**.
- **Attacker**: Windows Host (Command Prompt)
- **Target**: WSL Ubuntu Instance
- **Action**: `ping 172.x.x.x`

### Results
Snort successfully detected the ICMP packets.
**Log Snippet**:
```
02/01-10:15:32.452012 192.168.1.5 -> 192.168.1.10
ICMP TTL:64 TOS:0x0 ID:32145 ... ECHO
```

## 5. Conclusion
The foundation is complete. Snort is installed, configured, and capable of seeing network traffic.

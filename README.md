# Wazuh SOC Lab

This repository presents a practical Security Operations Center (SOC) lab built to explore the deployment, configuration, and integration of open-source security solutions.

## Overview

The lab demonstrates an end-to-end security monitoring environment using the Wazuh SIEM/XDR platform, Suricata IDS/IPS, and pfSense firewall. These tools work together to collect security events, monitor network activity, and support threat detection and investigation.

## Lab Architecture

The environment is hosted on VMware virtual machines and consists of the following components:

- **Wazuh Server:** Hosts the Wazuh Manager, Indexer, and Dashboard. It collects and correlates events received from endpoint agents, Suricata, and pfSense.
- **Windows Endpoint (Windows 11 Pro):** Runs the Wazuh Agent to monitor system activity and forward endpoint logs.
- **Attacker Machine (Kali Linux):** Used to generate controlled attack traffic and simulate security threats.
- **pfSense Firewall:** Controls network traffic, records firewall activity, and forwards its logs to Wazuh for monitoring.
- **Suricata IDS/IPS:** Inspects network traffic and sends detection alerts to Wazuh.

![Lab Architecture](Lab_architecture.png)

*Figure 1: SOC lab architecture.*

## Wazuh Deployment and Agent Configuration

[Wazuh Server and Agent Setup – PDF Guide](docs/Wazuh_configuration.pdf)

**Key activities:**
- Deploy Wazuh in a virtual machine using its official OVA image.
- Configure the Wazuh services, troubleshoot deployment issues, and access the Dashboard.
- Install and enroll endpoint agents to collect host logs and provide centralized security visibility.

## Security Tool Integration and Configuration

### Suricata Integration

[Suricata Integration – PDF Guide](docs/Suricata_integration.pdf)

**Key activities:**
- Understand the difference between IDS monitoring and IPS-based traffic blocking.
- Install and configure Suricata on Windows, including Npcap and detection rules.
- Forward Suricata event logs to Wazuh for centralized alert monitoring.

### pfSense Integration

[pfSense Integration – PDF Guide](docs/Pfsense_integration.pdf)

**Key activities:**
- Set up pfSense as a virtual firewall in VMware to inspect and manage network traffic.
- Enable remote logging and send firewall events to Wazuh.
- Configure custom Wazuh decoders and rules to identify permitted traffic, blocked connections, and authentication-related events.

### VirusTotal Integration

[VirusTotal Integration – PDF Guide](docs/VirusTotal_integration.pdf)

**Key activities:**
- Generate a VirusTotal API key and configure the integration in the Wazuh Manager.
- Configure Wazuh agents to watch selected directories and initiate lookups when relevant events occur.
- Add VirusTotal reputation information to alerts to support faster triage and threat investigation.

### File Integrity Monitoring

[File Integrity Monitoring – PDF Guide](docs/File_integrity_monitoring.pdf)

**Key activities:**
- Set up Wazuh File Integrity Monitoring (FIM) on Windows by specifying monitored paths in the agent's `ossec.conf` file.
- Enable real-time monitoring, recursive directory checks, and reporting of file changes.
- Test the configuration by creating, editing, and removing files, then verify that Wazuh records the corresponding alerts.

### Windows Logs and Sysmon Ingestion

[Logs and Sysmon Ingestion – PDF Guide](docs/Logs&Sysmon_ingestion.pdf)

**Key activities:**
- Review Windows Event Logs, their main categories, and useful Event IDs for monitoring system and security activity.
- Install Sysmon to collect detailed endpoint telemetry that can help identify suspicious processes and attacker behavior.
- Send Sysmon events to Wazuh for centralized analysis, event correlation, and rule-based detection.

## Brute-Force Attack: Simulation, Detection, and Mitigation

[SSH Brute-Force Simulation and Wazuh Investigation – PDF Guide](docs/SSH_Brute_Force.pdf)

**Key activities:**
- Reproduce an SSH brute-force scenario in an isolated lab using Hydra to generate repeated unsuccessful authentication attempts.
- Examine Wazuh alerts and relevant Windows security events, such as Event ID 4625, to identify failed logins and related activity.
- Review defensive controls including strong passwords, multi-factor authentication, account lockout policies, and Wazuh Active Response.

**Safety notice:** Carry out these exercises only in the isolated lab described above or on systems for which you have explicit authorization. Do not perform brute-force testing against third-party or production systems.

## Conclusion

This SOC lab brings together several open-source security tools to create a practical monitoring and detection environment. Wazuh provides centralized SIEM capabilities, pfSense manages and logs network traffic, Suricata inspects traffic for potential threats, and Sysmon supplies detailed Windows endpoint telemetry. VirusTotal enrichment and File Integrity Monitoring add further context and visibility to security events.

The controlled brute-force exercise demonstrates how collected logs can be analyzed and correlated to generate useful security alerts. It also provides practice with common SOC activities, including event investigation, alert triage, detection-rule configuration, and threat hunting.

The project offers hands-on experience with the workflow of monitoring a network, identifying suspicious activity, investigating alerts, and considering appropriate defensive responses.

**Note:** This project is intended for learning and defensive security practice only. Do not use the techniques described here for unauthorized activities.

## Full Documentation

[Download the Complete SOC Home Lab Guide – PDF](docs/Soc_Home_LAB.pdf)

## Connect

**Kishan**

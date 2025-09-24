# Project: SSH Brute Force Attack Detection and Automated Blocking with Wazuh SIEM

## Table of Contents
- [Overview](#overview)
- [Organizational Application](#organizational-application)
- [Configuration & Screenshots](#configuration--screenshots)
- [Observations and Challenges](#observations-and-challenges)
- [Reflections](#reflections)
- [How to Reproduce](#how-to-reproduce)

---

## Overview
This project implements automated detection and blocking of SSH brute force attacks using Wazuh SIEM's Active Response capabilities. The deployment involved configuring Wazuh to detect multiple failed SSH authentication attempts and automatically block the attacking IP addresses using firewall rules, providing real-time protection against credential stuffing and brute force attacks on the Ubuntu VM endpoint.

---

## Organizational Application

### Importance to Companies
SSH brute force attack detection and automated blocking provide organizations with proactive defense against unauthorized access attempts. When integrated with Wazuh SIEM, it creates an intelligent security system that automatically responds to threats in real-time, reducing the attack surface and preventing potential system compromises.

### Use Case Scenario
A company needs to protect its SSH servers from automated brute force attacks that attempt to gain unauthorized access. The Wazuh Active Response implementation provides:
- Real-time detection of SSH brute force attempts
- Automated blocking of malicious IP addresses
- Reduced manual intervention for security incidents
- Enhanced security posture for remote access services

### Security Benefits
- **Automated Threat Response**: Immediate blocking of attacking IP addresses without manual intervention
- **Reduced Attack Surface**: Prevents repeated authentication attempts from malicious sources
- **Incident Response Acceleration**: Automates containment of brute force attacks
- **Compliance Enhancement**: Demonstrates proactive security measures for access control

---

## Configuration & Screenshots

### 1. Wazuh Docker Container Access
- Accessing Wazuh manager container to modify configuration
- Nano text editor was not installed in the minimal container environment
![Wazuh Docker Container Access](screenshots/wazuh-docker-container-access.png)
*Listing running Docker containers and accessing Wazuh manager container*

### 2. Container OS Identification and Package Manager Configuration
- Identifying the operating system running in Wazuh manager container
- Updating package manager and installing necessary tools (NANO text editor)
![Container OS Identification](screenshots/container-os-identification.png)
*Confirming Amazon Linux 2023 as the container OS and Installing nano text editor*

### 3. Wazuh Configuration File Access
- Accessing and editing the main Wazuh configuration file
![Wazuh Configuration File Access](screenshots/wazuh-configuration-file-access.png)
*Opening ossec.conf file for Active Response configuration*

### 4. Active Response Commands Review
- Reviewing existing Active Response command definitions
![Active Response Commands Review](screenshots/active-response-commands-review.png)
*Viewing predefined Active Response commands in configuration*

### 5. Active Response Configuration
- Configuring Active Response rules for automatic threat blocking
![Active Response Configuration](screenshots/active-response-configuration.png)
*Setting up Active Response rules for firewall-drop command*

### 6. Container Management Challenge
- Attempting to restart container using systemctl (incorrect approach)
![Container Management Challenge](screenshots/container-management-challenge.png)
*Failed attempt to restart container using systemctl*

### 7. Wazuh Service Restart
- Properly restarting Wazuh services within the container
![Wazuh Service Restart](screenshots/wazuh-service-restart.png)
*Using wazuh-control to restart Wazuh services correctly*

### 8. Active Response Scripts Verification
- Verifying Active Response scripts availability on agent
![Active Response Scripts Verification](screenshots/active-response-scripts-verification.png)
*Checking available Active Response scripts in /var/ossec/active-response/bin/*

### 9. SSH Brute Force Attack Simulation
- Simulating SSH brute force attack from Kali Linux machine
![SSH Brute Force Attack Simulation](screenshots/ssh-brute-force-attack-simulation.png)
*Using Hydra to perform SSH brute force attack with password list*

### 10. Active Response Alert Detection
- Wazuh dashboard showing Active Response triggered alerts
![Active Response Alert Detection](screenshots/active-response-alert-detection.png)
*Real-time alerts showing SSH brute force detection and automatic blocking*

### 11. Detailed Attack Analysis
- Detailed view of blocked attack and Active Response actions
![Detailed Attack Analysis](screenshots/detailed-attack-analysis.png)
*Comprehensive analysis showing attack source IP and blocking actions*

---

## Observations and Challenges

### Technical Challenges
- **Container Environment Limitations**: Wazuh manager running in Docker container with limited tools
- **Package Management Differences**: Amazon Linux using dnf instead of apt package manager
- **Service Management**: Proper restart procedures for containerized Wazuh services
- **Script Availability**: Ensuring Active Response scripts are available on both manager and agents

### Implementation Issues
- **Text Editor Absence**: Initial lack of text editors in the minimal container environment
- **Service Restart Methods**: Confusion between systemctl and container-specific service management
- **Configuration Syntax**: Proper formatting of Active Response rules in ossec.conf
- **Network Connectivity**: Ensuring proper communication between manager and agents for Active Response

### Configuration Challenges
- **Rule Triggering**: Correct configuration of rules_id to trigger Active Response
- **Timeout Settings**: Appropriate timeout values for temporary blocking
- **Command Execution**: Ensuring firewall-drop command is properly executable

---

## Reflections

### Security Insights
- **Brute Force Detection**: Improved understanding of SSH attack patterns and detection methods
- **Automated Defense**: Insights into real-time threat mitigation through automated blocking
- **Incident Response**: Experience in configuring automated incident response workflows
- **Threat Intelligence**: Understanding of how to leverage detection rules for proactive defense

### Operational Benefits
- **Reduced Manual Effort**: Automation of routine security responses
- **Faster Threat Mitigation**: Immediate response to detected threats
- **Enhanced Security Posture**: Proactive defense against common attack vectors
- **Operational Efficiency**: Streamlined security operations through automation

---

## How to Reproduce

### Prerequisites
- Wazuh SIEM infrastructure with manager and agent deployed
- Ubuntu VM with Wazuh agent installed and connected
- Kali Linux machine for attack simulation
- Administrative access to Wazuh manager container
- Network connectivity between all systems

### Step-by-Step Implementation

1. **Access Wazuh Manager Container**
```bash
# List running Docker containers
docker ps

# Access Wazuh manager container
docker exec -it <wazuh_manager_container_id> bash
```

2. **Install Necessary Tools in Container**
```bash
# Update package manager (Amazon Linux uses dnf)
dnf update

# Install nano text editor
dnf install nano
```

3. **Configure Active Response in Wazuh Manager**
```bash
# Edit Wazuh configuration file
nano /var/ossec/etc/ossec.conf

# Add or verify Active Response configuration
<active-response>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>5763</rules_id>
    <timeout>1800</timeout>
</active-response>
```

4. **Verify Active Response Scripts on Agent**
```bash
# On Ubuntu agent, check Active Response scripts
ls /var/ossec/active-response/bin/

# Ensure firewall-drop script is present and executable
ls -la /var/ossec/active-response/bin/firewall-drop
```

5. **Restart Wazuh Services**
```bash
# Restart Wazuh services within the container
/var/ossec/bin/wazuh-control restart

# Verify services are running properly
/var/ossec/bin/wazuh-control status
```

6. **Prepare Attack Simulation**
```bash
# On Kali Linux, create password list for brute force attack
echo -e "123456\n12345\n123456789\npassword\nadmin\n1234567\n12345678\nabc123\nqwerty" > passwords.txt
```

7. **Simulate SSH Brute Force Attack**
```bash
# Use Hydra to simulate SSH brute force attack
hydra -t 4 -l root -P passwords.txt ssh://<ubuntu_vm_ip>

# This will trigger Wazuh's brute force detection rules
```

8. **Monitor Wazuh Dashboard for Detection**
```bash
# Access Wazuh dashboard at https://<wazuh_manager_ip>
# Navigate to Security Events or Threat Hunting
# Filter for rule ID 5763 (SSH brute force detection)
# Look for Active Response alerts (rule ID 651)
```

9. **Verify IP Blocking**
```bash
# On Ubuntu VM, check if attacking IP is blocked
sudo iptables -L -n | grep <kali_linux_ip>

# Check Wazuh logs for Active Response actions
sudo tail -f /var/ossec/logs/active-responses.log
```

10. **Test Blocking Effectiveness**
```bash
# From Kali Linux, attempt SSH connection to verify blocking
ssh root@<ubuntu_vm_ip>

# Connection should be refused or timeout due to firewall rule
```

11. **Review and Analyze Results**
```bash
# Check Wazuh dashboard for comprehensive attack analysis
# Review blocked IP addresses and attack patterns
# Verify Active Response effectiveness and timing
# Document findings and adjust configurations as needed
```

### Configuration Notes
```bash
# Ensure rule 5763 (SSH brute force detection) is enabled in Wazuh ruleset
# Adjust timeout value in Active Response configuration based on security requirements
# Verify firewall-drop script has proper execution permissions on agent
# Test Active Response functionality before production deployment
```
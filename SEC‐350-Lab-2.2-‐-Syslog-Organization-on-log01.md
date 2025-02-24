# **SEC-350: Standardizing Time in System Logs**

## Welcome to the GitHub Wiki for SEC-350: Enterprise and Network Security Controls. This guide focuses on configuring time settings in system logs to ensure accurate timestamps, enabling effective security monitoring and forensic analysis.

# Course Overview

This section covers best practices for ensuring system logs include timezone and high-precision timestamps. Many systems do not natively include this information, which can lead to inconsistencies when correlating events across multiple systems and time zones.

**Key Focus Areas:**

Configuring Time Settings in Ubuntu

Configuring Time Settings in Rocky Linux

Ensuring System-Wide Time Synchronization

Verifying Timestamp Accuracy in Logs

# Deliverables

Deliverable 1: RW01 Time Settings

![time 1](https://github.com/user-attachments/assets/d6935f3c-baf2-4b6d-a7e9-77d61161fdbe)


Modify rsyslog.conf to enable timezone and high-precision timestamps.

Restart rsyslog and verify updated log format.

📷 Screenshot: Increased fidelity with timezone/offset information.

Deliverable 2: Web01 Time Settings

![time2](https://github.com/user-attachments/assets/ef787864-d0b1-4a26-8de3-c23d6789da48)

Apply the same rsyslog modifications to web01.

Confirm that timestamps are correctly formatted in system logs.

📷 Screenshot: Log entries reflecting timezone/offset.

Deliverable 3: Log01 Time Settings

![time3](https://github.com/user-attachments/assets/3d7c60f4-f969-4133-a2ed-aa0759ed9f67)

Implement the same configuration changes on log01.

Verify that logs include precise timestamps.

📷 Screenshot: Updated log format with timezone.

# Open rsyslog configuration file
sudo nano /etc/rsyslog.conf

# Locate and modify the following line:
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

# Replace with:
$ActionFileDefaultTemplate RSYSLOG_FileFormat

# Restart rsyslog to apply changes
sudo systemctl restart rsyslog

Verify Updated Log Format:

sudo tail -f /var/log/syslog

Rocky Linux Log Configuration

Modify rsyslog.conf on Rocky Linux for proper timestamp formatting.

# Open rsyslog configuration file
sudo nano /etc/rsyslog.conf

# Locate and modify the following line:
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

# Replace with:
$ActionFileDefaultTemplate RSYSLOG_FileFormat

# Restart rsyslog to apply changes
sudo systemctl restart rsyslog

Check Logs for Timezone Information:

sudo journalctl -u rsyslog --no-pager | tail -n 20

System-Wide Time Synchronization

Ensure that both Ubuntu and Rocky Linux systems are correctly synchronized using timedatectl or chronyd.

# Set the correct timezone
sudo timedatectl set-timezone America/New_York

# Restart the time synchronization service
sudo systemctl restart systemd-timesyncd

✅ Confirm Time Synchronization:
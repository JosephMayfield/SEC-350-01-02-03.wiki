# Syslog Tech Journal Entry

## Overview

In this Tech Journal entry, I document the configuration steps necessary to set up a Syslog server and Syslog clients. Syslog is a standard for message logging in Unix-like systems, which allows devices on the network to send log information to a centralized server. This helps in monitoring, troubleshooting, and auditing network activity.

In this case, we have a **Syslog Server** (log01) and two **Syslog Clients** (fw01 and web01), where the clients send their logs to the server.

## Configuring the Syslog Server (log01)

### 1. Install rsyslog on log01

First, we need to ensure that `rsyslog` is installed on the Syslog server (log01). Rsyslog is the service that will receive logs from clients.

**Install rsyslog (if not already installed):**

```bash
sudo yum install rsyslog -y

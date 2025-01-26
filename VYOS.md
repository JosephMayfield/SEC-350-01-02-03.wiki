# VYOS Tech Journal Entry

## Overview

VYOS is an open-source network operating system based on Linux, which serves as a highly configurable router, firewall, VPN server, and more. It is widely used for network management and security, and in this journal entry, I document the steps taken to configure various network services during my SEC350-01/02/03: Enterprise and Network Security Controls course. The entry covers setting the hostname, configuring network interfaces, setting the default gateway, DNS configuration, enabling NAT (Network Address Translation), and DNS forwarding.

## Configuring VYOS

### 1. Setting the Hostname

Setting the hostname on VYOS is one of the first steps for identification on the network. The hostname helps to distinguish the device from other devices in the network.

**Commands to set the hostname:**

```bash
configure
set system host-name <hostname>
commit
save
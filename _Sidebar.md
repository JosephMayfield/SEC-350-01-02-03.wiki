# SEC-350-01/02/03: Enterprise and Network Security Controls - Spring 2025 (2025SP)

Welcome to the GitHub Wiki for SEC-350-01/02/03: Enterprise and Network Security Controls. This course focuses on various aspects of network security, including firewalls, syslog configuration, NAT, and DNS forwarding.

## Course Overview

This course covers enterprise-level network security controls and configurations. Students will learn how to set up and manage firewalls, configure syslog servers and clients, and establish secure network communication across multiple systems.

### Key Areas of Focus:
- **Vyos Firewall Configuration**
- **Web Server (HTTPD) Setup**
- **Syslog Configuration (Rsyslog)**
- **Network Address Translation (NAT)**
- **DNS Forwarding**

---

## Deliverables

### **Deliverable 1: Screenshot of Web Browser Access**
- Use **rw01** to browse to **champlain.edu**.
- Take a screenshot showing your **vSphere Console Name** and the browser window.
![dmz1](https://github.com/user-attachments/assets/c53d8fce-8b64-4267-bfc7-5375f5f80fb1)


### **Deliverable 2: Ping to Google from fw01**
- Ensure the firewall is correctly set up and that you can ping `google.com` from **fw01**.
- Submit the screenshot showing the ping success.
![dmz2](https://github.com/user-attachments/assets/8c158846-c159-42bb-b234-52b6f0912dc0)


### **Deliverable 3: DNS Forwarding and Ping Results**
- After setting up DNS forwarding on **fw01**, test DNS resolution on **web01**.
- Provide a screenshot of both successful ping to `8.8.8.8` and failed DNS lookup for `google.com`.
![dmz3](https://github.com/user-attachments/assets/fe5e87f6-802d-41b5-9880-f8662c6387ae)


### **Deliverable 4: Successful Ping to Google from Web01**
- After configuring DNS on **fw01**, successfully ping `google.com` from **web01**.
- Take a screenshot showing the successful ping.
![realdmz4](https://github.com/user-attachments/assets/91dd9414-6d52-4124-9b4e-186ec82f2cc1)



### **Deliverable 5: Configuration Verification on Log01**
- Configure **Log01** with the correct IP address and hostname.
- Successfully ping `google.com` from **log01**.
- Submit a screenshot of **Log01**'s `ifconfig` and successful ping.
![dmz5](https://github.com/user-attachments/assets/e0cb6210-81b5-4f56-8a48-b3144de2eca4)


### **Deliverable 6: Web Server Test Page**
- Add HTTP ports (80, 443) to **web01**.
- Browse the test page hosted on **web01** from **rw01**.
- Provide a screenshot of the successful test page access.
![dmz6](https://github.com/user-attachments/assets/2424cc33-ab92-4dff-a1ec-dc08786f6a90)


### **Deliverable 7: Log01 Message File Test**
- After sending logs from **web01**, check the `/var/log/messages` on **log01**.
- Provide a screenshot of the log entries.
![dmz7](https://github.com/user-attachments/assets/f09f484e-8fae-4e3a-aa11-9ea69fd6ae5b)


### **Deliverable 8: Layered SSH Session**
- SSH from **rw01** to **web01**, and then from **web01** to **log01**.
- Take a screenshot showing the SSH session in layers.
![dmz8](https://github.com/user-attachments/assets/f80f6bf1-8a9a-4af8-8167-3424bbdbb71b)


---

## Configuration and Setup Details

### **Changing Password and User Setup**
- Use the `passwd` command to change passwords.
- Create a new sudo user with the `adduser` command.

### **Vyos Configuration**
- Set IP addresses using `configure`, `set`, and `save` commands.
- Set default gateway and DNS for **fw01**.
- Test connectivity by pinging `google.com`.

### **Syslog Configuration (Log01, fw01, Web01)**
- Install and configure `rsyslog` to forward logs between **fw01**, **web01**, and **log01**.
- Open UDP and TCP 514 ports in the firewall.
- Verify the setup by tailing `/var/log/messages` on **log01**.

---

## Resources
- [Vyos Documentation](https://vyos.io/)
- [Rsyslog Documentation](https://www.rsyslog.com/doc/)

---

## Notes
- Make sure all firewalls and permissions are set correctly before testing.
- Follow the step-by-step guide for rsyslog configuration to ensure proper log forwarding.
Instructions:
Copy the code above.
Go to your GitHub repository.
In the top menu, click on the Wiki tab.
Click on Create the first page.
Paste the code into the editor.
Save the page.
This will create a comprehensive front page with all the relevant course information, deliverables, and configuration steps.








# Cybersecurity-Home-Lab

Goal
Build a small, SOC lab with:
An endpoint (Ubuntu) that I can monitor,
An attacker machine (Kali) to generate adversarial traffic,
A SIEM (Wazuh) to collect logs, detect and visualize attacks.

Overview / Architecture
[ Kali (attacker) ]  ← attacks →  [ Ubuntu (endpoint) ]
                          ↓
                         logs
                          ↓
                     [ Wazuh (SIEM) ]


All VMs run inside VirtualBox on a single host machine.

Step 1 — Virtualization

Before anything: check whether your computer supports virtualization.

Open Task Manager → Performance → CPU and look for Virtualization.

If it says Enabled — you’re good.

If it says Disabled — you must enable it in BIOS/UEFI.

Reboot into BIOS/UEFI and enable virtualization (example: Intel VT-x or AMD-V depending on CPU).

Quick log: Mine was disabled (of course 😅). Quick BIOS trip → enabled Intel VT-x → Boom! Ready to virtualize.

Step 2 — Install VirtualBox

Foundation of the lab is VirtualBox.

Download: https://virtualbox.org/wiki/Downloads

Install using default options (installer is straightforward).


Step 3 — Ubuntu (endpoint)

Ubuntu will be my monitored endpoint.

Download Ubuntu Desktop: https://ubuntu.com/download/desktop

In VirtualBox:

Create a new VM (allocate sensible RAM and disk depending on your host).

Mount the Ubuntu ISO and install.

After install, allocate memory + storage as needed and configure networking (NAT/Host-only/Bridged depending on your testing needs).

Step 4 — Kali Linux (attacker)

Attacker machine for generating malicious traffic.

I used Kali Linux and followed this YouTube tutorial for a smooth install:
“How To Install Kali Linux 2024 in VirtualBox | Kali Linux 2024.1” (YouTube)

Kali will be used for brute force attacks, phishing simulations, and other legal security testing within my lab.

Step 5 — Wazuh (SIEM)

Wazuh chosen for being open-source, powerful, and beginner-friendly.

Download the Wazuh OVA: https://wazuh.com (search for Wazuh OVA)

Steps I followed:

Import the OVA into VirtualBox (File → Import Appliance → select OVA).

Start the VM.

Login with default creds (if using the OVA defaults):

username: wazuh-user
password: wazuh


Find its IP:

# on the Wazuh VM
ip addr show


Access the dashboard in a browser:

https://<WAZUH-IP>

Wins from Project 1

✅ My SOC home lab is officially alive.

✅ Ubuntu (endpoint), Kali (attacker), and Wazuh (SIEM) are running.

✅ I now have the base I need to move forward with detection exercises and workflow learning.

Resources

VirtualBox → https://virtualbox.org/wiki/Downloads

Ubuntu ISO → https://ubuntu.com/download/desktop

Kali Linux Install Guide → “How To Install Kali Linux 2024 in VirtualBox” (YouTube)

Wazuh OVA → https://wazuh.com
 

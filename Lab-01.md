# Lab 01 - Environment Setup

## Overview
Set up a virtual firewall (fw01, pfSense) and a Windows workstation (wks01) to establish
a routed LAN/WAN network, connecting my student LAN to the internet

## Firewall (fw01) Setup

**Network adapters**
- Ran into an issue where my LAN connection wasn't available when configuring net0/net1
- Submitted a ticket to Cyber Admin and waited for a response
- Once resolved, I had access to the correct LAN connection and successfully "cabled"
  the firewall VM (net0 → WAN, net1 → LAN)

**Interface assignment**
- Powered on the firewall VM and used Option 1 to assign interfaces
- Assigned WAN to vtnet0 and LAN to vtnet1

**IP configuration**
- Used Option 2 to configure the WAN address, setting it to my assigned IP from the
  class network document
- Also configured the LAN interface under Option 2

## Windows Client (wks01) Setup

**VM networking**
- Set the VM's network hardware to use the LAN connection configured on the firewall
- Started the Windows VM
  - Note: to send Ctrl+Alt+Delete, you need to open the sidebar menu first
- Logged into Windows

**Hostname**
- Set the PC name to wks01-colton and restarted the computer

**IPv4 configuration**
- Manually configured the IPv4 settings, setting the IP to 10.0.5.100

## pfSense Web Configuration
- Accessed pfSense through Microsoft Edge on the Windows VM
- During WAN setup, unchecked the box blocking private networks from entering via WAN

## Testing & Verification

**From fw01:**
- Pinged champlain.edu, successful.

**From wks01 (PowerShell):**
- Ran whoami, hostname, ipconfig, and ping -n 1 google.com to confirm identity
  and connectivity.
- Ran tracert -h 3 champlain.edu to check the first 3 hops and confirm traffic was
  routing correctly from my LAN out through the firewall.

## Unfamiliar Terms

**MAC Address**
- A mac address is a devices fingerprint, none are exactly the same and they are unique to every device. It’s typically represented in (base 16) hexadecimal digits format, like 00:1A:2B:3C:4D:5E.
[^1]

**Subnet Mask**
- a subnet mask defines how many addresses belong to a network. for example: a /24 (255.255.255.0) means the network has 254 usable addresses. 
[^2]

**tracert**
- tracert shows the path that a packet takes from your machine to a destination. it can be used to diagnose where a connection is failing. 
[^3]

[^1]:https://www.netgear.com/hub/network/what-is-mac-address/
[^2]:https://www.portnox.com/cybersecurity-101/networking/what-is-a-subnet-mask/
[^3]:https://www.cloudns.net/blog/traceroute-command-tracert/
[← Back to Home](Home)
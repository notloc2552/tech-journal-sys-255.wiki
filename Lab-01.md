# Lab 01 - Virtual Firewall and Windows Client Configuration

## Overview
Set up a virtual firewall (fw01, pfSense) and a Windows workstation (wks01) to establish
a routed LAN/WAN network, connecting my student LAN to the internet.

## Firewall (fw01) Setup

**Network adapters**
- Ran into an issue where my LAN connection wasn't available when configuring net0/net1.
- Submitted a ticket to Cyber Admin and waited for a response.
- Once resolved, I had access to the correct LAN connection and successfully "cabled"
  the firewall VM (net0 → WAN, net1 → LAN).

**Interface assignment**
- Powered on the firewall VM and used Option 1 to assign interfaces.
- Assigned WAN to `vtnet0` and LAN to `vtnet1`.

**IP configuration**
- Used Option 2 to configure the WAN address, setting it to my assigned IP from the
  class network document.
- Also configured the LAN interface under Option 2.

## Windows Client (wks01) Setup

**VM networking**
- Set the VM's network hardware to use the LAN connection configured on the firewall.
- Started the Windows VM.
  - Note: to send Ctrl+Alt+Delete, you need to open the sidebar menu first.
- Logged into Windows.

**Hostname**
- Set the PC name to `wks01-colton` and restarted the computer.

**IPv4 configuration**
- Manually configured the IPv4 settings, setting the IP to `10.0.5.100`.

## pfSense Web Configuration
- Accessed pfSense through Microsoft Edge on the Windows VM.
- During WAN setup, unchecked the box blocking private networks from entering via WAN
  (needed since our "WAN" is itself a private range).

## Testing & Verification

**From fw01:**
- Pinged `champlain.edu` — successful.

**From wks01 (PowerShell):**
- Ran `whoami`, `hostname`, `ipconfig`, and `ping -n 1 google.com` to confirm identity
  and connectivity.
- Ran `tracert -h 3 champlain.edu` to check the first 3 hops and confirm traffic was
  routing correctly from my LAN out through the firewall.

## Unfamiliar Terms
*(add your Deliverable 5 answers here — e.g. MAC address, subnet mask, RFC1918, etc.)*

---
[← Back to Home](Home)
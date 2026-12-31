# Day 3 – Configuring Basic Network Hardware

## Objective
To understand router default settings, calculate IP addressing details, and configure a static IP address on a mobile hotspot.

## Tasks Completed

### Task 1 – Router Default Setup Card
Collected network configuration details using `ipconfig /all` while connected to home Wi-Fi.

- Default Gateway: `192.168.1.1`
- DHCP: Enabled
- DHCP Server: `192.168.1.1`

**File:** `hotel_router_default_card.txt`

**Note:** The router login page could not be accessed, so the screenshot `router_login_page.png` is unavailable. No router settings were changed.

### Task 2 – IP Address Worksheet
Collected hotspot network details and calculated the network information.

- IPv4 Address: `172.20.10.3`
- Subnet Mask: `255.255.255.240`
- Prefix Length: `/28`
- Network Address: `172.20.10.0`
- Broadcast Address: `172.20.10.15`
- Usable Hosts: `14`
- First Usable IP: `172.20.10.1`
- Last Usable IP: `172.20.10.14`
- Default Gateway: `172.20.10.1`

**File:** `hotel_ip_worksheet.txt`

### Task 3 – Static IP Configuration
Temporarily configured a static IP address on the Wi-Fi adapter while connected to the iPhone hotspot.

- Static IP: `172.20.10.2`
- Subnet Mask: `255.255.255.240`
- Default Gateway: `172.20.10.1`
- DNS Server: `172.20.10.1`
- DHCP: Disabled

Verified internet access successfully and saved the configuration proof. After testing, restored automatic IP and DNS settings.

**File:** `hotel_static_proof.txt`

## Files Included
1. `hotel_router_default_card.txt`
2. `hotel_ip_worksheet.txt`
3. `hotel_static_proof.txt`

## Learning Outcome
Learned how to identify router DHCP settings, calculate IPv4 subnet details, configure a static IP address, test network connectivity, and restore automatic network settings.

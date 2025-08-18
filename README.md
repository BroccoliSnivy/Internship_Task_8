# Internship – Day 8: VPN Testing and Privacy Evaluation

## Objective

Today, I tested a free VPN service, **VPN Book**, to understand how VPNs mask IP addresses and encrypt browsing activity. This exercise aimed to demonstrate the difference in online exposure with and without a VPN.

---

## Steps Performed

### 1. Checked Exposure Without VPN

- Before connecting to any VPN, I visited [WhatIsMyIPAddress.com](https://www.whatismyipaddress.com/) to check my public IP, ISP, and location.

- This step highlighted how easily my location and network information are exposed online. (Information redacted for obvious reasons)

![alt](/home/spartan/Desktop/task_8/Screenshots/whatismyip.png)

---

### 2. Downloaded VPN Configuration Files

- VPN Book does not require a login and provides OpenVPN configuration files in a ZIP folder.

- Downloaded the ZIP containing four `.ovpn` files for different server locations.

- VPN Book :
  
  ![alt](/home/spartan/Desktop/task_8/Screenshots/VPNBook.png)

- Downloaded OVPN config files : 
  
  ![alt](/home/spartan/Desktop/task_8/Screenshots/ConfigFiles.png)

---

### 3. Installed and Used OpenVPN Client

- Used the OpenVPN client via the terminal.

- Imported one of the `.ovpn` files and connected to a VPN server.

- Using tcp443 vpn config file for this test. Input appropriate username and password as given on the vpn book website.
  
  ![alt](/home/spartan/Desktop/task_8/Screenshots/openvpn.png)

---

### 4. Verified IP Address After VPN Connection

- Visited [WhatIsMyIPAddress.com](https://www.whatismyipaddress.com/) again after connecting.

- Confirmed that my IP address and location had changed, showing that traffic is now routed through the VPN server.
  
  ![alt](/home/spartan/Desktop/task_8/Screenshots/vpnused.png)

---

### 5. Compared Browsing Speed and Experience

- Browsing with VPN showed slightly higher latency, which is normal due to encryption overhead.

- Disconnecting the VPN returned browsing speed to normal, but privacy is no longer protected.

---

### 6. Observed VPN Benefits and Limitations

**Benefits:**

- IP masking and location hiding.

- Encryption of internet traffic.

- Useful for testing or learning purposes without creating an account.

**Limitations:**

- Free VPN services may have limited server locations.

- Speeds can be slightly slower than direct ISP connections.

- Not suitable for highly sensitive or professional-level privacy needs.

---

## Observations and Analysis

- Using VPN Book for testing clearly demonstrates how online activity and IP information can be hidden.

- Terminal-based OpenVPN allows direct control over server connections.

- Screenshots of before and after VPN connections effectively illustrate the impact of using a VPN.

---

## Summary

In today’s task, I tested VPN Book for educational purposes to explore IP masking and encryption using OpenVPN. Screenshots were taken to compare my information and location before and after connecting to the VPN, showing how VPNs can protect privacy. This exercise reinforced practical skills in VPN setup, encryption understanding, and awareness of privacy exposure.

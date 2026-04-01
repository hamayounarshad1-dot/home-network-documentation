# 🏠 Hamayoun’s Home Network Documentation

## 📌 Overview
This repository documents the full physical and logical design of **Hamayoun’s Home Network**, including topology diagrams, addressing schemes, device configurations, and security practices. This documentation is intended for academic, portfolio, and reference purposes.

---

# 1. 🖧 Physical Topology

The physical topology describes how devices are physically connected using cables and wireless links.

### **Physical Layout Summary**
- **Home Router (Cisco 2901)**  
  ↳ Connected via Ethernet to **Home Switch (Cisco 2960‑24TT)**  
- **Home Switch** connects to:  
  - PC‑1 (wired)  
  - PC‑2 (wired)  
  - Home Access Point (wired)  
- **Home Access Point** provides WiFi to:  
  - Laptop‑0  
  - Laptop‑1  
  - Laptop‑2  
  - Smartphone‑0  
  - Smartphone‑1  
  - Smartphone‑2  
  - SmartTV‑1  

### **Physical Topology Diagram**
(Using your uploaded GitHub image)

<img width="1918" height="1076" alt="Home Network Topology" src="https://github.com/user-attachments/assets/8bddba04-63c2-4945-b4d3-fd6584b8fcbb" />

---

# 2. 🌐 Logical Topology

The logical topology describes how data flows, IP addressing, and logical relationships between devices.

### **Logical Structure**
- Single LAN: `192.168.50.0/24`
- Router provides:
  - Default Gateway  
  - DHCP  
  - DNS Forwarding  
  - NAT/PAT  
- Access Point operates in Layer 2 bridge mode  
- All wireless clients receive DHCP addresses  

---

# 3. 🏷️ Addressing Documentation

## **IPv4 Addressing Table**

| Device Name     | Interface   | IP Address            | Notes |
|-----------------|-------------|------------------------|-------|
| Home‑Router     | G0/1        | 192.168.50.1          | Default Gateway |
| Home‑AP1        | VLAN1       | 192.168.50.2          | Static |
| PC‑1            | NIC         | 192.168.50.10         | Static |
| PC‑2            | NIC         | 192.168.50.11         | Static |
| Laptop‑0        | Wireless0   | DHCP (192.168.50.104) | Dynamic |
| Laptop‑1        | Wireless0   | DHCP (192.168.50.105) | Dynamic |
| Laptop‑2        | Wireless0   | DHCP (192.168.50.106) | Dynamic |
| Smartphone‑0    | Wireless0   | DHCP (192.168.50.102) | Dynamic |
| Smartphone‑1    | Wireless0   | DHCP (192.168.50.101) | Dynamic |
| Smartphone‑2    | Wireless0   | DHCP (192.168.50.103) | Dynamic |
| SmartTV‑1       | Wireless0   | DHCP (192.168.50.107) | Dynamic |

### **DHCP Scope**
- **Range:** `192.168.50.100 – 192.168.50.200`  
- **Subnet Mask:** `255.255.255.0`  
- **Default Gateway:** `192.168.50.1`  
- **DNS Server:** `8.8.8.8`  

---

# 4. 📡 Network Devices & Services

## **Home Router (Cisco 2901)**
- Routing  
- DHCP Server  
- NAT/PAT  
- DNS Forwarding  
- Basic ACL firewall  

## **Home Switch (Cisco 2960‑24TT)**
- Layer 2 switching  
- VLAN1 (default)  
- AP and PCs connected  

## **Home Access Point**
- SSID: **HomeWiFi**  
- Security: **WPA2‑PSK**  
- Encryption: **AES**  
- Password: `StrongPassword123`  
- DHCP disabled (router handles DHCP)  

## **End Devices**
- PCs (wired)  
- Laptops (wireless)  
- Smartphones (wireless)  
- Smart TV (wireless)  

---

# 5. ⚙️ Device Configurations

## **Router Configuration (Cisco 2901)**

hostname Home-Router

interface GigabitEthernet0/1
ip address 192.168.50.1 255.255.255.0
no shutdown

ip dhcp pool HOME-POOL
network 192.168.50.0 255.255.255.0
default-router 192.168.50.1
dns-server 8.8.8.8
range 192.168.50.100 192.168.50.200

ip domain-name home.local
ip name-server 8.8.8.8

ip nat inside source list 1 interface GigabitEthernet0/0 overload
access-list 1 permit 192.168.50.0 0.0.0.255

Code

---

## **Switch Configuration (Cisco 2960)**

hostname Home-SW

interface vlan 1
ip address 192.168.50.3 255.255.255.0
no shutdown

interface FastEthernet0/1
switchport mode access

interface FastEthernet0/2
switchport mode access

interface FastEthernet0/3
switchport mode access

Code

---

## **Access Point Configuration**

SSID: HomeWiFi
Security: WPA2-PSK
Password: StrongPassword123
Encryption: AES
DHCP: Disabled
Management IP: 192.168.50.2

Code

---

# 6. 🔐 Secure Credential Storage Method

To securely store login credentials for network devices, the following method is used:

## **Encrypted Password Manager (Primary Method)**
All device credentials (router, switch, AP, WiFi password) are stored in a **zero‑knowledge encrypted password manager**, such as:

- Bitwarden  
- 1Password  
- KeePassXC  

### **Security Practices**
- Master password stored only in memory  
- Two‑factor authentication enabled  
- Encrypted vault backup stored offline  
- No plaintext passwords stored in GitHub  
- Router and switch passwords encrypted using Cisco’s built‑in encryption:

service password-encryption
enable secret <encrypted>
username admin secret <encrypted>

Code

---

# 7. 📁 Recommended Repository Structure

/home-network-documentation
│
├── README.md
├── images/
│   ├── physical-topology.png
│   └── logical-topology.png
├── configs/
│   ├── router-config.txt
│   ├── switch-config.txt
│   └── ap-config.txt
└── docs/
├── addressing.md
├── devices.md
└── security.md

Code

---

# 8. ✅ Conclusion

This documentation provides a complete, professional overview of your home network, suitable for:

- Academic submission  
- GitHub portfolio  
- Real‑world reference  
- Future upgrades  



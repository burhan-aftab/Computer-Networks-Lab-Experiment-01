# Computer Networks Lab – Experiment 01
## Basic Cisco Switch Configuration & Port Security

### 📌 Project Overview
This project demonstrates the fundamentals of computer networking using **Cisco Packet Tracer**. The lab focuses on configuring a Cisco 2960 switch, connecting multiple PCs, assigning IP addresses, testing network connectivity, and implementing basic switch security.

### 🎯 Objectives
- Understand basic Cisco IOS commands.
- Configure a Cisco switch hostname and passwords.
- Enable password encryption.
- Configure VTY line password settings.
- Connect multiple PCs through a switch.
- Assign IP addresses to PCs.
- Verify connectivity using the Ping command.
- Examine the MAC address table.
- Configure Port Security and Sticky MAC.

### 🖥️ Network Topology
The network consists of:

- 1 × Cisco 2960 Switch
- 2 × PCs (PC0 and PC1)
- Ethernet connections
- Console connection for switch configuration

### 🌐 IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.3 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |

### ⚙️ Switch Configuration

The following configurations were performed:

**1. Hostname Configuration**
```bash
hostname SWR-2024
```

**2. Password Configuration**
```bash
enable password cisco
enable secret cisco123
```

**3. VTY Password Configuration**
```bash
line vty 0 15
password cisco456
login
exit
```

**4. Password Encryption**
```bash
service password-encryption
```

**5. MOTD Banner**
```bash
banner motd #This device is for authorized persons only. Unauthorized access is prohibited.#
```

### 🔐 Port Security Configuration

Port Security was configured on FastEthernet 0/1.

```bash
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
end
```

This configuration allows one learned MAC address on the secured port and uses Sticky MAC to learn the connected device's MAC address.

### 🧪 Testing & Verification

The following tests and checks were performed:

- Successful connectivity test between PC0 and PC1 using Ping.
- MAC address table verification.
- Port Security configuration verification.
- Sticky MAC address learning.
- Switch configuration saved using `copy running-config startup-config`.

### 💻 Software Used
- Cisco Packet Tracer
- Cisco 2960 Switch
- Windows PC

### 📚 Learning Outcomes

Through this practical lab, I gained hands-on experience with:

- Basic network device configuration.
- Cisco IOS command-line interface (CLI).
- IP addressing and network connectivity.
- MAC address learning and switching.
- Basic switch security using Port Security.
- Network troubleshooting and verification.

### 📁 Project File
The Cisco Packet Tracer project file (`.pkt`) is included in this repository. Open it using Cisco Packet Tracer to explore the network topology and configurations.

### 👨‍💻 Author
**Burhan Aftab**

BS Computer Science Student

**Interests:** Computer Networking | Cybersecurity | Network Security

---

*This project was completed as part of my Computer Networks Lab practical learning.*


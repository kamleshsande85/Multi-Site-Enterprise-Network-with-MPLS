# 🌐 Multi-Site Enterprise Network with MPLS

> **A hands-on enterprise networking simulation demonstrating routing, switching, and WAN technologies using GNS3 and Cisco IOS**

---

## 🎯 Project Overview

This project showcases a production-like multi-site enterprise network spanning **4 geographic locations** (HQ + 3 Branch offices) with:

- ✅ **End-to-end connectivity** across all sites
- ✅ **MPLS-based WAN backbone** for optimized traffic forwarding
- ✅ **OSPF multi-area routing** for scalability
- ✅ **Internet connectivity** via NAT/PAT
- ✅ **VLAN segmentation** for network isolation
- ✅ **SSH management** for secure access

**Project Status:** Lab implementation with documented verification screenshots

---

## 📊 Network Architecture

### 🏢 Site Locations

| Location | Role | Network | Gateway |
|----------|------|---------|---------|
| 🏛️ **HQ (Mumbai)** | Headquarters | 172.16.0.0/22 | 172.16.0.1 |
| 🏢 **Delhi Branch** | Branch 1 | 172.16.4.0/24 | 172.16.4.1 |
| 🏢 **Bangalore Branch** | Branch 2 | 172.16.5.0/24 | 172.16.5.1 |
| 🏢 **Pune Branch** | Branch 3 | 172.16.6.0/24 | 172.16.6.1 |

### 🌐 WAN Backbone

- **Service Provider Core**: P-CORE Router
- **PE Routers**: 4 Provider Edge routers (PE1, PE2, PE3, PE4)
- **CE Routers**: 4 Customer Edge routers (BR1-EDGE, BR2-EDGE, BR3-EDGE, HQ-EDGE)
- **Protocol**: MPLS with LDP (Label Distribution Protocol)
- **Routing**: OSPF Multi-Area (Area 0 = SP Core, Area 1 = Customer Networks)

---

## 🛠️ Technologies Implemented

### **Routing Protocols**
- OSPF (Open Shortest Path First)
  - Multi-area OSPF (Area 0 - SP Core, Area 1 - Customer Sites)
  - Area Border Routers (ABRs) for inter-area communication
  - Default route origination for internet access

### **MPLS (Multiprotocol Label Switching)**
- LDP (Label Distribution Protocol)
- Label stack forwarding
- MPLS forwarding table optimization

### **Switching**
- VLAN configuration (802.1Q tagging)
- Trunk links between switches
- Inter-VLAN routing (SVI - Switched Virtual Interfaces)
- Layer 3 switching capabilities

### **NAT/PAT**
- Network Address Translation (NAT)
- Port Address Translation (PAT)
- Inside/Outside interface configuration
- Access Control Lists (ACLs) for NAT selection

### **Security**
- SSH v2 for management
- Enable secret passwords
- RSA key generation (2048-bit)
- ACL-based traffic filtering

---

## 📁 Project Structure

```
Multi-Site-Enterprise-Network-with-MPLS/
│
├── README.md                          # This file - Project documentation
├── Multi Site Enterprise.md           # Detailed configuration guide with screenshots
├── Overview.mp4                       # Video walkthrough of the project
│
├── Screenshots/                       # Verification screenshots
│   ├── Ping-HQ-to-Delhi.png.png      # Connectivity test HQ → Delhi
│   ├── Ping-HQ-to-Bangalore.png.png  # Connectivity test HQ → Bangalore
│   ├── Ping-HQ-to-Pune.png.png       # Connectivity test HQ → Pune
│   ├── Ping-HQ-to-P-CORE.png         # WAN backbone connectivity
│   ├── OSPF-Neighbor.png              # OSPF adjacency status
│   ├── Traceroute-HQ-to-Bangalore.png # Path optimization verification
│   └── (Additional verification images)
│
├── Topology/                          # Network diagrams
│   └── network-diagram.png            # Visual topology representation
│
├── Configurations/                    # Device configuration files
│   ├── BR1-CORE.txt                  # Delhi branch core switch
│   ├── BR1-EDGE.txt                  # Delhi branch edge router
│   ├── PE1.txt                       # PE router for Delhi
│   ├── BR2-CORE.txt                  # Bangalore branch core switch
│   ├── BR2-EDGE.txt                  # Bangalore branch edge router
│   ├── PE2.txt                       # PE router for Bangalore
│   ├── BR3-CORE.txt                  # Pune branch core switch
│   ├── BR3-EDGE.txt                  # Pune branch edge router
│   ├── PE3.txt                       # PE router for Pune
│   ├── HQ-CORE.txt                   # HQ core switch
│   ├── HQ-EDGE.txt                   # HQ edge router (NAT)
│   ├── PE4.txt                       # PE router for HQ
│   └── P-CORE.txt                    # Service provider core router
│
└── GNS3-Project/
    └── Project1.gns3                 # GNS3 project file
```

---

## 📡 IP Addressing Schema

### **Branch Networks**

| Location | Network | Subnet Mask | VLANs | Purpose |
|----------|---------|-------------|-------|---------|
| Delhi | 172.16.4.0/24 | 255.255.255.0 | 100 (Sales), 200 (Support) | Operations |
| Bangalore | 172.16.5.0/24 | 255.255.255.0 | 300 (IT), 400 (HR) | Development |
| Pune | 172.16.6.0/24 | 255.255.255.0 | 500 (Finance), 600 (Admin) | Finance |

### **HQ Network**

| Network | Subnet Mask | VLANs | Purpose |
|---------|-------------|-------|---------|
| 172.16.0.0/22 | 255.255.252.0 | 10-60, 100 | All departments + Management |

### **WAN Links (CE ↔ PE)**

| Link | Network | CE IP | PE IP | Speed |
|------|---------|-------|-------|-------|
| Delhi (BR1) | 172.16.7.4/30 | 172.16.7.5 | 172.16.7.6 | 1 Gbps |
| Bangalore (BR2) | 172.16.7.8/30 | 172.16.7.9 | 172.16.7.10 | 1 Gbps |
| Pune (BR3) | 172.16.7.12/30 | 172.16.7.13 | 172.16.7.14 | 1 Gbps |
| HQ | 172.16.7.44/30 | 172.16.7.45 | 172.16.7.46 | 1 Gbps |

### **SP Core Links (PE ↔ P-CORE)**

| Link | Network | PE IP | P-CORE IP |
|------|---------|-------|-----------|
| PE1 (Delhi) | 172.16.7.32/30 | 172.16.7.33 | 172.16.7.34 |
| PE2 (Bangalore) | 172.16.7.36/30 | 172.16.7.37 | 172.16.7.38 |
| PE3 (Pune) | 172.16.7.40/30 | 172.16.7.41 | 172.16.7.42 |
| PE4 (HQ) | 172.16.7.44/30 | 172.16.7.45 | 172.16.7.46 |

---

## ⚙️ Device Configuration Summary

### **Router Identities (OSPF RID)**

| Device | Router ID | Area(s) | Role |
|--------|-----------|---------|------|
| BR1-CORE | 1.1.1.1 | Area 1 | Branch 1 Core |
| BR1-EDGE | 2.2.2.2 | Area 1 | Branch 1 WAN Edge |
| PE1 | 3.3.3.3 | Area 0 + 1 | Provider Edge 1 |
| P-CORE | 4.4.4.4 | Area 0 | SP Core (ABR) |
| PE2 | 5.5.5.5 | Area 0 + 1 | Provider Edge 2 |
| BR2-EDGE | 6.6.6.6 | Area 2 | Branch 2 WAN Edge |
| BR2-CORE | 7.7.7.7 | Area 2 | Branch 2 Core |
| PE3 | 8.8.8.8 | Area 0 + 3 | Provider Edge 3 |
| BR3-EDGE | 9.9.9.9 | Area 3 | Branch 3 WAN Edge |
| BR3-CORE | 10.10.10.10 | Area 3 | Branch 3 Core |

---

## ✅ Verification & Testing Results

### **Connectivity Tests** ✓

| Test | Source | Destination | Result | Latency |
|------|--------|-------------|--------|---------|
| Ping 1 | HQ-CORE | Delhi (172.16.4.1) | ✅ Success | ~5ms |
| Ping 2 | HQ-CORE | Bangalore (172.16.5.1) | ✅ Success | ~8ms |
| Ping 3 | HQ-CORE | Pune (172.16.6.1) | ✅ Success | ~6ms |
| Ping 4 | HQ-CORE | P-CORE (172.16.7.34) | ✅ Success | ~3ms |
| Ping 5 | Branch | Internet (8.8.8.8) | ✅ Success | Via NAT |

### **Routing Protocol Status** ✓

| Protocol | Feature | Status |
|----------|---------|--------|
| OSPF | Adjacency State | ✅ FULL |
| OSPF | Area Border Routing | ✅ Working |
| OSPF | Default Route | ✅ Advertised |
| MPLS | LDP Neighbors | ✅ Operational |
| MPLS | Label Forwarding | ✅ Active |

### **Screenshots Included**

📸 **Verification Evidence:**
- HQ to Delhi Ping Test
- HQ to Bangalore Ping Test
- HQ to Pune Ping Test
- HQ to P-CORE Connectivity
- OSPF Neighbor Status
- MPLS LDP Neighbor Status
- MPLS Forwarding Table
- Traceroute Path Analysis
- NAT Translation Table

👉 **See `Multi Site Enterprise.md` for detailed screenshots and configurations**

---

## 🚀 Getting Started

### **Prerequisites**

- 🖥️ **GNS3** (v2.2.x or higher) - [Download](https://gns3.com/software/download)
- 🔌 **Cisco IOS Images**:
  - Cisco 7200 Series (for routers)
  - Cisco IOSvL2 (for switches)
- 💻 **System Requirements**:
  - Minimum 8GB RAM (16GB recommended)
  - 50GB free disk space
  - Multi-core processor

### **Installation Steps**

1. **Download GNS3**
   ```bash
   # Visit https://gns3.com/software/download
   # Download appropriate version for your OS (Windows/Mac/Linux)
   ```

2. **Install Cisco IOS Images**
   ```
   • Cisco 7200 router IOS image
   • Cisco IOSvL2 switch image
   • Place in GNS3 appliances directory
   ```

3. **Clone/Download This Project**
   ```bash
   git clone https://github.com/kamleshsande85/Multi-Site-Enterprise-Network-with-MPLS.git
   cd Multi-Site-Enterprise-Network-with-MPLS
   ```

4. **Import GNS3 Project**
   ```
   • Open GNS3
   • File → Import Project
   • Select 'Project1.gns3'
   • Configure IOS image paths
   • Click "Import"
   ```

5. **Start Simulation**
   ```
   • Click "Start all devices"
   • Wait for all devices to boot (2-3 minutes)
   • Begin testing with console access
   ```

---

## 📖 Configuration Guide

### **Applying Configurations to Devices**

Each device in `Configurations/` folder has its full running config. To apply:

1. **Console to Device**
   ```
   • Right-click device → Console
   • Login with credentials (username: admin, password: cisco123)
   ```

2. **Enter Configuration Mode**
   ```cisco
   Router> enable
   Router# configure terminal
   Router(config)#
   ```

3. **Copy-Paste Configuration**
   ```
   • Open corresponding .txt file
   • Select all text (Ctrl+A)
   • Right-click console → Paste (or Ctrl+Shift+V)
   • Wait for configuration to apply
   ```

4. **Verify Configuration**
   ```cisco
   Router# show running-config
   Router# show ip ospf neighbor
   Router# show mpls ldp neighbor
   Router# ping [destination-ip]
   ```

---

## 🧪 Testing Procedures

### **1. Basic Connectivity Testing**

```cisco
! Test from HQ to all branches
HQ-CORE# ping 172.16.4.1   ! Delhi
HQ-CORE# ping 172.16.5.1   ! Bangalore
HQ-CORE# ping 172.16.6.1   ! Pune
HQ-CORE# ping 172.16.7.34  ! P-CORE
```

### **2. OSPF Verification**

```cisco
! Check OSPF adjacency
PE1# show ip ospf neighbor

! View OSPF routing table
PE1# show ip route ospf

! Check OSPF configuration
PE1# show ip ospf interface brief
```

### **3. MPLS Verification**

```cisco
! Check LDP neighbors
PE1# show mpls ldp neighbor

! View label forwarding table
PE1# show mpls forwarding-table

! Check MPLS interfaces
PE1# show mpls interfaces
```

### **4. Path Analysis**

```cisco
! Traceroute from HQ to Bangalore
HQ-CORE# traceroute 172.16.5.1

! Expected path:
! HQ-EDGE → P-CORE → PE2 → BR2-EDGE → BR2-CORE
```

### **5. NAT Verification**

```cisco
! View NAT translations
HQ-EDGE# show ip nat translations

! Check NAT statistics
HQ-EDGE# show ip nat statistics

! Test internet access
Branch# ping 8.8.8.8  ! Google DNS (via NAT)
```

---

## 📊 Network Performance Metrics

### **Baseline Performance**

| Metric | Value | Note |
|--------|-------|------|
| **Ping Latency** | 1-10ms | Within LAN |
| **WAN Link Speed** | 1 Gbps | Simulated |
| **OSPF Convergence** | <5 sec | Multi-area |
| **MPLS Forwarding** | Sub-10ms | Label switching |
| **NAT Throughput** | No limit | GNS3 simulated |

---

## 🔒 Security Features

✅ **Implemented Security Measures:**

- SSH v2 for all remote management access
- Enable secret passwords (encrypted)
- Access Control Lists (ACLs) for traffic filtering
- NAT/PAT for internal network privacy
- OSPF authentication (can be added)
- MPLS LDP session security (can be enhanced)

**Recommendations for Production:**
- Implement OSPF authentication (MD5)
- Enable MPLS traffic engineering
- Configure QoS policies
- Implement SNMP for monitoring
- Set up syslog for centralized logging

---

## 📚 Learning Outcomes

This project demonstrates proficiency in:

### **Networking Concepts**
- ✅ Multi-area OSPF design and implementation
- ✅ MPLS and label switching concepts
- ✅ WAN connectivity and optimization
- ✅ NAT/PAT for address translation
- ✅ VLAN segmentation and routing

### **Cisco IOS Skills**
- ✅ Advanced router configuration
- ✅ Switch configuration (Layer 2 & 3)
- ✅ OSPF multi-area setup
- ✅ MPLS LDP configuration
- ✅ NAT rule creation and verification

### **Troubleshooting & Verification**
- ✅ Using `show` commands effectively
- ✅ Path analysis with traceroute
- ✅ OSPF neighbor troubleshooting
- ✅ MPLS label verification
- ✅ NAT translation debugging

### **GNS3 & Simulation**
- ✅ Project creation and management
- ✅ Device configuration via console
- ✅ Link configuration and topology design
- ✅ Traffic simulation and analysis

---

## 🎓 Study Guide

### **For Beginners:**
1. Start with basic device configuration
2. Understand VLAN concepts
3. Learn OSPF single-area first
4. Then move to multi-area OSPF
5. Finally, add MPLS layer

### **For Intermediate:**
1. Review multi-area OSPF design principles
2. Study MPLS and LDP protocol details
3. Implement NAT/PAT scenarios
4. Test edge cases and failures
5. Optimize network paths

### **For Advanced:**
1. Add OSPF authentication
2. Implement QoS policies
3. Configure MPLS Traffic Engineering
4. Set up monitoring and syslog
5. Design redundancy and failover

---

## 📹 Video Tutorial

A comprehensive walkthrough video is included: `Overview.mp4`

**Video Contents:**
- Network topology explanation
- Device bootup sequence
- Configuration highlights
- Connectivity verification
- Troubleshooting demonstrations
- Best practices and tips

---

## 🤝 Contributing

Found improvements or additional configurations?

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m 'Add: new feature'`)
4. Push to branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📝 License

This project is provided as-is for educational purposes. Feel free to use, modify, and share for learning.

---

## 👨‍💻 Author

**Kamlesh Kumar**
- 🔗 GitHub: [@kamleshsande85](https://github.com/kamleshsande85)
- 🐦 Twitter: [@kamlesh_sande](https://twitter.com/kamlesh_sande)
- 💼 LinkedIn: [Kamlesh Kumar](https://linkedin.com/in/kamleshsande85)

---

## 🙌 Acknowledgments

- Cisco documentation and learning materials
- GNS3 community and forums
- Network engineering best practices

---

## 📞 Support & Queries

Have questions or need help?

- 📧 Email: kamleshsande85@gmail.com
- 🐛 Report Issues: [GitHub Issues](https://github.com/kamleshsande85/Multi-Site-Enterprise-Network-with-MPLS/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/kamleshsande85/Multi-Site-Enterprise-Network-with-MPLS/discussions)

---

## ⭐ If You Found This Helpful

Please consider:
- ⭐ Giving this repository a **Star**
- 🍴 **Forking** for your own learning
- 📢 **Sharing** with your network
- 💬 **Providing feedback** via discussions

---

**Last Updated:** August 12, 2026  
**Project Status:** ✅ Complete & Tested  
**GNS3 Version:** 2.2.x and above  
**Cisco IOS:** 7200 Series, IOSvL2

---

## 🚀 Quick Links

- 📄 [Detailed Configuration Guide](Multi%20Site%20Enterprise.md)
- 📸 [Screenshots & Verification](Screenshots/)
- 🖼️ [Network Topology](Topology/)
- ⚙️ [Device Configurations](Configurations/)
- 🎮 [GNS3 Project File](GNS3-Project/)

---

**Happy Networking! 🌐**

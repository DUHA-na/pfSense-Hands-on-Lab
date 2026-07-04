## 🛡 pfSense Hands-on Lab

## 📌 Project Overview
This project demonstrates the installation and configuration of pfSense firewall on VMware Workstation. It includes setting up virtual networks, configuring LAN/WAN interfaces, and connecting client machines to test firewall rules and network communication.

## 🎯 Objectives
- Install pfSense on VMware Workstation
- Configure WAN & LAN interfaces
- Set up DHCP server on LAN
- Connect Windows VM to pfSense LAN
- Test network connectivity 

## 🖥 Lab Environment
- VMware Workstation
- pfSense ISO
- Windows 7/10 VM
- Host-only / VMnet network
- Internet connection (NAT or Bridged)

## ⚙ Network Topology
- WAN → Internet access
- LAN → Internal virtual network
- Windows VM → Connected to LAN via Host-only network

## 🚀 Steps Summary
- Create pfSense VM on VMware
- Install pfSense from ISO
- Assign WAN & LAN interfaces
- Configure LAN IP & DHCP
- Create Windows VM and connect it to LAN
- Test connectivity (Ping, Web access)

## 🌐 Access Information
```text
URL: https://192.168.10.1  
Username: admin  
Password: pfsense
```

## 📸 Screenshots
### pfSense Setup

![image18](images/image18.png)
![image19](images/image19.png)
![image20](images/image20.png)
![image21](images/image21.png)
![image22](images/image22.png)
![image23](images/image23.png)
![image24](images/image24.png)
![image25](images/image25.png)
![image26](images/image26.png)
![image27](images/image27.png)
![image28](images/image28.png)
![image29](images/image29.png)
![image30](images/image30.png)

### pfSense GUI

![image47](images/image47.png)
![image48](images/image48.png)
![image49](images/image49.png)
![image50](images/image50.png)
![image51](images/image51.png)
![image52](images/image52.png)
![image53](images/image53.png)
![image54](images/image54.png)

## 🎉 Result

The pfSense firewall was successfully installed and configured, and the Windows VM is communicating through the LAN network

## 📌 Notes
- Default settings can be modified later according to lab requirements
- DHCP helps automatically assign IPs to connected machines
- Host-only network ensures isolated testing environment




## 👨‍💻 Author

Duha Naasan
GitHub: https://github.com/DUHA-na

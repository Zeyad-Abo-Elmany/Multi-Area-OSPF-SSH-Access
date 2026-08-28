# Cisco Multi-Area OSPF & SSH Access Topology

A secure enterprise network simulation implementing **Multi-Area OSPF routing** for scalable traffic management and **SSH v2** for secure remote administrative access.

## 📐 Network Topology
![Topology](./Screenshot_OSPF_SSH.png)

## 🎯 Key Features & Technical Implementation
* **Multi-Area OSPF Configuration:**
  * **Area 0 (Backbone Area):** Inter-router communication (`10.0.0.0/30`).
  * **Area 1 (Standard Area):** Internal LAN network (`192.168.10.0/24`).
  * Configured **R1-Core** as an **Area Border Router (ABR)**.
* **Network Security & Management:**
  * Configured **SSH v2** with RSA key pairs (1024-bit) for encrypted terminal access.
  * Privilege level 15 user account authentication.
  * Disabled Telnet on VTY lines (`transport input ssh`).

## 🛠️ How to Test & Verify
1. **Verify OSPF Adjacency:** Run `show ip ospf neighbor` on **R1-Core** to verify the `FULL` neighbor state with **R2-Branch**.
2. **Verify SSH Access:** From **Admin-PC**, open Command Prompt and execute:
   ```bash
   ssh -l admin 192.168.10.1

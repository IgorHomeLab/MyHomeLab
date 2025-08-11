# Home Lab & IoT Network Topology

## ISP and Main Router

- **AT&T Fiber ONT/BGW320-500** (Passthrough Mode)

- **Asuswrt-Merlin GT-AXE16000** (Main Router / VLAN-aware Firewall)

---

## VLAN 10: IoT Network

- MyQ Garage Opener  
- Ring Camera  
- Rently Gateway  
- Cubo Camera  
- Frameo Picture Frame  
- LG TV C1  
- LG Washer  
- LG Dryer  
- TCL Roku TV  
- Alexa Living Room  
- Alexa Office  
- Alexa Bedroom  
- Red Kids Fire Tablet  
- Blue Kids Fire Tablet  
- iPhone Main (IoT VLAN control access only)  

---

## VLAN 20: Home Personal Network

- Desktop Main  
- iMac  
- MacBook Pro (Travel)  
- iPhone Main (Primary)  
- Razer Laptop (Non-lab)  

---

## VLAN 30: IT Homelab Mgmt Network

- **Juniper SRX345** (Lab perimeter firewall)  
  - **Aruba 2530 J9772A** (Core lab switch)  
    - **Intel Server Chassis H2312XXKR2**  
      - **Compute Module #1: Proxmox Cluster Node**  
        - pfSense VM (Lab routing/firewall)  
        - Windows Server 2022 (AD DS, DHCP, DNS)  
        - Linux Server (Ubuntu Server LTS, Docker host)  
        - Nginx reverse proxy  
      - **Compute Module #2: Proxmox Cluster Node**  
        - TrueNAS SCALE (Storage, NFS/SMB, iSCSI)  
        - Home Assistant (Smart home automation)  
        - MariaDB/PostgreSQL database servers  
        - GitLab CE (Self-hosted Git repository)  
      - **Compute Module #3: Proxmox Cluster Node**  
        - Kali Linux (Pen-testing lab)  
        - Graylog (Centralized logging)  
        - Prometheus + Grafana (Monitoring)  
        - Ansible AWX (Automation)  
      - **Compute Module #4: Proxmox Cluster Node**  
        - Linux Mint (Desktop VM for remote access)  
        - Windows 11 VM (Testing)  
        - OpenWrt Router VM (Lab network simulation)  
        - Backup VM for other nodes  
    - Dell Desktop (Lab use)  
    - MacBook Pro (Lab use)  
    - Razer Laptop (Lab use)  
  - **Dell PowerConnect 6248** (Aggregation switch)  
    - D-Link DGS-2205 (Small unmanaged test switch)  
  - **Cisco 1921 Router** (Routing experiments)  

---

## VLAN 40: Guest Network

- Guest devices (Internet only)  

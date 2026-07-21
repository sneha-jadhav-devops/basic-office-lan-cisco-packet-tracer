# 🚀 Basic Office LAN using Cisco Packet Tracer

## 📌 Project Overview

This project demonstrates the implementation of a Basic Local Area Network (LAN) using Cisco Packet Tracer. The network consists of one Cisco 2960 switch, four PCs, and one printer. Static IPv4 addresses were assigned to all devices, and network connectivity was verified using the `ping` command.

The objective of this project was to understand LAN topology, IPv4 addressing, switch-based communication, and basic network troubleshooting.

---

## 🎯 Objectives

- Design a basic office Local Area Network (LAN).
- Connect multiple end devices using a Cisco 2960 switch.
- Configure static IPv4 addresses for all devices.
- Verify network connectivity using the `ping` command.
- Understand the role of a Layer 2 switch in a LAN.
- Practice basic network troubleshooting.

---

## 🛠️ Software Used

| Software | Version |
|----------|---------|
| Cisco Packet Tracer | 8.x (or the version you used) |
| Operating System | Windows 11 |

---

## 🖥️ Devices Used

| Device | Quantity |
|---------|----------|
| Cisco 2960 Switch | 1 |
| PC | 4 |
| Printer | 1 |

---

## 🌐 Network Topology

The network consists of one Cisco 2960 switch connected to four PCs and one network printer. All devices are configured with static IPv4 addresses and belong to the same subnet (`192.168.10.0/24`).

## 🌐 Network Topology

![Network Architecture](architecture.png)

---

## 📋 IP Addressing Scheme

| Device | IP Address | Subnet Mask |
|---------|------------|-------------|
| PC1 | 192.168.10.10 | 255.255.255.0 |
| PC2 | 192.168.10.11 | 255.255.255.0 |
| PC3 | 192.168.10.12 | 255.255.255.0 |
| PC4 | 192.168.10.14 | 255.255.255.0 |
| Printer | 192.168.10.100 | 255.255.255.0 |

> **Default Gateway:** Not configured, as this project uses a single LAN without a router.
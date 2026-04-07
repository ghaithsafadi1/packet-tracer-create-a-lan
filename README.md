# Packet Tracer – Create a LAN

## Lab Overview

In this lab, I set up a branch office LAN from scratch using Cisco Packet Tracer. The tasks covered physical cabling, IPv4 address configuration (both DHCP and static), and connectivity verification using CLI networking commands.

---

## Objectives

- Connect network devices and hosts using appropriate cables
- Configure devices with IPv4 addressing (DHCP and static)
- Verify end device configuration and connectivity
- Use networking commands (`ipconfig`, `tracert`) to inspect host information

---

## Addressing Table

| Device | Interface/Port | IPv4 Address | Subnet Mask |
|--------|---------------|--------------|-------------|
| Admin PC | NIC | DHCP | N/A |
| Manager PC | NIC | DHCP | N/A |
| Printer | NIC | 192.168.1.100 | 255.255.255.0 |
| www.cisco.pt | NIC | 209.165.200.225 | N/A |

---

## Connections Table

| Device | Interface/Port | Connected To | Connection Port |
|--------|---------------|--------------|-----------------|
| Office Router | G0/0 | ISP1 | G0/0 |
| Office Router | G0/1 | Switch | G0/1 |
| Admin PC | NIC (F/0) | Switch | F0/1 |
| Manager PC | NIC (F/0) | Switch | F0/2 |
| Printer | NIC (F/0) | Switch | F0/24 |

> All connections use **copper straight-through cables**. Green link lights confirm successful physical connections.

---

## Part 1 – Connect Network Devices and Hosts

### Steps Performed

1. Powered on end devices (Admin PC, Manager PC, Printer) and Office Router via the Physical tab
2. Cabled all devices according to the Connections Table
3. Verified green link lights on all connections

---

## Part 2 – Configure Devices with IPv4 Addressing

### DHCP (Admin PC & Manager PC)

Both PCs were configured to receive IP addresses dynamically. The Office Router was pre-configured as the DHCP server for the `192.168.1.0/24` network.

### Static (Printer)

The printer was manually configured with a static IP to ensure it remains consistently reachable by other hosts on the network.

- **IP Address:** `192.168.1.100`
- **Subnet Mask:** `255.255.255.0`

### Reflection Questions

**Why are the IPv4 addresses different but subnet masks and default gateways the same?**
Each device needs a **unique IP address** to be individually identified on the network. However, all devices on the same LAN share the same subnet mask (which defines the network boundary) and the same default gateway (the router interface that leads traffic off the local network).

**What default gateway would the printer use if one were required?**
The printer would use the same default gateway as the other devices — the IP address of the Office Router's LAN interface (G0/1). This can be determined by running `ipconfig` on one of the PCs and reading the Default Gateway value.

---

## Part 3 – Verify Connectivity

### LAN Connectivity

- Pinged the Printer (`192.168.1.100`) from both Admin PC and Manager PC — **successful**
- Confirmed all devices are powered on, correctly connected, and properly addressed

### Internet Connectivity

- Opened Web Browser on the PCs and accessed `www.cisco.pt` by both IP address and URL — **successful**

**If reachable by IP but not by URL, what's the cause?**
A **DNS resolution failure**. The device can route packets to the server's IP address directly, but cannot translate the domain name (URL) into an IP address — meaning the DNS server is either unreachable, misconfigured, or not assigned to the host.

---

## Part 4 – Networking Commands

### `ipconfig` vs `ipconfig /all`

| Command | Information Shown |
|---------|------------------|
| `ipconfig` | IPv4 address, subnet mask, default gateway |
| `ipconfig /all` | All of the above + MAC address, DHCP status, DNS servers, hostname, lease info |

### `tracert www.cisco.pt`

- **How many routers are passed?** Two — the Office Router (LAN gateway) and the ISP router
- **How are routers identified?** By their IP addresses at each hop, and optionally by hostname if DNS resolves them
- **Where is the second router located?** At the ISP — it is the gateway between the branch office and the internet (represented by the ISP cloud in the topology)

---

## Concepts Demonstrated

| Concept | Description |
|---------|-------------|
| **DHCP** | Dynamic IP assignment — PCs automatically receive addressing from the router |
| **Static IP** | Manual assignment for devices that must stay at a fixed address (e.g., printers, servers) |
| **Default Gateway** | The router interface that forwards traffic destined for outside the local subnet |
| **DNS** | Resolves domain names to IP addresses — required for URL-based browsing |
| **`ipconfig /all`** | Reveals full network configuration including MAC address and DHCP details |
| **`tracert`** | Traces the path packets take to a destination, hop by hop |

---

## Reflection

**Biggest facilities challenge when setting up a LAN in a new location?**
Physical cabling infrastructure — running cables through walls, ceilings, and floors to connect devices across the office space while meeting standards for cable length and interference. Without pre-existing structured cabling, this is the most time-consuming and costly part of a new network deployment.

---

## Tools Used

- **Cisco Packet Tracer** – Network simulation and cabling
- **CLI Commands:**
  - `ipconfig` / `ipconfig /all` – View IP configuration
  - `ping <IP>` – Test Layer 3 connectivity
  - `tracert <URL>` – Trace routing path to destination

---

## Lab File

The Packet Tracer `.pkt` file for this lab can be found in the root of this repository.

---

*Part of my CCNA study portfolio — built using Cisco Packet Tracer and NetAcad curriculum.*

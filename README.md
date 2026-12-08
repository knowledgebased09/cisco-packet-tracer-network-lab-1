# DHCP, DNS & Routing Lab - Cisco Packet Tracer

A two-network lab built in Cisco Packet Tracer as part of the **Cyvero Cyber Security School** practical networking exam (26th batch). A single router connects an office LAN and a server LAN, hands out IP addresses with DHCP, and a DNS server resolves names for two web servers.

| | |
|---|---|
| **Author** | Katta Hemanth |
| **Course / Batch** | Cyber Security / 26th batch, Cyvero |
| **Trainer** | Uday Kiran |
| **Submitted** | 21-11-2026 |
| **Tool** | Cisco Packet Tracer |

## What this lab demonstrates

1. **Inter-VLAN-style routing** between two subnets on one router (connected routes)
2. **DHCP server on the router** giving PCs an IP, gateway and DNS server automatically
3. **DNS server** with A records for two web servers
4. **HTTP web servers** with custom `index.html` pages
5. End-to-end testing with `ping`, `ipconfig`, and a browser

## Topology

```
                    +-------------+
                    |  Router0    |  Cisco 1841
                    | (Central)   |
                    +--fa0/0--fa0/1--+
                       |         |
          192.168.10.254         192.168.20.254
                       |         |
               +-------+--+   +--+-------+
               | Switch0  |   | Switch1  |   2950-24
               +--+-+-+-+-+   +--+-+-+---+
                  | | | |        | | |
                PC0 PC1 PC2 PC3  Web1 Web2 DNS
```

- **Office Network** `192.168.10.0/24`: PC0-PC3 on Switch0 (fa0/1-fa0/4), addresses from DHCP
- **Server Network** `192.168.20.0/24`: Web Server 1, Web Server 2, DNS Server on Switch1 (fa0/1-fa0/3), static addresses

## IP addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Central Router | fa0/0 | 192.168.10.254 | 255.255.255.0 | - |
| Central Router | fa0/1 | 192.168.20.254 | 255.255.255.0 | - |
| PC0 - PC3 | NIC | 192.168.10.1 - .4 (DHCP) | 255.255.255.0 | 192.168.10.254 |
| DNS Server | FastEthernet0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.254 |
| Web Server 1 | FastEthernet0 | 192.168.20.11 | 255.255.255.0 | 192.168.20.254 |
| Web Server 2 | FastEthernet0 | 192.168.20.12 | 255.255.255.0 | 192.168.20.254 |

## Configuration summary

### Step 1 - Routing
Both subnets are directly connected to the router, so no static routes are needed. Each interface IP is also the default gateway for its network.

```
interface fa0/0
 ip address 192.168.10.254 255.255.255.0
 no shutdown
interface fa0/1
 ip address 192.168.20.254 255.255.255.0
 no shutdown
```

### Step 2 - DHCP
```
ip dhcp pool LAN-192-168-10-0
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.254
 dns-server 192.168.20.10
```

### Step 3 - DNS and web servers
- DNS Server: Services > DNS = **On**, with A records pointing to Web Server 1 (`192.168.20.11`) and Web Server 2 (`192.168.20.12`)
- Web Servers: Services > HTTP = **On**, `index.html` edited so each page identifies its server

## Verification

| Command / test | What it proves |
|---|---|
| `show ip route` | Both subnets appear as `C` (directly connected) |
| `show ip dhcp binding` | DHCP leased 192.168.10.1 - .4 to PC0 - PC3 |
| `ipconfig /all` (on a PC) | Correct IP, gateway and DNS received |
| `ping 192.168.20.11` from PC0 | Routing works between the two subnets |
| Browser: web server 1 / web server 2 | DNS resolution and HTTP both work |

## Repository structure

```
.
├── README.md
├── docs/
│   └── Networking_Lab_Report.pdf   # Full lab report with screenshots
├── packet-tracer/
│   └── exam_final.pkt              # Packet Tracer project file
└── configs/
    └── router-config.txt           # Router CLI configuration
```

## How to run

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer)
2. Open `packet-tracer/exam_final.pkt`
3. On each PC, open Desktop > IP Configuration and select **DHCP**
4. From PC0, ping `192.168.20.11` and browse to the web servers

## Skills practised

Cisco IOS CLI, IPv4 subnetting, router interface configuration, DHCP pools, DNS A records, HTTP services, network troubleshooting with ping and ipconfig.

## Documentation

The full step-by-step report with screenshots is in [`docs/Networking_Lab_Report.pdf`](docs/Networking_Lab_Report.pdf).

---
*Part of my cybersecurity / SOC analyst learning path.*

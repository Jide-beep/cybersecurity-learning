# Two-Router LAN Connectivity Using a Switch

## 1. Project Overview

This project demonstrates a basic Local Area Network (LAN) topology designed and simulated using Cisco Packet Tracer.

Two routers are connected to a single switch. Both router interfaces are configured within the same IP subnet to establish direct communication.

## 2. Tools Used

- Cisco Packet Tracer

## 3. Network Topology

The topology consists of:
- 2 Routers
- 1 Switch

Both routers connect to the same switch.

![Network Topology](topology.png)

## 4. IP Addressing Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| Router 1 | 10.1.1.1 | 255.255.255.0 |
| Router 2 | 10.1.1.2 | 255.255.255.0 |

**Network Address:** 10.1.1.0/24

## 5. Connectivity Testing

The `ping` command was used to test communication between the two router interfaces.

**Result:** Successful connectivity.

## 6. Skills Demonstrated

- Network topology design
- Router and switch configuration
- IPv4 addressing
- Subnet masks and subnetting
- ICMP connectivity testing
- Basic network troubleshooting

## 7. Project Outcome

Successfully established and verified communication between two routers connected to a common switch within the same IP subnet.


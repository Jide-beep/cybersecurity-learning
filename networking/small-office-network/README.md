# IP Address Conflict Demonstration Using a Switch

# IP Address Conflict Demonstration Using Cisco Packet Tracer

## 1. Project Overview

This project demonstrates a duplicate IP address configuration in a Local Area Network (LAN) using Cisco Packet Tracer.

Two routers are connected to the same switch. Both router interfaces are assigned the same IPv4 address and subnet mask to demonstrate the effects of duplicate IP addressing.

## 2. Tools Used

- Cisco Packet Tracer

## 3. Network Topology

- 2 Routers
- 1 Switch
- Both routers connected to the same switch.

![Network Topology](topology.png)

## 4. IP Address Configuration

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router 1 | GigabitEthernet | 10.1.1.1 | 255.255.255.0 |
| Router 2 | GigabitEthernet | 10.1.1.1 | 255.255.255.0 |

**Network Address:** 10.1.1.0/24

**Identified Issue:** Both router interfaces use the same IP address, creating a duplicate IP address conflict.

## 5. Connectivity Testing

## 5. Connectivity Testing

Two configurations were tested.

### Test 1: Duplicate IP Address Configuration

Both routers were assigned:

- IP address: 10.1.1.1
- Subnet mask: 255.255.255.0

A Simple PDU test was performed between the routers in Simulation Mode.

**Result:** The test packet failed and was observed to stop at Layer 2.

### Test 2: Corrected IP Address Configuration

The duplicate IP address was resolved by assigning unique addresses.

| Device | IP Address |
|---|---|
| Router 1 | 10.1.1.1 |
| Router 2 | 10.1.1.2 |

**Result:** A ping test from Router 1 to Router 2 succeeded.

### Conclusion

The experiment demonstrated the importance of assigning unique IP addresses to interfaces on the same LAN.

## 6. Skills Demonstrated

- Network topology design
- Router and switch connections
- IPv4 addressing
- Subnet masks
- IP address conflict identification
- Packet Tracer Simulation Mode
- Basic network troubleshooting

## 7. Project Outcome

Demonstrated how assigning the same IPv4 address to two router interfaces on the same LAN can create an addressing conflict and interfere with communication.

## 8. Proposed Resolution

Assign each router interface a unique IP address within the same subnet.

For example:

- Router 1: 10.1.1.1
- Router 2: 10.1.1.2
- Subnet Mask: 255.255.255.0



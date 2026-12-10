# My-Networking-Projects
Here i have uploaded my project

# Dynamic Routing (RIP) and Access Control List (ACL) Network Topology

A Cisco Packet Tracer network lab demonstrating **Routing Information Protocol (RIP)** for inter-subnet reachability and an **Access Control List (ACL)** to restrict traffic to a specific target host while allowing normal communication across the rest of the network.

> **Packet Tracer File:** `rip new + acl.pkt` (Cisco Packet Tracer 8.2.2)

---

## Project Overview

This lab implements dynamic routing using **RIP** across multiple IPv4 subnets (`192.168.1.0` through `192.168.7.0`) connected via routers and switches, paired with an **ACL** policy blocking access from a host on `192.168.6.0` (`192.168.6.2`) while permitting communication to other hosts.

### Key Objectives
- Configure multi-router and multi-switch IPv4 subnets with **RIP** dynamic routing.
- Verify end-to-end reachability between subnets using `ping`.
- Enforce traffic filtering with an **ACL** targeting `192.168.6.2` on subnet `192.168.6.0`.
- Confirm via CLI testing that restricted packets time out/drop while allowed hosts respond normally.

---

## Network Topology & Subnets Observed

- **Routers:** Cisco ISR 4331 (`Router1`) and ISR 331 (`Router0`, `Router2`)
- **Switches:** Cisco 2960-24TT (`Switch0`, `Switch1`, `Switch2`, and additional access switches)
- **End Devices:** Multiple PC endpoints (`PC0`–`PC11` / lab hosts) grouped across color-coded LAN segments
- **Subnets / IP Addresses Visible in Lab & Tests:**
  - `192.168.1.0`
  - `192.168.2.0`
  - `192.168.3.0`
  - `192.168.4.0` (tested host `192.168.4.2`)
  - `192.168.5.0`
  - `192.168.6.0` (tested hosts `192.168.6.2`, `192.168.6.3`, `192.168.6.4`)
  - `192.168.7.0`

---

## Screenshots & Verification

### 1. Full Network Topology & Subnet Layout
Shows the complete Packet Tracer workspace (`rip new + acl.pkt`), interconnected routers, switches, PC groups, and subnet labels.

![Full Network Topology](screenshots/topology.png)

---

### 2. End-to-End Routing Verification (`ping 192.168.4.2`)
From **PC5** (`Command Prompt`), pinging `192.168.4.2` succeeds with **4/4 packets received (0% loss)** and ~1 ms latency, confirming RIP route propagation across subnets.

![Successful Ping Verification](screenshots/ping-success.png)

---

### 3. ACL Filtering & Reachability Test (from `PC2`)
From **PC2** (`Command Prompt`), testing hosts on `192.168.6.0`:
- `ping 192.168.6.3` → **3/4 received (25% loss)** after initial ARP/path resolution.
- `ping 192.168.6.4` → **3/4 received (25% loss)** after initial resolution.
- `ping 192.168.6.2` → **4/4 Request timed out (100% loss)**, demonstrating the ACL block against `192.168.6.2`.

![ACL Restriction Verification](screenshots/acl-verification.png)

---

## How to Open & Test This Lab

1. Install **Cisco Packet Tracer** (tested with version `8.2.2`).
2. Open `rip new + acl.pkt` in **Logical** mode.
3. Open any PC's **Desktop → Command Prompt** to run `ping` or `tracert` tests against target IPs, or inspect router configurations in **CLI** mode (`show ip route`, `show access-lists`, `show running-config`).

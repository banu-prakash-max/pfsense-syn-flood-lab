# pfSense Firewall Home Lab: Network Segmentation & TCP SYN Flood Mitigation

**Author:** Ganta Banu Prakash  
**Date:** December 29, 2026  
**Environment:** Oracle VirtualBox (Isolated Lab)

---

## 1. Objective
Design and deploy a segmented virtual network using **pfSense Community Edition (CE 2.7.2-RELEASE)** as a dedicated firewall, configure stateful WAN/LAN rules, simulate a **TCP SYN flood attack** using `hping3` from Kali Linux, inspect traffic via firewall logs and packet capture, and mitigate the flood with a prioritized **Reject** rule.

---

## 2. Lab Architecture & IP Addressing
```mermaid
flowchart LR
    subgraph Host["Host Machine (Windows)<br/>Wi-Fi: 10.25.35.80/24"]
    end

    subgraph External["External / Bridged Network (10.25.35.0/24)"]
        Kali["Kali Linux (Attacker)<br/>eth0: 10.25.35.158/24<br/>Bridged Adapter"]
    end

    subgraph Firewall["pfSense CE 2.7.2-RELEASE"]
        WAN["WAN (em0)<br/>10.25.35.31/24<br/>Bridged Adapter"]
        Rules{"WAN Firewall Rules<br/>1. Reject TCP from Kali (Top Priority)<br/>2. Pass ICMP from Kali<br/>3. Pass TCP from Local Subnet"}
        LAN["LAN (em1)<br/>192.168.1.1/24<br/>Internal Network (intnet)"]
        WAN --> Rules --> LAN
    end

    subgraph Internal["Isolated Internal LAN (192.168.1.0/24)"]
        Ubuntu["Ubuntu OS (Protected Client)<br/>192.168.1.100/24 (DHCP)<br/>Internal Network (intnet)"]
    end

    Kali -- "hping3 -S --flood -p 80" --> WAN
    Rules -. "TCP RST (Rejected & Logged)" .-> Kali
    LAN <-- "DHCP / Web GUI / Outbound" --> Ubuntu
    Host -. "Lab Management" .-> Firewall
```
```mermaid
flowchart TD
    A["Install Oracle VirtualBox"] --> B["Create pfSense CE 2.7.2 VM"]
    B --> B1["Adapter 1: Bridged (Wi-Fi) → WAN (em0)"]
    B --> B2["Adapter 2: Internal Network (intnet) → LAN (em1)"]
    
    A --> C["Create Ubuntu OS VM"]
    C --> C1["Adapter 1: Internal Network (intnet)"]
    
    A --> D["Create Kali Linux VM"]
    D --> D1["Adapter 1: Bridged (Wi-Fi)"]
    
    B1 & B2 --> E["Install pfSense (Auto UFS) & Verify IPs<br/>WAN: 10.25.35.31 | LAN: 192.168.1.1"]
    C1 --> F["Ubuntu gets DHCP IP (192.168.1.100)<br/>Verify internet & install Wireshark"]
    D1 --> G["Verify Kali IP (10.25.35.158)"]
    
    E & F & G --> H["Configure Baseline WAN Pass Rules<br/>(TCP Web GUI & ICMP Ping)"]
    H --> I["Simulate TCP SYN Flood with hping3"]
    I --> J["Add Top-Priority WAN Reject Rule<br/>Verify via Logs & Packet Capture"]
```
| Virtual Machine | Role | Network Adapter Mode | IP Address / Subnet |
| :--- | :--- | :--- | :--- |
| **pfSense CE (WAN)** | External / Firewall Edge | Bridged Adapter (Wi-Fi) | `10.25.35.31/24` |
| **pfSense CE (LAN)** | Internal Gateway / DHCP | Internal Network (`intnet`) | `192.168.1.1/24` |
| **Ubuntu OS** | Protected Internal Client | Internal Network (`intnet`) | `192.168.1.100/24` (DHCP) |
| **Kali Linux** | Attacking / Testing Machine | Bridged Adapter (Wi-Fi) | `10.25.35.158/24` |
| **Host Machine** | Lab Management (Windows) | Wi-Fi | `10.25.35.80/24` |

> **Traffic Flow:** `Kali Linux (10.25.35.158)` targets `pfSense WAN (10.25.35.31)`, while `Ubuntu OS (192.168.1.100)` stays isolated behind `pfSense LAN (192.168.1.1)`.

---

## 3. Implementation Summary

### Phase 1: Installation & Network Verification
- Installed **pfSense CE 2.7.2-RELEASE (amd64)** with Adapter 1 as Bridged (`WAN`, `em0`) and Adapter 2 as Internal Network (`LAN`, `em1`).
- Verified DHCP assignment (`192.168.1.100`), outbound internet, and DNS resolution from **Ubuntu OS**.
- Installed **Wireshark** on Ubuntu for LAN-side visibility.

### Phase 2: Baseline WAN Firewall Rules
- Added a **WAN Pass** rule for IPv4 TCP (`10.25.35.0/24` → `10.25.35.31`) for Web GUI access.
- Added a **WAN Pass** rule for IPv4 ICMP (`10.25.35.158` → `10.25.35.31/24`) and verified connectivity (`ping -c 4 10.25.35.31`, 0% packet loss).

### Phase 3: TCP SYN Flood Simulation
Simulated a brief TCP SYN flood against pfSense WAN port `80` from Kali Linux (stopped with `Ctrl+C` after 2–3 seconds):

```bash
sudo hping3 -S --flood -p 80 10.25.35.31
```

- pfSense recorded the incoming TCP spike on the WAN interface while **Ubuntu (`192.168.1.100`)** remained isolated behind the LAN interface.

### Phase 4: Mitigation (Top-Priority Reject Rule)
Placed a **Reject** rule in **Firewall → Rules → WAN** above all existing `Pass` rules:

| Field | Value |
| :--- | :--- |
| **Action** | `Reject` (returns `TCP RST` packets to sender) |
| **Interface** | `WAN` |
| **Address Family** | `IPv4` |
| **Protocol** | `TCP` |
| **Source** | `10.25.35.158` |
| **Destination** | `10.25.35.31` |
| **Logging** | Enabled |

Re-running the `hping3` command incremented the rule's traffic counter (`0/853 KiB`) and logged the rejected `TCP:S` entries.

---

## 4. Key Takeaways
- **Rule Ordering Matters:** Firewalls evaluate rules top-to-bottom and stop at the first match; mitigation rules must sit above broad `Pass` rules.
- **Block vs. Reject:** `Reject` sends `TCP RST` replies (useful for confirming active mitigation in packet captures), whereas `Block` silently drops traffic to save resources during large floods.
- **Defense-in-Depth Visibility:** Combining firewall logs with packet captures confirms both *which rule fired* and *what packets actually crossed the interface*.

---

## 5. Repository Contents
- **Full Lab Report:** [`pfSense1.pdf`](https://github.com/banu-prakash-max/pfsense-syn-flood-lab/blob/main/pfSense1.pdf)
- **Verification Evidence:** [`Screenshots/`](https://github.com/banu-prakash-max/pfsense-syn-flood-lab/tree/main/Screenshots) folder (pfSense console IP mapping, WAN firewall rules, firewall logs, and WAN packet capture)

# pfSense Firewall Home Lab: Network Segmentation & TCP SYN Flood Mitigation

**Author:** Ganta Banu Prakash  
**Date:** December 29, 2026  
**Environment:** Oracle VirtualBox (Isolated Lab)

---

## 1. Objective
Design and deploy a segmented virtual network using **pfSense Community Edition (CE 2.7.2-RELEASE)** as a dedicated firewall, configure stateful WAN/LAN rules, simulate a **TCP SYN flood attack** using `hping3` from Kali Linux, inspect traffic via firewall logs and packet capture, and mitigate the flood with a prioritized **Reject** rule.

---

## 2. Lab Architecture & IP Addressing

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

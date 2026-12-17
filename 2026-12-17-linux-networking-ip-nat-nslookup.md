# Linux Networking: Intro to Networks, IPv4/IPv6, NAT & `nslookup` 

**Date:** 2026-12-17

**Category:** Linux / Networking & System Administration
**Tags:** #Linux #Networking #IPv4 #IPv6 #NAT #DNS #nslookup #SysAdmin

Today I learned the fundamentals of computer networking, how devices communicate using IP addresses and packets, the differences between IPv4 and IPv6, how NAT keeps IPv4 alive, and how to look up IPv4/IPv6 addresses for any domain using `nslookup`.

---

## Introduction to Networking
A **network** is a group of computers and computing devices connected together through communication channels, such as cables (Ethernet/fiber) or wireless media (Wi-Fi/cellular). Connected devices can be in the same room or spread across the globe, and they are often referred to as **nodes**.

**Why Networks Are Used:**
*   Allow connected devices to **communicate** with each other.
*   Enable multiple users to **share hardware devices** over the network (such as music/video servers, printers, and scanners).
*   **Share and manage information** (like databases and file systems) across computers easily.

Most organizations maintain both an **internal network (LAN)** and an **Internet connection** to communicate with machines outside the organization. The **Internet** is the largest network in the world—often called **"the network of networks."**

---

## IP Addresses & Packets
Every device attached to a network must have at least one unique network address identifier known as an **IP (Internet Protocol) address** (for example, two servers communicating across a network with addresses `172.20.161.0` and `157.28.162.2`). This address is essential for routing information to the right destination.

**How Data Travels (Packets):**
*   Information isn't sent as one giant blob; it is broken into streams of small **packets**.
*   Each packet contains two main parts:
    1.  **Data Buffer (Payload):** A small piece of the actual information being sent.
    2.  **Headers:** Metadata containing the **source IP**, **destination IP**, and **sequence number** (so the receiving machine knows how to reassemble the packets in the right order).
*   Networking protocols and software are complex because they must seamlessly connect diverse hardware and operating systems while still maintaining backward compatibility with very old standards.

---

## IPv4 vs. IPv6
There are two versions of the Internet Protocol in use today: **IPv4** (older, still the most widely used) and **IPv6** (newer, built to overcome IPv4's address shortage).

| Feature | IPv4 (Version 4) | IPv6 (Version 6) |
| :--- | :--- | :--- |
| **Address Length** | **32-bit** | **128-bit** |
| **Total Unique Addresses** | **~4.3 billion** ($2^{32}$) | **~3.4 × 10³⁸** ($2^{128}$) |
| **Notation / Format** | Dotted decimal (4 octets, `0–255`) | Colon-separated hexadecimal (8 groups) |
| **Example Address** | `173.255.236.65` | `2600:3c03::f03c:93ff:febd:80f5` |
| **Status** | Exhausted (many addresses are reserved/unused), kept alive by NAT | Massive capacity for future growth, but slow migration due to complexity |

**Why Hasn't Everyone Switched to IPv6 Yet?**
*   IPv4 is inadequate for the massive explosion of modern connected devices (phones, laptops, IoT, cloud VMs).
*   However, migrating to IPv6 is complex because **IPv4 and IPv6 do not always interoperate cleanly**. Upgrading legacy equipment, software, and routing infrastructure requires significant effort, so IPv4 remains dominant in day-to-day administration.

---

## Network Address Translation (NAT) 
One major reason IPv4 has not disappeared is **NAT (Network Address Translation)**. NAT allows **one single public IP address** to be shared among **many locally connected devices**, each having its own unique private IP address that is only visible inside the local network.

### How NAT Works in a Home or Office Network
Your Internet Service Provider (ISP) assigns your router **one externally visible (public) IP address**, while your router assigns each local device an **internal (private) IP address** invisible to the outside world:

```text
[ ISP / Internet ]
        │
   82.10.250.19   <── Public IP (Visible to the Internet)
   ┌──────────┐
   │  Router  │   (Performs NAT)
   └──────────┘
   192.168.0.1    <── Private Gateway IP (Local Network)
        │
        ├── 192.168.0.10   (Game Console / Media Device)
        ├── 192.168.0.11   (Network Printer)
        ├── 192.168.0.100  (Smartphone via Wi-Fi)
        ├── 192.168.0.101  (Laptop via Wi-Fi)
        ├── 192.168.0.102  (Desktop PC 1)
        └── 192.168.0.104  (Desktop PC 2)
```

> 💡 **SysAdmin Bonus: Private IPv4 Ranges (RFC 1918)**
> Whenever you see an IP in one of these three ranges, you immediately know it is a **private/local** address behind NAT (not directly routable on the public Internet):
> *   `10.0.0.0` – `10.255.255.255` (Common in enterprise & AWS VPCs)
> *   `172.16.0.0` – `172.31.255.255` (Common in Docker & mid-size networks)
> *   `192.168.0.0` – `192.168.255.255` (Standard for home routers)

---

## Looking Up IP Addresses with `nslookup` 
**`nslookup`** (Name Server Lookup) is a command-line tool used to query DNS (Domain Name System) servers to find the **IPv4 (`A` record)** and **IPv6 (`AAAA` record)** addresses associated with a domain name—or to perform reverse lookups.

### Example: Querying `lwn.net` (Seeing Both IPv4 and IPv6)
```bash
$ nslookup lwn.net
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   lwn.net
Address: 173.255.236.65
Name:   lwn.net
Address: 2600:3c03::f03c:93ff:febd:80f5
```

**Breaking Down the Output:**
*   **`Server: 127.0.0.53` / `Address: 127.0.0.53#53`**: The local DNS resolver (`systemd-resolved` on Ubuntu) listening on port **`53`** that answered your query.
*   **`Non-authoritative answer`**: Means the answer came from a **cached** DNS record rather than directly from `lwn.net`'s primary authoritative nameserver (totally normal!).
*   **`173.255.236.65`**: The **IPv4** address for `lwn.net`.
*   **`2600:3c03::f03c:93ff:febd:80f5`**: The **IPv6** address for `lwn.net`.

### More Practical `nslookup` Commands
```bash
# 1. Query a specific DNS server (e.g., Google DNS 8.8.8.8)
$ nslookup google.com 8.8.8.8

# 2. Reverse DNS lookup (find the domain name for an IP address)
$ nslookup 8.8.8.8

# 3. Look up only Mail Exchange (MX) records for a domain
$ nslookup -type=MX gmail.com

# 4. Look up only IPv6 (AAAA) records
$ nslookup -type=AAAA lwn.net
```

> 🛡️ **SysAdmin Pro-Tips:**
> *   To check **your own machine's** local IPv4/IPv6 addresses in Linux, run **`ip a`** (or `ip addr show`).
> *   For even more detailed DNS troubleshooting, SysAdmins also use **`dig lwn.net`** or **`host lwn.net`**.

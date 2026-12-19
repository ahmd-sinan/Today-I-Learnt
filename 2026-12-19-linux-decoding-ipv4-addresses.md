# Linux Networking: Decoding IPv4 Addresses & Network Classes 

**Date:** 2026-12-19

**Category:** Linux / Networking & System Administration
**Tags:** #Linux #Networking #IPv4 #Binary #Subnetting #CIDR #SysAdmin

Today I learned how a 32-bit IPv4 address is structured into four 8-bit octets, how it splits into a Network ID and Host ID, and how traditional IPv4 address classes (A, B, C, D, and E) work at the binary level.

---

## Anatomy of an IPv4 Address (Octets & Bits)
A **32-bit IPv4 address** is divided into four **8-bit** sections called **octets** separated by dots.

*   **Note:** *Octet* is just another word for **byte** (8 bits).
*   Because each octet is 8 bits, its decimal value can range from **`0`** (`00000000`) to **`255`** (`11111111`).

**Example Breakdown (`172.16.31.46`):**
```text
IP address →       172   .    16    .    31    .    46
Bit format →    10101100 . 00010000 . 00011111 . 00101110
                (Octet 1)  (Octet 2)  (Octet 3)  (Octet 4)
```

---

## The Five IPv4 Address Classes (A, B, C, D, E)
IPv4 network addresses are historically divided into five classes:
*   **Classes A, B, and C** are split into two parts:
    *   **Network ID (Net ID):** Identifies *which network* the device belongs to (like a street name).
    *   **Host ID:** Identifies the *specific device (host)* on that network (like a house number).
*   **Class D (`224.0.0.0 – 239.255.255.255`):** Used for **multicast** applications (broadcasting data to multiple computers simultaneously, such as video streaming or routing protocols).
*   **Class E (`240.0.0.0 – 255.255.255.255`):** **Reserved** for future/experimental use.

### Visual Structure of Octets by Class
| Class | Octet 1 | Octet 2 | Octet 3 | Octet 4 |
| :--- | :--- | :--- | :--- | :--- |
| **Class A** | **Network ID** | Host ID | Host ID | Host ID |
| **Class B** | **Network ID** | **Network ID** | Host ID | Host ID |
| **Class C** | **Network ID** | **Network ID** | **Network ID** | Host ID |
| **Class D** | *Multicast addresses* | *Multicast addresses* | *Multicast addresses* | *Multicast addresses* |
| **Class E** | *Reserved for future use* | *Reserved for future use* | *Reserved for future use* | *Reserved for future use* |

---

## Class A Network Addresses
*   **Structure:** Uses the **1st octet** as the **Net ID** and the remaining **3 octets** as the **Host ID**.
*   **Leading Bit:** The first bit of Octet 1 is always fixed to **`0`**, leaving **7 bits** for unique network numbers.
*   **Max Networks:** **126** Class A networks ($2^7 - 2$, because `0000000` / `0.x.x.x` and `1111111` / `127.x.x.x` are reserved).
*   **Max Hosts per Network:** Up to **16.7 million** ($2^{24}$) unique hosts per network.
*   **Address Range:** `1.0.0.0` to `127.255.255.255` *(First octet: `1 – 126` usable; `127` is reserved for loopback, e.g., `127.0.0.1`)*.
*   **Use Case:** Designed in the early Internet when there were very few organizations, each needing massive numbers of hosts.

### Class A Example: `10.233.45.23`
```text
Decimal  →       10     .    233     .     45     .     23
Binary   →   [0]0001010 . 11101001   . 00101101   . 00010111
              └─Octet 1─┘ └──Octet 2─┘ └──Octet 3─┘ └──Octet 4─┘
             |← Net ID →| ←────────────── Host ID ─────────────→
```

---

## Class B Network Addresses
*   **Structure:** Uses the **first 2 octets** as the **Net ID** and the **last 2 octets** as the **Host ID**.
*   **Leading Bits:** The first two bits of Octet 1 are always fixed to binary **`10`**, leaving **14 bits** for network numbers.
*   **Max Networks:** **16,384** ($2^{14}$) Class B networks.
*   **Max Hosts per Network:** Up to **65,536** ($2^{16}$) unique hosts per network.
*   **Address Range:** `128.0.0.0` to `191.255.255.255` *(First octet: `128 – 191`)*.
*   **Use Case:** Created for medium-to-large organizations (universities, corporations) as the Internet outgrew Class A.

### Class B Example: `135.201.18.1`
```text
Decimal  →      135     .    201     .     18     .      1
Binary   →  [10]000111  . 11001001   . 00010010   . 00000001
             └─Octet 1──┘ └──Octet 2─┘ └──Octet 3─┘ └──Octet 4─┘
            |←─────── Net ID ───────→| ←─────── Host ID ───────→
```

---

## Class C Network Addresses
*   **Structure:** Uses the **first 3 octets** as the **Net ID** and the **last octet** as the **Host ID**.
*   **Leading Bits:** The first three bits of Octet 1 are always fixed to binary **`110`**, leaving **21 bits** for network numbers.
*   **Max Networks:** Almost **2.1 million** ($2^{21} = 2,097,152$) Class C networks.
*   **Max Hosts per Network:** Up to **256** ($2^8$) unique hosts per network.
*   **Address Range:** `192.0.0.0` to `223.255.255.255` *(First octet: `192 – 223`)*.
*   **Use Case:** Most common for small networks (home LANs, small offices) that don't need many hosts.

### Class C Example: `192.33.84.156`
```text
Decimal  →      192     .     33     .     84     .    156
Binary   →  [110]00000  . 00100001   . 01010100   . 10011100
             └──Octet 1─┘ └──Octet 2─┘ └──Octet 3─┘ └──Octet 4─┘
            |←───────────── Net ID ──────────────→| ← Host ID →
```

---

## Quick Reference: Classes A, B & C Side-by-Side
| Class | Leading Bits | 1st Octet Range | Default Subnet Mask | CIDR | Max Networks | Max Hosts / Network |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Class A** | `0` | `1 – 126` *(127 loopback)* | `255.0.0.0` | `/8` | 126 | ~16.7 million ($2^{24}$) |
| **Class B** | `10` | `128 – 191` | `255.255.0.0` | `/16` | 16,384 | 65,536 ($2^{16}$) |
| **Class C** | `110` | `192 – 223` | `255.255.255.0` | `/24` | ~2.1 million | 256 ($2^8$) |

---

## SysAdmin Pro-Tips ⚡
*   **Usable Hosts (`-2` Rule):** In real-world networking, two host addresses in every network are always reserved: the **very first address** (all `0`s = Network Address) and the **very last address** (all `1`s = Broadcast Address). So a Class C network has `256` total addresses, but **`254` usable host IPs**.
*   **Quick Binary-to-Decimal Bit Weights:** Each of the 8 bits in an octet has a fixed place value from left to right:
    ```text
    Bit Position:  128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
    Example (46):   0  |  0 |  1 |  0 | 1 | 1 | 1 | 0   →  32 + 8 + 4 + 2 = 46
    ```
*   **Modern Networking (CIDR):** Strict Class A/B/C boundaries wasted huge blocks of IP addresses. Today, modern routers and cloud platforms (like AWS VPCs) use **CIDR (Classless Inter-Domain Routing)**—such as `/24`, `/20`, or `/28`—to slice networks to any exact size needed.

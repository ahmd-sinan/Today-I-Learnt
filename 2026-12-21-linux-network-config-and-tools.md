# Linux Networking: Config Files, Interfaces, Routing & Diagnostic Tools 

**Date:** 2026-12-21

**Category:** Linux / Networking & System Administration
**Tags:** #Linux #Networking #ip #ifconfig #ping #route #traceroute #nmtui #nmcli #SysAdmin

Today I learned where Linux stores network configuration files across distributions, how to manage network interfaces with `ip` and `ifconfig`, how to test connectivity and inspect routing tables (`ping`, `route`, `traceroute`), and how to use advanced diagnostic tools like `ethtool`, `netstat`, `nmap`, `tcpdump`, `iptraf`, `mtr`, and `dig`.

---

## Network Configuration Files & NetworkManager
Network configuration files are essential for ensuring network interfaces function correctly. They live inside the **`/etc`** directory tree, though the exact file paths have historically varied by Linux distribution:
*   **Debian / Ubuntu family:** `/etc/network/`
*   **Red Hat (RHEL, Fedora, CentOS) & SUSE family:** `/etc/sysconfig/network`

### Modern Configuration: NetworkManager (`nmtui` & `nmcli`)
Rather than manually juggling different `/etc` config files across distributions, modern Linux systems emphasize **NetworkManager**.
*   **Graphical NetworkManager:** Varies slightly across desktop environments (GNOME, KDE, etc.), and is great if you're comfortable with GUIs.
*   **`nmtui` (Text User Interface):** A clean, keyboard-driven terminal menu that looks virtually identical across all Linux distributions. Running `nmtui` gives you options to:
    *   *Edit a connection*
    *   *Activate a connection*
    *   *Set system hostname*
*   **`nmcli` (Command Line Interface):** A fast, scriptable CLI tool for managing NetworkManager on headless servers.

```bash
# Launch the interactive NetworkManager TUI menu
$ nmtui

# Quick nmcli examples
$ nmcli device status                  # Show status of all network interfaces
$ nmcli connection show                # List all saved network connections
```

> 📝 **Note on Ubuntu & `netplan`:**
> Recent Ubuntu distributions include **`netplan`** turned on by default (using YAML files in `/etc/netplan/`), which can supplant or act as a frontend to NetworkManager. Since other major distributions haven't adopted it—and it can be disabled if preferred—`NetworkManager` (`nmtui`/`nmcli`) remains the most portable standard across Linux.

---

## Network Interfaces (`ip` vs. `ifconfig`)
A **network interface** is a connection channel between a device and a network. It can be physical (a **NIC** — Network Interface Card) or virtual/software-based (like `lo` or VM bridges). A system can run multiple interfaces at once, and individual interfaces can be brought **up** (activated) or **down** (deactivated) at any time.

### `ip` vs. `ifconfig`
*   **`ip` (Modern Standard):** Newer, far more powerful, and pre-installed on all modern Linux systems (part of `iproute2`), though its output is denser to the human eye.
*   **`ifconfig` (Legacy):** Older utility belonging to the **`net-tools`** package. Many modern distributions do not install `net-tools` by default, so you may have to install it manually (`sudo apt install net-tools`).
*   *Path Note:* On some distributions, you may need `sudo` or the full path (`/sbin/ifconfig`, `/sbin/ip`) to run these utilities.

### Side-by-Side Comparison: `ifconfig` vs. `ip addr show`
```bash
# Legacy ifconfig output for a single interface
$ ifconfig enp4s0
enp4s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.200  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::7e10:c9ff:fe47:4a27  prefixlen 64  scopeid 0x20<link>
        ether 7c:10:c9:47:4a:27  txqueuelen 1000  (Ethernet)
        RX packets 865696  bytes 792073310 (755.3 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 2267693  bytes 3034266206 (2.8 GiB)
        TX errors 0  dropped 0  overruns 0  carrier 0  collisions 0
        device memory 0xa1e00000-a1efffff

# Modern ip output for the exact same interface
$ ip addr show enp4s0
5: enp4s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 7c:10:c9:47:4a:27 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.200/24 brd 192.168.1.255 scope global noprefixroute enp4s0
       valid_lft forever preferred_lft forever
    inet6 fe80::7e10:c9ff:fe47:4a27/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

---

## The `ip` Utility
`ip` is the Swiss Army knife of modern Linux networking, replacing older tools like `ifconfig` and `route`.

```bash
# View IP addresses for all interfaces (shorthand: ip a)
$ /sbin/ip addr show

# View the kernel routing table (shorthand: ip r)
$ /sbin/ip route show

# Bring a network interface DOWN or UP
$ sudo ip link set enp4s0 down
$ sudo ip link set enp4s0 up
```

**Sample `ip addr show` Output (Multiple Interfaces):**
A typical Linux workstation or VM host may show many interfaces at once:
*   **`lo`**: Loopback (`127.0.0.1/8`, `::1/128`)
*   **`enp4s0` / `enp5s0`**: Wired Ethernet adapters (`state UP` or `NO-CARRIER` / `state DOWN`)
*   **`wlp6s0`**: Wireless (Wi-Fi) adapter (`192.168.1.212/24`, `dynamic` via DHCP)
*   **`vmnet1` / `vmnet8`**: Virtual machine network adapters

---

## Testing Connectivity (`ping`) 
`ping` checks whether a remote machine on the network is online, reachable, and able to send and receive packets.

```bash
$ ping <hostname_or_IP>
```
*   Because `ping` runs forever by default on Linux (which can create unnecessary network load), always stop it with **`CTRL-C`** or limit the packet count with **`-c <count>`**.
*   *Note:* Some servers and firewalls are configured to silently drop/ignore ping (ICMP) requests even when they are online.

### Example: Sending 10 Packets (`ping -c 10`)
```bash
$ ping -c 10 training.linuxfoundation.org
PING training.linuxfoundation.org (151.101.122.132) 56(84) bytes of data.
64 bytes from 151.101.122.132 (151.101.122.132): icmp_seq=1 ttl=50 time=127 ms
64 bytes from 151.101.122.132 (151.101.122.132): icmp_seq=2 ttl=50 time=125 ms
...
64 bytes from 151.101.122.132 (151.101.122.132): icmp_seq=10 ttl=50 time=123 ms

--- training.linuxfoundation.org ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9012ms
rtt min/avg/max/mdev = 122.727/127.206/155.003/9.328 ms
```
*(Key metrics: **`0% packet loss`** confirms a healthy connection, and **`rtt`** shows the minimum/average/maximum round-trip time in milliseconds).*

---

## Managing Routing Tables (`route` & `ip route`) 
Data moves from source to destination by hopping through a series of routers across networks. Linux servers maintain a **routing table** (forwarding table) that maps final destination networks to their **next-hop** gateway addresses.

### Routing Commands Comparison
| Task | Legacy (`route`) | Modern (`ip route`) |
| :--- | :--- | :--- |
| **Show current routing table** | `$ route -n` | `$ ip route` |
| **Add static route** | `$ route add -net address` | `$ ip route add` |
| **Delete static route** | `$ route del -net address` | `$ ip route del` |

### Sample Output: `route -n` vs. `ip route`
```bash
$ route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    100    0        0 ens33
169.254.0.0     0.0.0.0         255.255.0.0     U     1000   0        0 ens33
192.168.1.0     0.0.0.0         255.255.255.0   U     100    0        0 ens33
192.168.122.0   0.0.0.0         255.255.255.0   U     0      0        0 virbr0

$ ip route
default via 192.168.1.1 dev ens33  proto static  metric 100
169.254.0.0/16 dev ens33  scope link  metric 1000
192.168.1.0/24 dev ens33  proto kernel  scope link  src 192.168.1.24  metric 100
192.168.122.0/24 dev virbr0  proto kernel  scope link  src 192.168.122.1 linkdown
```
*(In `route -n`, `-n` prints numeric IPs without slow DNS lookups; `UG` means the route is **U**p and uses a **G**ateway).*

---

## Tracing Packet Paths (`traceroute`)
`traceroute` maps the exact hop-by-hop path a packet takes from your machine to a destination host, showing the latency (in `ms`) at each router along the way. This makes it invaluable for isolating exactly **which hop** is causing network delays or dropped connections.

```bash
$ traceroute [www.google.com](https://www.google.com)
traceroute to [www.google.com](https://www.google.com) (142.250.191.132), 30 hops max, 60 byte packets
 1  router (192.168.1.1)  0.298 ms  0.373 ms  0.465 ms
 2  * * *
 3  lag-62-10.dtr02ftbgwi.netops.charter.com (96.34.31.212)  18.021 ms  18.057 ms  17.333 ms
 ...
10  * * *
11  142.251.231.246 (142.251.231.246)  33.279 ms  ...
12  108.170.244.2 (108.170.244.2)  34.127 ms  ...
13  ord38s29-in-f4.1e100.net (142.250.191.132)  35.149 ms  31.908 ms  32.496 ms
```

> 💡 **What Do `* * *` Hops Mean?**
> Seeing `* * *` on a middle hop (like hop 2 or 10 above) does **not** necessarily mean the network is broken! Many ISP routers are configured to silently drop `traceroute` probe packets while still forwarding your traffic normally to the next hop.

---

## More Essential Networking Tools 
These specialized utilities are widely used by SysAdmins for deep network monitoring, port scanning, packet capture, and DNS debugging:

| Networking Tool | Description | Practical Example |
| :--- | :--- | :--- |
| **`ethtool`** | Queries physical network interfaces and can set hardware parameters such as link speed and duplex mode. | `sudo ethtool enp4s0` |
| **`netstat`** | Displays all active network connections, listening ports, and routing tables; useful for performance monitoring and troubleshooting. *(Modern replacement: `ss -tulnp`)* | `netstat -tulnp` |
| **`nmap`** | Scans open ports and services on a network; essential for security auditing and analysis. | `nmap 192.168.1.1` |
| **`tcpdump`** | Captures and dumps raw live network packets directly in the terminal for deep traffic analysis. | `sudo tcpdump -i enp4s0 port 80` |
| **`iptraf`** | Monitors real-time network traffic and bandwidth statistics in an interactive text-mode interface. | `sudo iptraf-ng` |
| **`mtr`** | Combines the functionality of **`ping`** and **`traceroute`** into a single continuously updated live display. | `mtr google.com` |
| **`dig`** | Tests and debugs DNS resolution in detail; a powerful modern replacement for `host` and `nslookup`. | `dig linuxfoundation.org` |

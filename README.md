<div align="center">

# 🏷️ Named ACL Lab

**An extended access list with a name, five numbered rules, and a different result for every PC.**

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.0-orange)
![Security](https://img.shields.io/badge/Security-Named%20ACL-red)
![Level](https://img.shields.io/badge/Level-CCNA-blue)

![Named ACL topology](images/topology.svg)

</div>

## 📑 Contents

- [Overview](#-overview)
- [Addressing](#-addressing)
- [The Access List](#-the-access-list)
- [Configuration](#-configuration)
- [How the List Is Read](#-how-the-list-is-read)
- [Run the Lab](#-run-the-lab)
- [Repository Structure](#-repository-structure)

## 🔎 Overview

Access lists can be numbered, like `102`, or **named**. A named ACL is easier to read, and each line can be inserted, replaced or removed on its own. In this Cisco Packet Tracer lab, three PCs in 192.168.1.0/24 reach **Server0** on 192.168.2.100 through **Router0**. The extended ACL called **BLOCK** is applied inbound on the LAN interface and mixes network-wide rules with rules for single hosts.

| Routers | Switches | PCs | Servers | ACLs |
|:---:|:---:|:---:|:---:|:---:|
| 1 (Cisco 2911) | 1 (Catalyst 2960-24TT) | 3 | 1 | 1 named, extended |

## 🌐 Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Router0 | Gi0/0 | 192.168.1.1 | 255.255.255.0 | n/a |
| Router0 | Gi0/1 | 192.168.2.1 | 255.255.255.0 | n/a |
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | 192.168.1.30 | 255.255.255.0 | 192.168.1.1 |
| Server0 | Fa0 | 192.168.2.100 | 255.255.255.0 | 192.168.2.1 |

The router has the hostname `R1` inside its configuration. The full link list is in [`docs/cabling.md`](docs/cabling.md).

## 📋 The Access List

| Line | Action | Match | Effect |
|:---:|:---:|---|---|
| 10 | deny | tcp, network 192.168.1.0/24, to Server0, port 80 (www) | No PC can open web pages on the server |
| 20 | permit | tcp, network 192.168.1.0/24, to Server0, port 443 | Secure web (https) is allowed |
| 30 | deny | tcp, host 192.168.1.20, to Server0, port 21 (ftp) | PC1 cannot use FTP on the server |
| 40 | deny | icmp, host 192.168.1.30, to Server0 | PC2 cannot ping the server |
| 50 | permit | ip any any | Everything else is allowed |

It is applied **inbound** on **Gi0/0**, the interface that faces the PCs.

## ⚙️ Configuration

```cisco
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ip access-group BLOCK in
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
!
ip access-list extended BLOCK
 deny tcp 192.168.1.0 0.0.0.255 host 192.168.2.100 eq www
 permit tcp 192.168.1.0 0.0.0.255 host 192.168.2.100 eq 443
 deny tcp host 192.168.1.20 host 192.168.2.100 eq ftp
 deny icmp host 192.168.1.30 host 192.168.2.100
 permit ip any any
```

| Part of the rule | Meaning |
|---|---|
| `ip access-list extended BLOCK` | Creates an extended ACL with the name BLOCK and opens its editing mode |
| `192.168.1.0 0.0.0.255` | A whole network: the wildcard mask marks the host bits |
| `host 192.168.1.20` | One single address |
| `eq www` / `eq 443` / `eq ftp` | The destination port, 80, 443 or 21 |
| `ip access-group BLOCK in` | Applies the list to packets entering Gi0/0 |

The full file is in [`configs/`](configs/).

## 🔍 How the List Is Read

![Access list rules and results](images/rules.svg)

The router checks the lines from top to bottom and stops at the first match. Line 10 catches web traffic from the whole LAN, so it sits before the more specific lines. Pings from PC0 and PC1 and FTP from PC0 and PC2 match nothing until line 50, which permits them.

## ▶️ Run the Lab

1. Install **Cisco Packet Tracer 9.0** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/Named-ACL.git
   ```
3. Open `Named-ACL.pkt` and wait for the link lights to turn green.
4. On each PC, open **Desktop > Command Prompt** and run:
   ```text
   C:\> ping 192.168.2.100
   ```
5. Then open **Desktop > Web Browser** and try `http://192.168.2.100` and `https://192.168.2.100`.
6. Follow the [verification guide](docs/verification.md), and see [troubleshooting](docs/troubleshooting.md) if the results differ.

## 📂 Repository Structure

```text
Named-ACL/
├── README.md
├── Named-ACL.pkt
├── configs/              # running-config of Router0 and Switch0
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   └── troubleshooting.md
└── images/
    ├── topology.svg
    └── rules.svg
```

## 👤 Author

**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)

# Small Company Network (Cisco Packet Tracer)

A small company network with three departments, separated by VLANs and connected through one router. Built as a hands-on lab during my first year of training as a Fachinformatiker.

![Network topology](screenshots/topology.png)

## Features

- VLANs for Accounting, Management and IT
- Inter-VLAN routing (router-on-a-stick, 802.1Q trunk)
- Central DHCP server with one pool per VLAN and DHCP relay (`ip helper-address`)
- DNS and an internal company website
- Extended ACL: Accounting can reach the server, but not the IT computers
- SSH version 2 for remote management, allowed only from the IT network
- Console and enable passwords, login banner

## Devices

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2901 | Routing between VLANs, ACL, DHCP relay |
| SW1 | Cisco 2960 | VLANs, access and trunk ports |
| SRV1 | Server-PT | DHCP, DNS, HTTP |
| 6 PCs | PC-PT | Two per department |

## Addressing

| VLAN | Name | Network | Gateway | DHCP range |
|---|---|---|---|---|
| 10 | Accounting | 192.168.10.0/24 | 192.168.10.1 | .100 - .149 |
| 20 | Management | 192.168.20.0/24 | 192.168.20.1 | .100 - .149 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | .100 - .149 |

Static addresses: SRV1 `192.168.30.10`, SW1 `192.168.30.2`

## Switch ports

| Port | Connected to | Mode |
|---|---|---|
| Fa0/1 - 2 | ACC-PC1, ACC-PC2 | Access, VLAN 10 |
| Fa0/3 - 4 | MGMT-PC1, MGMT-PC2 | Access, VLAN 20 |
| Fa0/5 - 6 | IT-PC1, IT-PC2 | Access, VLAN 30 |
| Fa0/7 | SRV1 | Access, VLAN 30 |
| G0/1 | R1 G0/0 | Trunk |

## Access rules

| From | To | Result |
|---|---|---|
| Accounting | SRV1 | Allowed |
| Accounting | IT computers | Blocked |
| Accounting | Management | Allowed |
| IT | R1 and SW1 by SSH | Allowed |
| Other networks | R1 and SW1 by SSH | Blocked |

The ACL is stateless. It also blocks replies from Accounting to IT, so a ping from an IT computer to Accounting fails.

## Tests

**ACL:** the IT computer answers before the ACL is applied and is blocked afterwards. The server stays reachable.

![Ping test](screenshots/acl-ping-test.png)

![ACL matches](screenshots/acl-matches.png)

**SSH:** refused from Accounting, allowed from IT.

![SSH refused](screenshots/ssh-refused-accounting.png)

![SSH allowed](screenshots/ssh-allowed-it.png)

**DHCP pools on SRV1**

![DHCP pools](screenshots/dhcp-pools.png)

**Company website:** `http://www.company.local`, opened from ACC-PC1

![Website](screenshots/website.png)

## How to open the lab

1. Install Cisco Packet Tracer.
2. Download and open `small-company-network.pkt`.
3. Log in with the lab credentials below.

| Access | User | Password |
|---|---|---|
| Console | - | `Lab-Console123` |
| Enable | - | `Lab-Admin123` |
| SSH | `admin` | `Lab-Admin123` |

These passwords exist only in this lab. Real passwords do not belong in a repository.

The commands for both devices are in [`configs/R1.txt`](configs/R1.txt) and [`configs/SW1.txt`](configs/SW1.txt).

## What I learned

- Why VLANs need a router to talk to each other
- How a trunk carries several VLANs over one cable
- Why DHCP requests need a relay to reach a server in another VLAN
- How ACL rules are read from top to bottom, and why their order matters
- How to replace Telnet with SSH and limit who can connect

## Possible next steps

- Separate VLAN for servers
- Second site connected with OSPF
- NAT for internet access
- Port security and disabling unused switch ports

## Kurzfassung auf Deutsch

Netzwerk einer kleinen Firma mit drei Abteilungen (Accounting, Management, IT) in eigenen VLANs. Ein Router verbindet die VLANs per Router-on-a-Stick. Ein Server stellt DHCP, DNS und eine interne Webseite bereit. Eine ACL verhindert, dass Accounting auf die IT-PCs zugreift. Router und Switch werden per SSH verwaltet, und das nur aus dem IT-Netz.

## Author

**Nour-Eddine Ait Lahcen**

[GitHub](https://github.com/naitlahcen) | [LinkedIn](https://www.linkedin.com/in/nour-eddine-ait-lahcen)

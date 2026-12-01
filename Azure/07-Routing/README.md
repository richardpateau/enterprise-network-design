# 07 - Dynamic Hybrid Routing (eBGP over IPsec VTI)

Design, implementation, and operational validation of dynamic route exchange between the on-premises Cisco ASA firewall and the Azure Virtual Network Gateway using External BGP (eBGP) over a route-based IPsec Virtual Tunnel Interface (VTI).

## Summary

To replace static route administration and support automated failover, dynamic routing was established across the Meridian hybrid network using **External BGP (eBGP)**. 

The site-to-site IPsec Virtual Tunnel Interface (`Tunnel100`) serves as the **secure Layer 3 transport/overlay**, while BGP operates as the **control plane** to dynamically advertise the on-premises enterprise subnets (`10.10.10.0/24` through `10.10.70.0/24`) to Azure, and simultaneously inject the Azure VNet prefix (`10.200.0.0/16`) into the Cisco ASA routing table.

![BGP Autonomous System Numbers](screenshots/bgp-visio.png)

---

## Autonomous Systems & Peering Architecture

Because the on-premises firewall and the Azure cloud belong to distinct administrative domains, an **External BGP (eBGP)** relationship is enforced.

| Parameter | On-Premises Firewall (`HQ-FW-1`) | Azure Virtual Network Gateway (`Microsoft-Azure-VGW`) |
| :--- | :--- | :--- |
| **BGP Autonomous System (ASN)** | **`65000`** (Private ASN) | **`65515`** (Azure Default Private ASN) |
| **BGP Router ID** | `172.31.254.1` (VTI Tunnel IP) | `10.200.255.30` (GatewaySubnet IP) |
| **BGP Peering IP** | `172.31.254.1` | `10.200.255.30` |
| **BGP Multihop Requirement** | **`ebgp-multihop 255`** | Native Azure multihop handling |
| **Transport Medium** | `Tunnel100` (`AZURE-VPN`) | `GatewaySubnet` (`10.200.255.0/27`) |
| **Session State** | **Established** (1 Prefix Received) | **Connected** (7 Prefixes Received) |

![BGP Autonomous System Numbers](screenshots/bgp-asn-numbers.png)

---

## The Bootstrap Host Route & eBGP Multihop

A critical design consideration in Azure route-based VPNs with BGP is that **Azure hosts its BGP speaker inside the `GatewaySubnet` (`10.200.255.30`), not as a direct peer on the point-to-point IPsec `/30` tunnel interface**.

### 1. Why eBGP Multihop is Mandatory
By default, eBGP requires peers to be directly connected at Layer 3 (TTL = 1). Because `10.200.255.30` is located across the Azure software-defined network, the ASA must configure:

```cisco
neighbor 10.200.255.30 ebgp-multihop 255
```

### 2. The Bootstrap Host Route
Before BGP can establish its TCP port 179 session, the ASA must know how to reach the Azure BGP speaker IP (`10.200.255.30`). A specific static host route is required on the ASA pointing over the VTI:

```cisco
route AZURE-VPN 10.200.255.30 255.255.255.255 172.31.254.2 1
```

Once this host route is installed, TCP 179 succeeds, the BGP peering establishes, and the full `/16` VNet prefix (`10.200.0.0/16`) is learned dynamically—allowing the previous manual static `/16` route to be decommissioned.

![ASA Host Route for Azure BGP Peer](screenshots/fw1-sh-route-10.200.255.30.png)

---

## 1. Cisco ASA BGP Configuration & Local Routing Table

### ASA BGP Daemon Configuration (`HQ-FW-1`)

The ASA originates the seven internal enterprise VLAN subnets and activates the neighbor relationship with the Azure gateway:

```cisco
router bgp 65000
 bgp log-neighbor-changes
 address-family ipv4 unicast
  neighbor 10.200.255.30 remote-as 65515
  neighbor 10.200.255.30 ebgp-multihop 255
  neighbor 10.200.255.30 activate
  network 10.10.10.0 mask 255.255.255.0
  network 10.10.20.0 mask 255.255.255.0
  network 10.10.30.0 mask 255.255.255.0
  network 10.10.40.0 mask 255.255.255.0
  network 10.10.50.0 mask 255.255.255.0
  network 10.10.60.0 mask 255.255.255.0
  network 10.10.70.0 mask 255.255.255.0
  no auto-summary
  no synchronization
 exit-address-family
```

![ASA BGP Running Configuration](screenshots/fw1-sh-run-router-bgp.png)

---

### BGP Summary & Neighbor Status

Verification via `show bgp summary` confirms the session has been continuously up for over 4 hours with 0 message queue drops:

```text
HQ-FW-1# sh bgp summary
BGP router identifier 172.31.254.1, local AS number 65000
BGP table version is 11, main routing table version 11
8 network entries using 1600 bytes of memory
8 path entries using 640 bytes of memory
2/2 BGP path/bestpath attribute entries using 416 bytes of memory
1 BGP AS-PATH entries using 24 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 2680 total bytes of memory
BGP activity 8/0 prefixes, 8/0 paths, scan interval 60 secs

Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.200.255.30   4 65515     281     222       11    0    0 04:02:38 1
```

![ASA Show BGP Summary](screenshots/fw1-sh-bgp-summary.png)

---

### ASA BGP Table (`show bgp`)

The BGP table displays all 7 local enterprise networks (Origin: IGP `i`, Weight: 32768) alongside the dynamically learned Azure VNet prefix:

```text
HQ-FW-1# sh bgp
BGP table version is 11, local router ID is 172.31.254.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale, m multipath
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 10.10.10.0/24    10.255.111.3            11         32768 i
*> 10.10.20.0/24    10.255.111.3            11         32768 i
*> 10.10.30.0/24    10.255.111.3            11         32768 i
*> 10.10.40.0/24    10.255.111.3            11         32768 i
*> 10.10.50.0/24    10.255.111.3            11         32768 i
*> 10.10.60.0/24    10.255.111.3            11         32768 i
*> 10.10.70.0/24    10.255.111.3            11         32768 i
*> 10.200.0.0/16    10.200.255.30                          0 65515 i
```

![ASA Show BGP Table](screenshots/fw1-sh-bgp-2.png)

---

### Injected Route in Routing Table (`show route 10.200.0.0`)

Inspecting the active forwarding table (RIB) proves that the Azure VNet is now an **external BGP route (Administrative Distance = 20)**:

```text
HQ-FW-1# sh route 10.200.0.0

Routing entry for 10.200.0.0 255.255.0.0
  Known via "bgp 65000", distance 20, metric 0
  Tag 65515, type external
  Last update from 10.200.255.30 4:22:59 ago
  Routing Descriptor Blocks:
  * 10.200.255.30, from 10.200.255.30, 4:23:00 ago
      Route metric is 0, traffic share count is 1
      AS Hops 1
      Route tag 65515
      MPLS label: no label string provided
```

![ASA Show Route 10.200.0.0](screenshots/fw1-sh-bgp-sh-route-10.200.0.0.png)

---

## 2. Azure VPN Gateway BGP Configuration & Route Propagation

### Gateway BGP Settings

On `Microsoft-Azure-VGW`, BGP is enabled under the gateway configuration blade:
* **Autonomous System Number (ASN):** `65515`
* **BGP Peer IP Address:** `10.200.255.30`
* **Active-Active Mode:** Disabled (Operates in resilient Active-Standby mode)

![Azure VPN Gateway BGP Configuration](screenshots/azure-bgp-config.png)

---

### Azure BGP Peer Status

In the Azure Portal under **BGP Peers**, the connection to the Cisco ASA is actively tracked:

| Peer Address | Local Address | Remote ASN | Status | Connected Duration | Routes Received | Messages Sent |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`172.31.254.1`** | `10.200.255.30` | **`65000`** | **Connected** | `04:10:59` | **`7`** | `296` |

![Azure BGP Peer Status](screenshots/azure-bgp-peer-confirmation.png)

---

### Routes Advertised by Azure to On-Premises

Azure advertises its entire contiguous VNet CIDR block to peer `172.31.254.1`:

| Network | Next Hop | Local Address | Weight | Origin | AS Path |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **`10.200.0.0/16`** | `10.200.255.30` | `10.200.255.30` | `0` | `Igp` | **`65515`** |

![Azure Routes Advertised to Peer](screenshots/azure-advertised-routes.png)

---

### Routes Learned by Azure from On-Premises

Azure receives all seven `/24` enterprise subnets directly from `HQ-FW-1` across the eBGP session, installing them into the VNet routing fabric:

| Network Prefix | Next Hop | Local Address | Weight | Source Peer | Origin | AS Path |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`10.10.10.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |
| **`10.10.20.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |
| **`10.10.30.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |
| **`10.10.40.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |
| **`10.10.50.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |
| **`10.10.60.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |
| **`10.10.70.0/24`** | `172.31.254.1` | `10.200.255.30` | 32768 | `172.31.254.1` | `EBgp` | **`65000`** |

![Azure BGP Learned Routes](screenshots/azure-bgp-learned-routes.png)

---

## 3. End-to-End Route Validation & Operational Evidence

### A. Azure VM Guest Kernel Route Lookup

On `MERIDIAN-AZ-WEB01` (`10.200.10.4`), a kernel route lookup was conducted towards an on-premises workstation (`10.10.10.101`):

```bash
meridianadmin@Meridian-AZ-WEB01:~$ ip route get 10.10.10.101
10.10.10.101 via 10.200.10.1 dev eth0 src 10.200.10.4 uid 1000
    cache
```

![VM IP Route Get Output](screenshots/vm-ip-route-get.png)

* **Finding:** The Linux kernel forwards on-premises traffic to its default Azure subnet router (`10.200.10.1`). 
* **Significance:** The virtual machine requires **zero manual route configuration**. Azure's software-defined routing fabric automatically learns the on-premises prefixes via BGP at the gateway level and injects them as effective routes on the VM's network interface.

---

### B. On-Premises Client to Cloud End-to-End Ping

From an on-premises client workstation on VLAN 20 (`10.10.20.x`), an ICMP connectivity probe was executed across the hybrid network to the private web server (`10.200.10.4`):

```bash
localhost:~# ping 10.200.10.4
PING 10.200.10.4 (10.200.10.4): 56 data bytes
64 bytes from 10.200.10.4: seq=0 ttl=63 time=87.508 ms
64 bytes from 10.200.10.4: seq=1 ttl=63 time=61.934 ms
64 bytes from 10.200.10.4: seq=2 ttl=63 time=47.416 ms
64 bytes from 10.200.10.4: seq=3 ttl=63 time=61.516 ms
^C
--- 10.200.10.4 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 47.416/64.593/87.508 ms
```

![On-Premises Client Ping to Azure VM](screenshots/pc-successful-ping.png)

* **Outcome: PASS (0% Packet Loss, Average Latency: 64.59 ms)**
* **Verification:** Confirms bidirectional data-plane forwarding across the physical campus network, firewall inspection, IPsec encapsulation, Azure VPN Gateway routing, and NSG filtering.

---

## Technical Summary of Routing Design Decisions

| Architectural Consideration | Implementation | Operational Justification |
| :--- | :--- | :--- |
| **Dynamic vs. Static** | eBGP Peering over IPsec VTI | Eliminates manual route additions on firewalls whenever new on-premises subnets or Azure services are provisioned. |
| **Separation of Concerns** | IPsec = Transport / BGP = Routing | Decouples cryptographic tunnel establishment from prefix reachability, simplifying troubleshooting. |
| **Multihop Configuration** | `ebgp-multihop 255` | Accommodates Azure's software-defined architecture where the BGP listener resides within the GatewaySubnet. |
| **Subnet Summarization** | `/24` HQ Networks & `/16` Azure VNet | Balances prefix granularity for internal traffic engineering with route-table efficiency. |

---

### What's Next?

With dynamic routing established and full bidirectional reachability operational across the hybrid network, the next module details ongoing platform observability, metric ingestion, and alerting.

Continue to the centralized monitoring architecture:

- **[08 – Monitoring & Observability](../08-Monitoring/)** - Azure Monitor, Log Analytics workspace, Data Collection Rules (DCR), and performance metrics.

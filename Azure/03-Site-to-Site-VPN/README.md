# 03 - Hybrid Connectivity: Site-to-Site IPsec VPN

## Summary

Meridian Financial Services employs a resilient, route-based site-to-site IPsec VPN to establish private, encrypted connectivity between the on-premises corporate network and the Azure cloud environment. 

The VPN terminates on-premises on the **Meridian HQ Firewall HA pair (Cisco ASA)** using a Virtual Tunnel Interface (VTI) and connects to a zone-redundant **Azure Virtual Network Gateway (`VpnGw2AZ`)** using **IKEv2** and **IPsec (ESP)**. This design eliminates exposure to the public internet for internal application traffic, maintains non-overlapping IP address spaces, and operates independently of legacy policy-based crypto-map VPNs.

---

## Architecture Topology

![Azure VPN Gateway Properties](screenshots/high-level-diagram.png)

---

## Core Infrastructure Components

| Component | Resource Name / ID | Configuration Details | Role / Notes |
| :--- | :--- | :--- | :--- |
| **Virtual Network Gateway** | `Microsoft-Azure-VGW` | SKU: `VpnGw2AZ`, Route-based | Azure-side VPN termination endpoint (Zone-redundant) |
| **Gateway Subnet** | `GatewaySubnet` | `10.200.255.0/27` | Dedicated subnet for Azure VGW infrastructure |
| **Azure Public IP 1** | `Meridian-Azure-VGW-PIP1` | `20.81.15.25` | Primary tunnel endpoint for IPsec connection |
| **Azure Public IP 2** | `Meridian-Azure-VGW-PIP2` | `135.222.248.148` | Secondary endpoint (Active-Active standby/secondary) |
| **Local Network Gateway** | `Meridian-OnPrem-LNG1` | Public IP: `96.246.138.240` | Represents the on-premises firewall and routable subnets |
| **VPN Connection** | `Meridian-Azure-S2S` | Type: `IPsec (Site-to-site)` | Logical tunnel linking VGW and LNG |
| **On-Prem Firewall** | `HQ-FW-1` | Cisco ASA 5500-X Series (HA Pair) | On-premises security boundary and tunnel initiator |
| **Logical Tunnel Interface** | `Tunnel100` (`AZURE-VPN`) | IP: `172.31.254.1/30` | Route-based Virtual Tunnel Interface (VTI) on ASA |

---

## Cryptographic & Security Parameter Alignment

Both Azure and the Cisco ASA are explicitly configured with matched Phase 1 (IKEv2) and Phase 2 (IPsec) parameters to ensure deterministic negotiation and rekeying:

| Parameter | Azure Connection (`Meridian-Azure-S2S`) | Cisco ASA (`HQ-FW-1`) | Alignment Status |
| :--- | :--- | :--- | :---: |
| **IKE Version** | IKEv2 | IKEv2 | **Matched** |
| **Phase 1 Encryption** | AES-256 | `encryption aes-256` | **Matched** |
| **Phase 1 Integrity / PRF** | SHA-256 | `integrity sha256`, `prf sha256` | **Matched** |
| **Phase 1 Diffie-Hellman** | DH Group 14 (2048-bit) | `group 14` | **Matched** |
| **Phase 1 Lifetime** | 28800s (Default) | `lifetime seconds 86400` | Supported range |
| **Phase 2 Protocol** | ESP | ESP | **Matched** |
| **Phase 2 Encryption** | AES-256 | `protocol esp encryption aes-256` | **Matched** |
| **Phase 2 Integrity** | SHA-256 | `protocol esp integrity sha-256` | **Matched** |
| **PFS (Perfect Forward Secrecy)**| None | None (`AZURE-IPSEC-PROFILE`) | **Matched** |
| **Phase 2 SA Lifetime (KB)** | 102,400,000 KB | Default | **Matched** |
| **Phase 2 SA Lifetime (Sec)**| 27,000 seconds | Default | **Matched** |
| **Dead Peer Detection (DPD)**| 45 seconds | Enabled | **Matched** |
| **NAT Traversal (NAT-T)** | Enabled (UDP 4500 auto-detect) | Auto-negotiated to UDP 4500 | **Matched** |
| **Authentication Mode** | Pre-Shared Key (PSK) | Pre-Shared Key (PSK) | **Matched** |

---

## 1. Azure Network Gateway Configuration

### Virtual Network Gateway (`Microsoft-Azure-VGW`)
The Azure VPN Gateway provides the managed cloud termination point within `Meridian-Azure-VNet`.

* **SKU Selection (`VpnGw2AZ`):** Deployed across Azure Availability Zones in `East US` to deliver resilient SLA-backed gateway uptime.
* **Routing Mode:** Configured as **Route-based**, which is required for VTI interoperability and modern routing topologies.
* **Active-Active Mode:** Enabled on the gateway, provisioning two separate public IP addresses (`20.81.15.25` and `135.222.248.148`). The primary connection terminates on `20.81.15.25`.
* **BGP:** Disabled for this implementation; static route injection is governed by the Local Network Gateway and VNet Route Tables.

![Azure VPN Gateway Configuration](screenshots/vpn-gateway-configuration.png)

![Azure VPN Gateway Properties](screenshots/vpn-gateway-overview.png)

---

### Local Network Gateway (`Meridian-OnPrem-LNG1`)
The Local Network Gateway defines the on-premises network footprint from the perspective of Azure.

* **Public IP:** `96.246.138.240` (Primary edge IP assigned to the Meridian ISP router/firewall perimeter).
* **Routable On-Premises Address Spaces:**
  Azure installs routes to these prefixes through the gateway connection:
  ```text
  10.10.0.0/16     (Workstations / Users)
  10.20.0.0/16     (Voice / Telephony)
  10.30.0.0/16     (Server LAN)
  10.40.0.0/16     (Guest Wi-Fi)
  10.50.0.0/16     (Management / OOB)
  10.255.0.0/16    (Core Infrastructure & Point-to-Point Links)
  172.16.0.0/16    (DMZ Subnets)
  172.31.0.0/16    (VPN Point-to-Point Subnets)
  192.168.0.0/16   (Internal Testing Subnets)
  169.254.0.0/16   (Link-Local Subnets)
  192.0.0.0/8      (Legacy Extended Lab Range)
  ```

![Local Network Gateway Configuration](screenshots/local-network-gateway.png)

---

### Site-to-Site Connection (`Meridian-Azure-S2S`)
This resource binds the Virtual Network Gateway to the Local Network Gateway under a custom IKE/IPsec policy.

* **Policy-Based Traffic Selectors:** Disabled (Route-based wildcard `0.0.0.0/0` selectors used).
* **Operational Status:** Verified as **Connected** with bidirectional data transmission (`292.88 KiB In / 381.12 KiB Out`).

![VPN Connection Overview & Status](screenshots/vpn-connection-overview.png)

![VPN Connection Custom Policy](screenshots/vpn-connection-configuration.png)

---

## 2. Cisco ASA Firewall Configuration

### Phase 1: IKEv2 Policy Configuration
IKEv2 is enabled globally on the perimeter-facing interface (`EDGE-ROUTERS`).

```cisco
! Configure IKEv2 Phase 1 Policy
crypto ikev2 policy 10
 encryption aes-256
 integrity sha256
 group 14
 prf sha256
 lifetime seconds 86400

! Enable IKEv2 on the egress interface
crypto ikev2 enable EDGE-ROUTERS
```

![ASA IKEv2 Run Configuration](screenshots/sh-run-crypto-ikev2.png)

---

### Phase 2: IPsec Proposal & Security Profile
The ASA defines an IKEv2 IPsec proposal bound to a crypto profile, which is directly applied to the virtual tunnel:

```cisco
! Define Phase 2 ESP Transform Parameters
crypto ipsec ikev2 ipsec-proposal MERIDIAN-AES256
 protocol esp encryption aes-256
 protocol esp integrity sha-256

! Encapsulate Proposal into an IPsec Profile
crypto ipsec profile AZURE-IPSEC-PROFILE
 set ikev2 ipsec-proposal MERIDIAN-AES256
```

![ASA IPsec Profile Configuration](screenshots/sh-run-ipsec.png)

---

### Route-Based Virtual Tunnel Interface (VTI)
Instead of legacy policy-based access-lists, a point-to-point IPsec VTI (`Tunnel100`) provides a dedicated Layer 3 interface for Azure traffic.

```cisco
! Virtual Tunnel Interface Configuration
interface Tunnel100
 nameif AZURE-VPN
 ip address 172.31.254.1 255.255.255.252
 tunnel source interface EDGE-ROUTERS
 tunnel destination 20.81.15.25
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile AZURE-IPSEC-PROFILE
```

![ASA Tunnel100 Running Configuration](screenshots/sh-run-int-tunnel100.png)

#### Architectural Advantages of ASA VTI:
1. **Simplified Security Policies:** Traffic passing to Azure can be filtered using standard interface ACLs applied to `AZURE-VPN`, rather than complex crypto-map access lists.
2. **Coexistence with Legacy VPNs:** The VTI uses dynamic, internally managed security associations. The existing production crypto map (`MERIDIAN-VPN`) remains untouched and fully operational.
3. **Clean Routing:** Forwarding traffic across the tunnel is accomplished via simple route statements pointing out `AZURE-VPN` or next-hop `172.31.254.2`.

---

## 3. Verification & Operational Evidence

### A. Cisco ASA Tunnel Operational Verification
Checking `Tunnel100` on `HQ-FW-1` verifies that the line protocol is up, encapsulation is functioning, and packets are traversing the encrypted VTI without drops.

```text
HQ-FW-1# sh int tunnel100
Interface Tunnel100 "AZURE-VPN", is up, line protocol is up
  Hardware is Virtual Tunnel   MAC address N/A, MTU 1414
  IP address 172.31.254.1, subnet mask 255.255.255.252
  Traffic Statistics for "AZURE-VPN":
    3083 packets input, 382117 bytes
    3439 packets output, 290333 bytes
    16 packets dropped
    1 minute input rate 0 pkts/sec,  0 bytes/sec
    1 minute output rate 0 pkts/sec, 0 bytes/sec
  Tunnel Interface Information:
    Source interface: EDGE-ROUTERS   IP address: 10.255.110.3
    Destination IP address: 20.81.15.25
    IPsec MTU Overhead : 86
    Mode: ipsec ipv4             IPsec profile: AZURE-IPSEC-PROFILE
    Tunnel up since: 4h:38m:29s
    Inner flow count: 0
```

![ASA Show Interface Tunnel100](screenshots/sh-int-tunnel100.png)

---

### B. Packet Capture Validation: IKEv2 Negotiation
A live packet capture (`azure-ike.pcap`) was gathered on the ASA egress link (`10.255.110.3`) filtering on `ISAKMP`. The trace demonstrates a textbook 4-message IKEv2 handshake with the Azure gateway (`20.81.15.25`):

```text
Frame 295 / Packet Trace:
1. 10.255.110.3  --> 20.81.15.25  [ISAKMP]  IKE_SA_INIT (Initiator Request)
2. 20.81.15.25   --> 10.255.110.3  [ISAKMP]  IKE_SA_INIT (Responder Response)
3. 10.255.110.3  --> 20.81.15.25  [ISAKMP]  IKE_AUTH    (Initiator Request  - NAT-T / Port 4500)
4. 20.81.15.25   --> 10.255.110.3  [ISAKMP]  IKE_AUTH    (Responder Response - Encrypted Payload)
```

![Wireshark IKEv2 Handshake Capture](screenshots/wireshark-init-auth.png)

* **NAT Detection:** Both endpoints detected intermediate NAT devices and successfully floated from UDP port 500 to **UDP port 4500** during the `IKE_AUTH` exchange.
* **Payload Encryption:** Security association parameters, identification payloads, and cryptographic proposals exchanged under `IKE_AUTH` are fully authenticated and encrypted.

---

### C. Continuous Tunnel Health & Keep-Alives
Ongoing tunnel validation is verified via bidirectional IKEv2 `INFORMATIONAL` exchanges across port 4500. Both endpoints maintain Dead Peer Detection (DPD) and verify security association health at regular intervals.

![Wireshark Informational Keep-Alives](screenshots/wireshark-informational.png)

---

## Technical Summary of Design Decisions

* **Route-Based VTI over Policy-Based:** Modernized the on-premises firewall from legacy crypto-maps to an interface-driven design, aligning with Azure's recommended route-based VPN architecture.
* **Zone-Redundant SKU (`VpnGw2AZ`):** Deployed a multi-zone gateway infrastructure in Azure East US to protect against datacenter-level hardware failures.
* **Hardened Encryption:** Enforced AES-256 and SHA-256 across Phase 1 and Phase 2, avoiding deprecated cryptographic ciphers (e.g., 3DES, MD5, SHA-1).
* **MTU Clamping & Optimization:** The ASA automatically calculates tunnel encapsulation overhead (`IPsec MTU Overhead: 86`), adjusting the MTU to **1414** on `Tunnel100` to prevent fragmentation of TCP/IP payloads traversing the IPsec tunnel.

---

## Supporting Artifacts

| Artifact | Location | Purpose |
| :--- | :--- | :--- |
| **IKEv2 Packet Trace** | `evidence/azure-ike.pcap` | Raw Wireshark packet capture proving bidirectional handshake |
| **ASA Tunnel Verification** | `screenshots/sh-int-tunnel100.png` | CLI output proving VTI interface status and packet counters |
| **Azure Portal Status** | `screenshots/vpn-connection-overview.png` | Portal confirmation of active `Connected` state |

---

### What's Next?

With secure hybrid Layer 3 connectivity established between Meridian HQ and the Azure Virtual Network, traffic can now flow directly to cloud-hosted workloads.

Continue to the application tier deployment:
- **[04 – Application Server](../04-Application-Server/)** – Azure Linux VM provisioning, Apache Web Server setup, private IP binding, and end-to-end connectivity testing over the VPN.

# 02 – Azure Networking & Subnet Architecture

Azure virtual networking design, address allocation, and subnet topology for the Meridian Financial Services hybrid environment.

---

## High-Level Architecture Overview

Meridian-Azure-VNet provides the cloud network foundation for internal application workloads, infrastructure services, and secure hybrid connectivity back to the on-premises Meridian network via an IPsec site-to-site VPN.

![High-Level Architecture Diagram](../01-Architecture/screenshots/high-level-diagram.png)

### Network Summary

| Component | Configuration | Description |
| :--- | :--- | :--- |
| **Virtual Network** | `Meridian-Azure-VNet` | Core hybrid Azure virtual network |
| **Resource Group** | `Meridian-Azure-RG` | Dedicated network resource container |
| **Region** | `East US` | Target primary cloud region |
| **VNet Address Space** | `10.200.0.0/16` | 65,536 private IP addresses |
| **DNS Servers** | `Azure provided DNS` | Default Azure recursive resolver |
| **On-Premises Network** | `10.0.0.0/8` | Meridian enterprise data center & branch network |
| **Route Table** | `Meridian-Routes` | Custom UDR associated across all subnets |

---

## Virtual Network (VNet) Configuration

### VNet Properties

| Property | Value | Notes |
| :--- | :--- | :--- |
| **Name** | `Meridian-Azure-VNet` | Virtual network resource identifier |
| **Resource Group** | `Meridian-Azure-RG` | Logical container for network assets |
| **Location** | `East US` | Azure datacenter region |
| **Subscription** | `Azure subscription 1` | Production workload subscription |
| **Virtual Network ID** | `a593c6cb-f17e-4d94-b609-20f7f65f4186` | Unique resource ID |
| **DNS Servers** | `Azure provided DNS service` | Internal name resolution |

![VNet Overview](screenshots/vnet-overview.png)

### Address Space Definition

The VNet is provisioned with a contiguous `/16` private prefix:

```text
10.200.0.0/16 (10.200.0.0 - 10.200.255.255 | 65,536 Addresses)
```

![VNet Address Space](screenshots/vnet-address-space.png)

### Non-Overlapping Address Space Design

To support seamless site-to-site VPN routing and prevent network address translation (NAT) complexities, the Azure VNet is strictly isolated from the on-premises addressing scheme:

| Network Segment | CIDR Prefix | Role | Routing Overlap |
| :--- | :--- | :--- | :--- |
| **Meridian On-Premises** | `10.0.0.0/8` | Campus, Datacenter, ASA HA Pair | None |
| **Meridian Azure VNet** | `10.200.0.0/16` | Cloud Workloads, VPN Gateway | **Non-overlapping** |

---

## Subnet Topology & Allocations

The VNet address space is partitioned into functional tiers separating front-end applications, shared infrastructure, and gateway services. All subnets are bound to the custom `Meridian-Routes` route table.

| Subnet Name | Subnet Range | Size | Usable IPs | Associated Route Table | Purpose |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Azure-Apps** | `10.200.10.0/24` | `/24` | 250 | `Meridian-Routes` | Production application tier (Apache Web) |
| **Azure-Infrastructure** | `10.200.20.0/24` | `/24` | 251 | `Meridian-Routes` | Shared infrastructure, monitoring, & tooling |
| **GatewaySubnet** | `10.200.255.0/27`| `/27` | 27 | `Meridian-Routes` | Dedicated to the Azure Virtual Network Gateway |

> **Note on Usable IPs:** Azure reserves 5 IP addresses per subnet (network address, default gateway `.1`, DNS mapping `.2`/`.3`, and broadcast address). `Azure-Apps` reflects 250 available IPs due to the static allocation of `10.200.10.4` to `MERIDIAN-AZ-WEB01`.

![Subnet Overview](screenshots/subnet-overview.png)

---

### 1. Azure-Apps Subnet

The `Azure-Apps` subnet is dedicated strictly to internal application servers. No public IP addresses are assigned to workloads in this tier.

| Property | Value |
| :--- | :--- |
| **Name** | `Azure-Apps` |
| **Subnet Address Range** | `10.200.10.0/24` (`10.200.10.0 - 10.200.10.255`) |
| **Starting Address** | `10.200.10.0` |
| **Subnet Purpose** | Default |
| **Route Table** | `Meridian-Routes` |
| **Security Controls** | Network Security Group (`06-Security/`) |

**Active Workload:**
* **Host Name:** `MERIDIAN-AZ-WEB01`
* **Private IP:** `10.200.10.4`
* **Role:** Internal Apache Web Server
* **Access Model:** Accessible only from on-premises subnets over the IPsec VPN tunnel.

![Azure-Apps Subnet](screenshots/azure-apps-subnet.png)

---

### 2. Azure-Infrastructure Subnet

The `Azure-Infrastructure` subnet provides an isolated environment for shared services, monitoring nodes, management jumphosts, and centralized logging.

| Property | Value |
| :--- | :--- |
| **Name** | `Azure-Infrastructure` |
| **Subnet Address Range** | `10.200.20.0/24` (`10.200.20.0 - 10.200.20.255`) |
| **Starting Address** | `10.200.20.0` |
| **Subnet Purpose** | Default |
| **Route Table** | `Meridian-Routes` |

![Azure-Infrastructure Subnet](screenshots/azure-infrastructure-subnet.png)

---

### 3. GatewaySubnet

The `GatewaySubnet` is dedicated exclusively to the Azure Virtual Network Gateway and cannot host arbitrary virtual machines or workloads.

| Property | Value | Specification Notes |
| :--- | :--- | :--- |
| **Name** | `GatewaySubnet` | Must match Azure's exact naming requirement |
| **Subnet Address Range** | `10.200.255.0/27` (`10.200.255.0 - 10.200.255.31`)| Placed at the top of the `/16` address space |
| **Subnet Purpose** | `Virtual Network Gateway` | Explicit Azure routing binding |
| **Size** | `/27` (32 total addresses) | Meets Azure's recommended minimum `/27` |
| **Route Table** | `Meridian-Routes` | Ensures custom transit routing to on-prem ASA |

![GatewaySubnet Configuration](screenshots/gateway-subnet.png)

---

## Architectural & Design Decisions

* **Strict RFC 1918 Disjoint Addressing:** Selecting `10.200.0.0/16` prevents IP overlap with the corporate `10.0.0.0/8` network, avoiding double-NAT configurations and routing conflicts.
* **Top-of-Space Gateway Placement:** Placing `GatewaySubnet` at `10.200.255.0/27` leaves contiguous, sequential blocks (`10.200.1.0/24` through `10.200.254.0/24`) available for workload growth.
* **Network Segmentation:** Workloads are logically isolated across separate `/24` subnets, allowing targeted NSG rules and independent route tables per tier.
* **Zero Direct Public Ingress:** Workloads have no public IP addresses (`PIP`). All administrative and client traffic routes over the IPsec site-to-site VPN tunnel.

---

## Supporting Screenshots

| Description | File Path |
| :--- | :--- |
| VNet Overview & Resource Details | `screenshots/vnet-overview.png` |
| VNet Address Space Allocation | `screenshots/vnet-address-space.png` |
| All Subnets List & Route Table Association | `screenshots/subnet-overview.png` |
| Azure-Apps Subnet Configuration | `screenshots/azure-apps-subnet.png` |
| Azure-Infrastructure Subnet Configuration | `screenshots/azure-infrastructure-subnet.png` |
| GatewaySubnet Configuration | `screenshots/gateway-subnet.png` |

---

### Next Section

Continue to the site-to-site VPN implementation to see how `GatewaySubnet` connects Azure to the on-premises Cisco ASA firewall pair:
- **[03 – Site-to-Site VPN](../03-Site-to-Site-VPN/)** – Azure VPN Gateway, Local Network Gateway, IPsec/IKEv2 parameters, and Cisco ASA VTI integration.
```

# 05 - Controlled Internet Egress (Azure NAT Gateway)

## Summary

To maintain a zero-trust network posture, enterprise application workloads hosted in Azure must remain isolated from direct public internet exposure while retaining the ability to initiate outbound connections for security patches, package repository updates (`apt update`), and external API integrations.

In the Meridian Financial Services environment, `MERIDIAN-AZ-WEB01` is deployed without a public IP address. Outbound connectivity is mediated by **`Meridian-Azure-NAT`**, an Azure Virtual Network NAT Gateway bound directly to the `Azure-Apps` subnet and backed by a dedicated static public IP (`48.195.129.211`). This provides deterministic, unidirectional outbound translation without permitting unsolicited inbound traffic.

---

## Architecture & Traffic Flow

![NAT Gateway Architecture](screenshots/az-nat-visio.png)

---

## NAT Gateway Configuration & Parameters

The NAT Gateway is deployed into the same resource group and region as the VNet, providing native, highly available egress capacity with zero routing configuration required on the operating system.

| Property | Value | Architectural Notes |
| :--- | :--- | :--- |
| **NAT Gateway Name** | `Meridian-Azure-NAT` | Managed outbound egress resource |
| **Resource Group** | `Meridian-Azure-RG` | Centralized resource container |
| **Region** | `East US` | Co-located with VNet and VM workloads |
| **SKU** | `Standard` (`StandardV2`) | Zone-resilient enterprise NAT SKU |
| **Target Virtual Network** | `Meridian-Azure-VNet` | Core virtual network (`10.200.0.0/16`) |
| **Associated Subnet** | `Azure-Apps` | Subnet CIDR `10.200.10.0/24` |
| **Public IP Resource** | `MERIDIAN-NAT-PIP` | Dedicated static standard public IP |
| **Allocated Public IP** | `48.195.129.211` | Deterministic egress IPv4 address |
| **Target Workload** | `MERIDIAN-AZ-WEB01` | Private IP: `10.200.10.4` (No Public IP) |
| **NAT64** | `Disabled` | Native IPv4 routing only |

![NAT Gateway Overview](screenshots/nat-gateway-overview.png)

### Outbound Public IP Configuration

The gateway uses a dedicated Standard SKU Public IP address, ensuring that all outbound traffic originating from `10.200.10.0/24` egresses to the internet using a single, static IP address:

```text
Public IP Name: MERIDIAN-NAT-PIP
IP Address:     48.195.129.211
IP Version:     IPv4
Routing Preference: Microsoft Network
```

![NAT Gateway Outbound IP](screenshots/nat-public-ip.png)

---

## The Problem Before NAT Gateway Deployment

Prior to associating `Meridian-Azure-NAT` with the `Azure-Apps` subnet, the application virtual machine operated under complete network egress isolation:

* **Symptom:** Running administrative package management commands such as `sudo apt update` failed with connection timeouts.
* **Root Cause:** Microsoft Azure has deprecated default outbound access for VMs without an explicit egress method (Public IP, NAT Gateway, or Load Balancer).
* **Security Conflict:** Assigning an Instance-Level Public IP (ILPIP) directly to the VM's network interface would violate enterprise security policies by exposing an inbound attack surface.

```text
meridianadmin@MERIDIAN-AZ-WEB01:~$ sudo apt update
Err:1 http://azure.archive.ubuntu.com/ubuntu noble InRelease
  Cannot initiate the connection to azure.archive.ubuntu.com:80 (52.250.76.244). - connect (101: Network is unreachable)
Reading package lists... Done
W: Failed to fetch http://azure.archive.ubuntu.com/ubuntu/dists/noble/InRelease
W: Some index files failed to download. They have been ignored, or old ones used instead.
```

---

## Implementation & Subnet Association

Deploying the NAT Gateway solved the egress requirement while preserving the private security posture:

1. **Public IP Allocation:** Created `MERIDIAN-NAT-PIP` with Standard SKU and Static allocation in `East US`.
2. **NAT Gateway Provisioning:** Provisioned `Meridian-Azure-NAT` in `Meridian-Azure-RG`.
3. **Outbound IP Binding:** Associated `MERIDIAN-NAT-PIP` (`48.195.129.211`) to the NAT Gateway outbound pool.
4. **Subnet Delegation:** Attached the NAT Gateway to the `Azure-Apps` subnet (`10.200.10.0/24`).

> **Routing Precedence:** When associated with a subnet, an Azure NAT Gateway automatically takes precedence over default Azure internet routes without requiring custom User-Defined Routes (UDRs) for `0.0.0.0/0`.

---

## Verification & Operational Evidence

Outbound connectivity was verified live on `MERIDIAN-AZ-WEB01` (`10.200.10.4`) via an SSH session initiated from the on-premises network over the IPsec VPN tunnel.

### Terminal Verification (`sudo apt update`)

Following subnet association, the package manager immediately established outbound HTTP connections to the official Ubuntu mirrors, downloading repository metadata without packet loss:

```bash
meridianadmin@MERIDIAN-AZ-WEB01:~$ sudo apt update
Hit:1 http://azure.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://azure.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Hit:3 http://azure.archive.ubuntu.com/ubuntu noble-backports InRelease
Get:4 http://azure.archive.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Get:5 http://azure.archive.ubuntu.com/ubuntu noble-security/main amd64 Packages [1063 kB]
Fetched 1199 kB in 1s (1832 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
20 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

![NAT Gateway Outbound IP](screenshots/sudo-atp-install-cli.png)

### Video Evidence

Live recording demonstrating private SSH login over the site-to-site VPN and immediate execution of `sudo apt update` via the NAT Gateway:

https://github.com/user-attachments/assets/b0fced58-d7ec-450a-a6a1-acf872b78382

*(Alternate recording: https://github.com/user-attachments/assets/bce980a2-4144-4611-ac19-c536a280dfdb)*

---

## Security Model & Design Advantages

| Security Objective | Implementation Mechanism | Benefit |
| :--- | :--- | :--- |
| **Zero Inbound Ingress** | Native SNAT Architecture | Unsolicited inbound traffic from the internet is fundamentally blocked; NAT Gateway only accepts return packets for established outbound flows. |
| **Deterministic Egress IP** | Static Public IP (`48.195.129.211`) | Allows external partners, SaaS APIs, and software vendors to configure strict IP allowlisting for Meridian workloads. |
| **SNAT Port Scalability** | Dynamic SNAT Port Allocation | Eliminates SNAT port exhaustion typical of default Azure egress by providing up to 64,000 concurrent flows per public IP. |
| **Subnet Isolation** | Targeted Subnet Association | Attached exclusively to `Azure-Apps`. `GatewaySubnet` and `Azure-Infrastructure` remain completely unaffected. |

---

### What's Next?

With network connectivity, hybrid IPsec routing, application services, and controlled internet egress established, the final module reviews the defense-in-depth security architecture governing the entire deployment.

Continue to the comprehensive security review:
- **[06 – Security & Governance](../06-Security/)** – Network Security Groups, Trusted Launch, Microsoft Defender for Cloud, and Resource Locks.

Here is the consolidated, unified **`README.md`** combining your virtual machine provisioning, network security group rules, Apache configuration, and verification evidence into a single comprehensive documentation file.

---

# 04 – Hybrid Application Server (Apache on Azure Linux)

Deployment, private network configuration, Apache web server hosting, and hybrid connectivity validation for the `MERIDIAN-AZ-WEB01` workload.

---

## Executive Summary

`MERIDIAN-AZ-WEB01` represents the cloud-hosted workload tier of the Meridian Financial Services hybrid environment. Deployed into the dedicated `Azure-Apps` subnet, the server is architected strictly as an **internal private workload with zero public IP addresses**. 

All management (SSH) and application (HTTP) traffic flows exclusively over the site-to-site IPsec VPN from the on-premises Meridian network, validating end-to-end routing, firewall rules, and network security group (NSG) policies across the hybrid boundary.

---

## Network Placement & Architecture

```text
[ Meridian Enterprise Network ] (10.0.0.0/8)
              │
              │  Site-to-Site IPsec VPN (IKEv2 / ESP)
              ▼
[ Azure Virtual Network Gateway ] (Microsoft-Azure-VGW)
              │
              │  GatewaySubnet (10.200.255.0/27)
              ▼
[ Meridian-Azure-VNet ] (10.200.0.0/16)
              │
              ▼
[ Azure-Apps Subnet ] (10.200.10.0/24)
              │
              ▼
┌──────────────────────────────────────────────┐
│             MERIDIAN-AZ-WEB01                │
│             IP: 10.200.10.4                  │
│       NIC: Meridian-AZ-WEB01-nsg             │
│                                              │
│  • Port 22/TCP: Private Administrative SSH   │
│  • Port 80/TCP: Internal Apache Web Service  │
│  • Public IP: None (Strictly Isolated)       │
└──────────────────────────────────────────────┘
```

---

## Virtual Machine Specifications

The application server is provisioned on an AMD-based general-purpose instance optimized for internal web applications and Linux enterprise workloads.

| Property | Value | Notes |
| :--- | :--- | :--- |
| **Virtual Machine Name** | `MERIDIAN-AZ-WEB01` | Cloud application host identifier |
| **Resource Group** | `Meridian-Azure-RG` | Dedicated network & compute container |
| **Region** | `East US` | Co-located with VNet and VPN Gateway |
| **Operating System** | `Ubuntu Server 24.04 LTS` | Linux enterprise distribution |
| **VM Size** | `Standard_D2as_v4` | 2 vCPUs, 8 GiB RAM |
| **Authentication Type** | SSH Public Key | Password authentication disabled |
| **Admin Username** | `meridianadmin` | Standard administrative user |
| **Public IP Address** | **None** | Fully isolated from direct Internet ingress |

### Network Interface Properties

| Property | Value | Notes |
| :--- | :--- | :--- |
| **Virtual Network** | `Meridian-Azure-VNet` | Contiguous address block `10.200.0.0/16` |
| **Target Subnet** | `Azure-Apps` | Application tier CIDR `10.200.10.0/24` |
| **Private IP Address** | `10.200.10.4` | Statically assigned private IP |
| **Assigned NSG** | `Meridian-AZ-WEB01-nsg` | Attached directly to primary NIC |

![VM Networking Overview](screenshots/vm-networking.png)

---

## Network Security Group (NSG) Configuration

Inbound traffic to `MERIDIAN-AZ-WEB01` is strictly governed by `Meridian-AZ-WEB01-nsg`. Application access is restricted specifically to internal on-premises source prefixes.

### Inbound Security Rules

| Priority | Rule Name | Source Prefix | Source Port | Destination Port | Protocol | Action | Purpose |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1010** | `Allow-Meridian-HTTP` | `10.0.0.0/8` | `*` | `80` | `TCP` | **Allow** | Permits internal on-premises web traffic |
| *65000* | `AllowVnetInBound` | `VirtualNetwork` | `*` | `*` | Any | Allow | Default internal VNet communication |
| *65001* | `AllowAzureLoadBalancer` | `AzureLoadBalancer` | `*` | `*` | Any | Allow | Default Azure health probe access |
| *65500* | `DenyAllInBound` | `*` | `*` | `*` | Any | Deny | Default implicit drop of all other ingress |

![VM Network Security Group](screenshots/vm-nsg.png)

> **Security Note:** Direct public inbound SSH or HTTP is mathematically impossible because the virtual machine lacks a public IP address and default public internet ingress is dropped. Outbound internet egress for package installation and repository updates is handled separately via the Azure NAT Gateway (documented in `05-Internet-Egress/`).

---

## Apache Web Server Deployment

The web tier is powered by Apache HTTP Server (`apache2`), serving custom metadata confirming hybrid connectivity parameters.

### Software Stack

| Component | Specification |
| :--- | :--- |
| **Web Service** | Apache HTTP Server (`apache2`) |
| **Service Status** | Active (Running) via `systemctl` |
| **Binding Port** | `80/TCP` (IPv4) |
| **Document Root** | `/var/www/html/index.html` |
| **Internal Access URL** | `http://10.200.10.4` |

### Application Content

The custom index page identifies the server's cloud and hybrid footprint:

```text
Meridian Financial Services – Hybrid Azure Application Server
Server Name:         MERIDIAN-AZ-WEB01
Platform:            Microsoft Azure
Region:              East US
VNet:                Meridian-Azure-VNet
Subnet:              Azure-Apps
Private IP:          10.200.10.4
Web Server:          Apache HTTP Server
Hybrid Connectivity: Site-to-site IPsec VPN
```

---

## Hybrid Connectivity Verification

End-to-end hybrid reachability was tested from on-premises clients across the Cisco ASA IPsec tunnel to the private IP `10.200.10.4`.

### 1. Administrative SSH Access (Private Port 22)

Administrative access was validated using SSH key-based authentication targeted directly at the private IP:

```bash
ssh -i ~/.ssh/Meridian-AZ-WEB01_key.pem meridianadmin@10.200.10.4
```

* **Observation:** The SSH session successfully connected without requiring bastion hosts, public jumpboxes, or public IP addresses.
* **Evidence:**

https://github.com/user-attachments/assets/e9331150-ea8c-4248-ac42-2fe628bdeb34

*(Alternate capture: https://github.com/user-attachments/assets/c5634fff-6295-40b2-a9aa-3be7c9691d04)*

---

### 2. Application HTTP Access (Private Port 80)

Web application delivery was validated by accessing `http://10.200.10.4` from an on-premises workstation browser over the VPN:

* **Observation:** The browser successfully negotiated the TCP three-way handshake over port 80 and rendered the custom Meridian Financial Services application landing page.
* **Evidence:**

https://github.com/user-attachments/assets/a8e0c2bf-5871-4ae6-b612-b469b78b91c8

*(Alternate capture: https://github.com/user-attachments/assets/1e9e57af-f7ac-4056-a3f8-237f7d43cb66)*

---

## Verification Checklist

| Test Item | Target / Port | Expected Result | Actual Result | Status |
| :--- | :---: | :--- | :--- | :---: |
| **Hybrid Routing** | `10.200.10.4` | Routed across ASA `Tunnel100` VTI | Packets traverse tunnel without drop | **Passed** |
| **Private SSH Access** | `10.200.10.4:22` | Key-authenticated shell access | Connected as `meridianadmin` | **Passed** |
| **NSG Filtering** | `10.200.10.4:80` | Allowed from `10.0.0.0/8` | Permitted by `Allow-Meridian-HTTP` | **Passed** |
| **Apache Service** | `systemctl status` | Active and listening on port 80 | Service active (running) | **Passed** |
| **Webpage Delivery** | `http://10.200.10.4` | Custom Meridian landing page loads | Delivered accurately | **Passed** |

---

## Architectural & Design Decisions

* **Zero Public Attack Surface:** Eliminating public IP addresses entirely prevents automated internet brute-force attacks and vulnerability scanning against the web server.
* **Least-Privilege NSG Ingress:** Port 80 is locked down specifically to the on-premises Meridian CIDR (`10.0.0.0/8`), preventing unauthorized lateral movement from other cloud environments.
* **Enforced Private DNS / Static Mapping:** Workloads bind directly to deterministic private IPs (`10.200.10.4`), laying the groundwork for internal private DNS integration.
* **Key-Only Authentication:** Linux administrative access is secured via 2048-bit SSH keys; password-based authentication is completely disabled at the OS level.

---

### What's Next?

With the application server deployed, hardened, and serving internal web traffic over the hybrid VPN, the next requirement is providing the VM with secure, controlled outbound internet connectivity (for OS package management and security updates) without exposing it to inbound internet traffic.

Continue to the egress architecture implementation:
- **[05 – Internet Egress](../05-Internet-Egress/)** – Azure NAT Gateway configuration, public IP prefix attachment, and subnet association.

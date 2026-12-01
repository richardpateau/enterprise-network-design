# 06 - Enterprise Security, Governance & Hardening

Defense-in-depth architecture, Network Security Group (NSG) traffic enforcement, Trusted Launch hardware attestation, deletion guardrails, and Microsoft Defender for Cloud validation for the Meridian Azure environment.

---

## Summary

The security architecture of the Meridian Financial Services Azure environment enforces a multi-layered **Defense-in-Depth** model spanning network isolation, compute hardware attestation, platform governance, and continuous posture monitoring:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   MERIDIAN HYBRID DEFENSE-IN-DEPTH                     │
├─────────────────────────┬──────────────────────────────────────────────┤
│ 1. Network Boundary     │ Zero Public IPs, Site-to-Site IPsec VPN only │
│ 2. Traffic Filtering    │ NSG default-deny, RFC 1918 restricted ingress │
│ 3. Compute Hardening    │ Gen 2 Trusted Launch (Secure Boot, vTPM)     │
│ 4. Platform Governance  │ Resource Group Delete Locks                  │
│ 5. Continuous Posture   │ Microsoft Defender for Cloud (CSPM)          │
└─────────────────────────┴──────────────────────────────────────────────┘
```

![Security Architecture](screenshots/nsg-visio.png)

---

## Security Component Matrix

| Security Layer | Target Resource | Mechanism / Control | Primary Objective |
| :--- | :--- | :--- | :--- |
| **Network Boundary** | `Meridian-Azure-VNet` | Private Subnets + S2S VPN | Eliminates direct public Internet attack surface |
| **Traffic Filtering** | `Meridian-AZ-WEB01-nsg`| State-aware NSG rules | Restricts SSH (22) and HTTP (80) to on-premises only |
| **Compute Hardening**| `MERIDIAN-AZ-WEB01` | Trusted Launch (vTPM & Secure Boot) | Protects against kernel-level rootkits and bootkits |
| **Integrity Attestation**| `MERIDIAN-AZ-WEB01`| Integrity Monitoring | Cryptographically measures and monitors boot state |
| **Platform Governance**| `Meridian-Azure-RG` | Resource Delete Lock | Prevents accidental modification or group deletion |
| **Posture Assessment**| Workloads & Subnets | Defender for Cloud (CSPM) | Identifies misconfigurations and active attack paths |

---

## 1. Network Security Group (NSG) Enforcement

The application workload is protected by `Meridian-AZ-WEB01-nsg`, attached directly to the primary network interface (`meridian-az-web01267`) of `MERIDIAN-AZ-WEB01`.

### Inbound Security Rules

Custom inbound rules enforce least-privilege administrative and application access, strictly limiting traffic origins to the Meridian enterprise network (`10.0.0.0/8`).

| Priority | Name | Port | Protocol | Source | Destination | Action | Purpose |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1000** | `default-allow-ssh` | `22` | TCP | `10.0.0.0/8` | Any | **Allow** | Private management access over VPN |
| **1010** | `Allow-Meridian-HTTP` | `80` | TCP | `10.0.0.0/8` | Any | **Allow** | Private web application traffic |
| *65000* | `AllowVnetInBound` | Any | Any | `VirtualNetwork` | `VirtualNetwork` | Allow | Intra-VNet routing |
| *65001* | `AllowAzureLoadBalancerInBound` | Any | Any | `AzureLoadBalancer` | Any | Allow | Azure infrastructure health probes |
| *65500* | `DenyAllInBound` | Any | Any | `*` | Any | **Deny** | Implicit default drop for all unmatched ingress |

### Outbound Security Rules

Outbound rules preserve default platform communication while permitting authorized internet egress through the Azure NAT Gateway:

| Priority | Name | Port | Protocol | Source | Destination | Action | Purpose |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| *65000* | `AllowVnetOutBound` | Any | Any | `VirtualNetwork` | `VirtualNetwork` | Allow | Inter-subnet communications |
| *65001* | `AllowInternetOutBound` | Any | Any | `*` | `Internet` | Allow | Permitted egress via Azure NAT Gateway |
| *65500* | `DenyAllOutBound` | Any | Any | `*` | Any | Deny | Safety catch for non-routable flows |

![Effective Security Rules](screenshots/meridian-azure-nsg.png)

---

## 2. Ingress Traffic Filtering & Nmap Penetration Validation

To empirically confirm that unauthorized external networks cannot penetrate the application server, a targeted penetration scan was executed against `10.200.10.4` from an unpermitted external host (`96.246.138.240` / `172.16.109.1`).

### Port Scan Execution

A full TCP port probe targeting common enterprise management and application services was conducted using `nmap`:

```bash
nmap -Pn -p 22,80,21,23,25,53,135,139,443,445,3389,5985,8080,8443 10.200.10.4
```

### Scan Results & Analysis

```text
Starting Nmap 7.95 ( https://nmap.org ) at 2026-09-30 06:30 EDT
Nmap scan report for 10.200.10.4
Host is up.

PORT     STATE    SERVICE
21/tcp   filtered ftp
22/tcp   filtered ssh
23/tcp   filtered telnet
25/tcp   filtered smtp
53/tcp   filtered domain
80/tcp   filtered http
135/tcp  filtered msrpc
139/tcp  filtered netbios-ssn
443/tcp  filtered https
445/tcp  filtered microsoft-ds
3389/tcp filtered ms-wbt-server
5985/tcp filtered wsman
8080/tcp filtered http-proxy
8443/tcp filtered https-alt

Nmap done: 1 IP address (1 host up) scanned in 5.07 seconds
```

![Nmap Penetration Verification](screenshots/nmap-test-nsg.png)

* **Finding:** All 14 evaluated TCP ports reported as **`filtered`**.
* **Security Meaning:** Unsolicited SYN packets are silently dropped without returning TCP RST or ICMP unreachable packets. The NSG completely conceals the virtual machine from unauthorized network segments.

---

## 3. Compute Hardening: Trusted Launch

`MERIDIAN-AZ-WEB01` is deployed as an **Azure Generation 2 VM** with **Trusted Launch** enabled to secure the pre-boot and operating system startup chain.

| Feature | State | Security Functionality |
| :--- | :---: | :--- |
| **Secure Boot** | **Enabled** | Cryptographically validates UEFI bootloaders, OS kernels, and boot drivers against authorized OEM signatures; prevents bootkit insertion. |
| **vTPM** | **Enabled** | Virtual Trusted Platform Module conforming to TPM 2.0 standards; facilitates measured boot and hardware-isolated cryptographic key storage. |
| **Integrity Monitoring**| **Enabled** | Collects cryptographic measurements during system boot to perform remote attestation via Defender for Cloud, alerting on firmware drift. |

![Trusted Launch Configuration](screenshots/trusted-launch.png)

> **Deployment Validation:** Integrity Monitoring was enabled post-creation, requiring a controlled hypervisor-level restart. Post-reboot checks confirmed that Apache services, private SSH listeners, and VNet routing remained operational without disruption.

---

## 4. Platform Governance: Resource Deletion Guardrails

To prevent accidental outages caused by operational error or misconfigured automation scripts, an immutable administrative lock was placed at the resource group level.

| Lock Property | Value | Enforcement Scope |
| :--- | :--- | :--- |
| **Lock Name** | `Meridian-Azure-RG-DeleteLock` | Prevents deletion of the container and all child resources |
| **Lock Type** | **`Delete`** (CanNotDelete) | Read, write, and resource update actions remain fully functional |
| **Scope** | `Meridian-Azure-RG` | Inherited automatically by VNet, NSG, VM, Disks, and Gateways |
| **Notes** | `Prevents accidental deletions.` | Operational policy audit trail |

![Resource Group Lock](screenshots/resource-lock.png)

### Empirical Deletion Failure Verification

To test enforcement, an explicit deletion attempt was executed against a virtual machine workload within `Meridian-Azure-RG`:

```text
Error: Failed to delete virtual machine 'MERIDIAN-AZ-WEB01-RESTORE'
An error occurred while deleting virtual machine 'MERIDIAN-AZ-WEB01-RESTORE' and/or any selected resource(s) associated with it. 
Error: 'The scope '/subscriptions/dd85fa9a-9084-4b43-a48e-5b181ee3efdd/resourceGroups/Meridian-Azure-RG/providers/Microsoft.Compute/virtualMachines/MERIDIAN-AZ-WEB01-RESTORE' cannot perform delete operation because following scope(s) are locked: '/subscriptions/dd85fa9a-9084-4b43-a48e-5b181ee3efdd/resourceGroups/Meridian-Azure-RG'. Please remove the lock and try again.'
```

![Deletion Failure Lock](screenshots/deletion-failure-lock.png)

* **Outcome:** The Azure Resource Manager (ARM) control plane rejected the deletion call, verifying that the lock functions as an authoritative barrier against accidental decommissioning.

---

## 5. Posture Assessment: Microsoft Defender for Cloud

Following network lockdown and workload hardening, **Microsoft Defender for Cloud** (Cloud Security Posture Management) was reviewed across all active cloud assets.

### Assessment Findings

| Posture Category | Reported Value | Audit Status |
| :--- | :---: | :---: |
| **Critical Severity Recommendations** | `0` | **Passed** |
| **High Severity Recommendations** | `0` | **Passed** |
| **Medium Severity Recommendations** | `0` | **Passed** |
| **Low Severity Recommendations** | `0` | **Passed** |
| **Active Attack Paths** | `0` | **Passed** |
| **Security Alerts** | `0` | **Passed** |

![Defender for Cloud](screenshots/defender-web01.png)

* **Posture Interpretation:** Zero unresolved security recommendations or active attack paths were detected. The combination of private addressing, default-deny NSG ingress, Trusted Launch, and resource locks fulfills Azure Security Benchmark baseline criteria.

---

## Defense-in-Depth Verification Summary

| Validation Target | Verification Technique | Expected Security Posture | Verified Status |
| :--- | :--- | :--- | :---: |
| **Administrative Access** | SSH over private IP (`10.200.10.4:22`) | Permitted only from Meridian on-premises subnet | **Verified** |
| **Application Delivery** | HTTP over private IP (`10.200.10.4:80`)| Accessible only from internal corporate clients | **Verified** |
| **Perimeter Isolation** | Nmap port scan from unauthorized origin | All scanned ports return `filtered` (stealth drop) | **Verified** |
| **Kernel / Boot Defense** | Azure VM security settings | Secure Boot, vTPM, and Integrity Monitoring Active | **Verified** |
| **Infrastructure Lock** | ARM CLI / Portal Delete Attempt | Blocked by `Meridian-Azure-RG-DeleteLock` | **Verified** |
| **Compliance Posture** | Defender for Cloud audit assessment | Zero outstanding high/critical recommendations | **Verified** |

---

### What's Next?

With network security hardened, compute attested, and administrative deletion guardrails in place, the final module details how routing is managed dynamically across the hybrid infrastructure.

Continue to the routing architecture implementation:
- **[07 – Dynamic Routing & Traffic Engineering](../07-Routing/)** – BGP peering, route table associations, effective routing tables, and gateway transit verification.

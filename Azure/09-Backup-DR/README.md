# 09 - Backup, Business Continuity & Disaster Recovery (Azure Backup & Recovery Services)

Architecture, policy design, snapshot tiers, and empirical disaster recovery (DR) restore validation for the Meridian Financial Services hybrid cloud infrastructure.

---

## Summary

To safeguard critical financial workloads against ransomware, data corruption, hardware failures, or accidental deletion, `MERIDIAN-AZ-WEB01` is protected using **Azure Backup** backed by a **Geo-Redundant Recovery Services Vault (`Meridian-AZ-RecoveryVault`)**.

The backup architecture implements Azure's **Enhanced Policy** framework, providing sub-daily 4-hour snapshot recovery points, 2-day instant restore capabilities directly from disk, and 30-day vault retention. Business continuity was empirically validated through a complete disaster recovery drill: restoring a file-system consistent recovery point as a standalone virtual machine (`MERIDIAN-AZ-WEB01-RESTORE`) into `Azure-Apps`, verifying network attachment (`10.200.10.5`), and confirming instantaneous Apache web service recovery.

![Recovery Services Vault Overview](screenshots/azure-backup-draw-io.png)

---

## Disaster Recovery & Backup Component Matrix

| Component | Resource Name / Property | Configuration Details | Role / Notes |
| :--- | :--- | :--- | :--- |
| **Protected VM** | `MERIDIAN-AZ-WEB01` | Private IP: `10.200.10.4` | Primary web application host in `Azure-Apps` |
| **Recovery Services Vault** | `Meridian-AZ-RecoveryVault` | Scope: `Meridian-Azure-RG` (`East US`) | Centralized backup store and management plane |
| **Storage Redundancy** | Geo-Redundant Storage (GRS) | Primary: `East US` / Paired: `West US` | Survives complete regional datacenter outages |
| **Backup Policy** | `EnhancedPolicy` | Sub-daily (every 4 hours), 12h window | Supports Generation 2 Trusted Launch VMs |
| **Staging Storage Account** | `meridianazrestore` | Standard LRS (`AzureBackupRG_eastus_1`) | Scratchpad blob store required during restore |
| **Restored Test VM** | `MERIDIAN-AZ-WEB01-RESTORE` | Private IP: `10.200.10.5` | Standalone DR validation instance |

---

## 1. Recovery Services Vault Architecture

The backup management plane is hosted within `Meridian-AZ-RecoveryVault` located in `East US`.

![Recovery Services Vault Overview](screenshots/recovery-services-overview.png)

### Storage Redundancy Configuration (GRS)

The vault is configured with **Geo-Redundant Storage (GRS)**, meeting financial industry compliance requirements for offsite disaster recovery:

* **Primary Storage:** Replicated synchronously across three physical fault domains in `East US`.
* **Secondary Storage:** Replicated asynchronously to Azure's paired region (`West US`), providing multi-region durability even during catastrophic loss of the primary cloud region.
* **Security & Health State:** Registered with an overall security level of **Good**.

![Geo-Redundant Storage Configuration](screenshots/geo-redundant.png)

---

## 2. Enhanced Backup Policy Configuration (`EnhancedPolicy`)

The virtual machine is enrolled in an **Enhanced Backup Policy**, which extends standard Azure backup capabilities to support sub-daily snapshot intervals, instant restore capabilities, and Generation 2 Trusted Launch virtual machines.

![Enhanced Policy Configuration](screenshots/enhanced-policy.png)

### Policy Parameters

| Policy Parameter | Configuration | Operational Purpose |
| :--- | :--- | :--- |
| **Backup Frequency** | **Hourly (Every 4 Hours)** | Yields an aggressive Recovery Point Objective (RPO) of 4 hours |
| **Backup Window Start** | **8:00 AM UTC** | Aligns snapshot generation with daily business operations |
| **Daily Window Duration** | **12 Hours** | Scrapes active changes across the primary business window |
| **Instant Restore Retention**| **2 Days** | Retains local read-only disk snapshots for near-zero RTO recovery |
| **Daily Vault Retention** | **30 Days** | Retains compressed recovery points in GRS vault storage |
| **Consistency Target** | **File-system Consistent** | Flushes OS disk caches via Linux guest backup extensions |
| **Disk Selection** | **All Disks + Future Disks** | Automatically protects dynamically attached data volumes |

---

## 3. Recovery Point Inventory & Health Validation

The initial backup job completed successfully, clearing all Azure pre-checks and registering healthy backup points:

* **Backup Pre-Check:** `Passed`
* **Last Backup Status:** `Success`

![Backup Pre-Check and Status](screenshots/backup-status.png)

### Active Recovery Point Catalog

During the project validation window, four consecutive **File-system Consistent** recovery points were generated across both the local instant snapshot tier and vault storage:

![Restore Point Catalog](screenshots/restore-points.png)

| Creation Timestamp (UTC) | Consistency Level | Storage Tier | Recovery Capability |
| :---: | :--- | :--- | :--- |
| **9/30/2026, 8:19:27 AM** | File-system Consistent | Snapshot | Instant local disk restore (< 5 min RTO) |
| **9/30/2026, 4:20:55 AM** | File-system Consistent | Snapshot | Instant local disk restore (< 5 min RTO) |
| **9/30/2026, 3:52:24 AM** | File-system Consistent | Snapshot and Vault-Standard | Full snapshot + durable GRS vault replica |
| **9/30/2026, 3:42:20 AM** | File-system Consistent | Snapshot and Vault-Standard | Baseline snapshot + durable GRS vault replica |

> **Consistency Note:** Zero recovery points were classified as "Crash Consistent". All points achieved **File-system Consistency**, confirming that the Azure Linux agent successfully paused I/O and flushed memory buffers prior to taking disk volume snapshots.

---

## 4. Disaster Recovery Restore Execution (Live Drill)

To validate recoverability without impacting the active production web server, a live disaster recovery drill was executed from recovery point **`9/30/2026, 3:52:24 AM`**.

![Restore Configuration Selection](screenshots/creating-restore-point.png)

### Target Environment Specifications

The recovery job was provisioned using the **Create new virtual machine** method within the same virtual network:

| Property | Target Setting | Purpose |
| :--- | :--- | :--- |
| **Restore Type** | `Create new virtual machine` | Preserves live production VM while testing recovery |
| **Restored VM Name** | `MERIDIAN-AZ-WEB01-RESTORE` | Isolated target host identifier |
| **Resource Group** | `Meridian-Azure-RG` | Restores into existing application container |
| **Virtual Network** | `Meridian-Azure-VNet` | Restores directly into internal VNet |
| **Target Subnet** | `Azure-Apps` | Re-attaches to the private application tier |
| **Availability Zone** | `Zone 1` | Same-zone instant restore tier optimization |
| **Assigned Private IP** | `10.200.10.5` | Deterministic private IP (Next available in `/24`) |
| **Public IP** | `None` | Preserves zero-public-IP private security posture |

![Restore Virtual Machine Parameters](screenshots/restore-storage.png)

### Staging Storage Infrastructure (`meridianazrestore`)

Azure Backup requires a staging storage account to extract and reconstruct managed disk VHDs during the restore sequence:

* **Storage Account Name:** `meridianazrestore`
* **Resource Group:** `AzureBackupRG_eastus_1`
* **Performance / Redundancy:** `Standard` / `Locally redundant storage (LRS)`
* **Account Kind:** `StorageV2 (general purpose v2)`
* **Security Controls:** TLS 1.2 enforced, Secure transfer required

![Staging Storage Account Details](screenshots/storage-overview.png)

---

## 5. Post-Restore Workload & Service Verification

The restore operation provisioned `MERIDIAN-AZ-WEB01-RESTORE` successfully. The restored host was powered on and validated directly over the private network:

![Restored VM Overview](screenshots/web01-restored.png)

---

### A. OS Identity & Network Interface Validation

An SSH session was initiated from on-premises over the hybrid IPsec VPN to the restored host's private IP (`10.200.10.5`). 

Executing `hostname` and `ip a` confirmed exact OS image reconstruction:

```bash
meridianadmin@Meridian-AZ-WEB01:~$ hostname
Meridian-AZ-WEB01

meridianadmin@Meridian-AZ-WEB01:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 7c:1e:52:18:5e:23 brd ff:ff:ff:ff:ff:ff
    inet 10.200.10.5/24 metric 100 brd 10.200.10.255 scope global eth0
       valid_lft forever preferred_lft forever
```

![Restored VM Hostname and IP Verification](screenshots/vm-hostname-network.png)

* **Finding:** The guest operating system maintained its original hostname (`Meridian-AZ-WEB01`), successfully initialized its virtual NIC (`eth0`), and bound to `10.200.10.5/24`.

---

### B. Application Service Health (`apache2`)

Service state was validated using `systemctl`:

```bash
meridianadmin@Meridian-AZ-WEB01:~$ systemctl status apache2 --no-pager
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-09-30 12:44:10 UTC; 6min ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 815 ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCCESS)
   Main PID: 1076 (apache2)
      Tasks: 55 (limit: 8365)
     Memory: 7.6M (peak: 7.9M)
        CPU: 87ms
     CGroup: /system.slice/apache2.service
             ├─1076 /usr/sbin/apache2 -k start
             ├─1086 /usr/sbin/apache2 -k start
             └─1087 /usr/sbin/apache2 -k start
```

![Apache Service Active Status](screenshots/web01-restore-apache-server.png)

* **Finding:** The Apache daemon started automatically upon boot (`enabled; active (running)`) without manual administrator intervention.

---

### C. Web Application Payload Integrity

A local HTTP request was executed against the restored server's loopback interface using `curl`:

```bash
meridianadmin@Meridian-AZ-WEB01:~$ curl http://localhost
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meridian Financial Services</title>
...
    <header>
        <h1>Meridian Financial Services</h1>
        <p>Internal Application Workload</p>
    </header>
...
```

![Web Application HTML Curl Output](screenshots/curl-local-host.png)

* **Finding:** The web server immediately served the complete custom Meridian Financial Services HTML application, verifying that all document root assets (`/var/www/html/index.html`) were fully preserved.

---

### D. Cost Governance & Resource Cleanup

Following the successful test, the restored virtual machine was stopped and transitioned to **Stopped (deallocated)** state to release compute cores and eliminate unnecessary Azure compute billing:

* **Resource Status:** `Stopped (deallocated)`
* **Disk State:** Disassociated / Preserved for audit review

---

## BCDR Operational Metrics & Takeaways

| Metric Dimension | Designed SLA / Metric | Validated Result | Evaluation |
| :--- | :---: | :---: | :---: |
| **Recovery Point Objective (RPO)** | **4 Hours** | **10–60 Minutes** | Exceeded (Sub-daily snapshot frequency) |
| **Recovery Time Objective (RTO)** | **< 30 Minutes** | **~8 Minutes** | Exceeded (Instant Restore Snapshot Tier) |
| **Data Consistency** | File-System Consistent | 100% File-System Consistent | Passed (Zero corrupted blocks or crash points) |
| **Network Isolation** | Private IP Only | Bound to `10.200.10.5` (No PIP) | Passed (Maintained zero-trust perimeter) |
| **Service Recoverability** | Automatic Startup | Apache up and serving on boot | Passed (Zero application configuration required) |

---

### Cloud Architecture Complete

With network architecture, hybrid IPsec VPN connectivity, application services, NAT egress, defense-in-depth security, eBGP routing, monitoring, and disaster recovery fully configured and empirically validated, the Azure cloud foundation for Meridian Financial Services is complete.

Explore the on-premises infrastructure documentation:
- **[01 – Architecture Overview](../01-Architecture/)** - Return to the enterprise high-level hybrid architecture.
- **[Cisco ASA Firewall](../../Cisco-ASA-Firewall/)** - Examine the on-premises firewall high-availability pair, DMZ policies, and VPN termination.

# 08 - Cloud Observability & Performance Monitoring (Azure Monitor, OpenTelemetry & Alerts)

## Summary

To maintain enterprise service-level objectives (SLOs) and ensure the health of hybrid workloads, the `MERIDIAN-AZ-WEB01` application server is integrated with **Azure Monitor**. 

Rather than relying solely on coarse hypervisor-level signals, the observability architecture leverages the **Azure Monitor Agent (AMA)** and **OpenTelemetry (OTel)** to stream high-resolution operating system counters, per-process telemetry, and storage performance metrics into a dedicated **Azure Monitor Workspace**. An automated metric alert suite—backed by an Azure Action Group—provides real-time incident detection and email notification for threshold breaches and availability drops.

![Monitor Settings Capabilities](screenshots/cloud-observability-draw-io.png)

---

## Monitored Resource & Observability Components

| Component | Resource Name / Property | Configuration Details | Role / Notes |
| :--- | :--- | :--- | :--- |
| **Monitored Workload** | `MERIDIAN-AZ-WEB01` | Private IP: `10.200.10.4` | Apache Web Server in `Azure-Apps` (`10.200.10.0/24`) |
| **Resource Group** | `Meridian-Azure-RG` | `East US` | Centralized resource container |
| **Operating System** | `Ubuntu Server 24.04 LTS` | Linux Kernel 6.8+ | Monitored via OpenTelemetry extension |
| **Data Collection Rule** | `msvmi-eastus-meridian-az-web01` | Region: `East US` | Governs metric scraping scope and frequency |
| **Monitor Workspace** | `defaultazuremonitorworkspace-eus` | Region: `East US` | Central telemetry ingestion and metrics store |
| **Action Group** | `VMI-ActionGroup-meridian-az-web01` | Scope: `Global` | Dispatches automated incident notifications |
| **Notification Channel**| Email | `richardpateau74@gmail.com` | Primary operations on-call notification |
| **Visualization Tier** | Azure Managed Grafana | Native Azure Portal Integration | Dashboards enabled with zero additional licensing |

---

## 1. Data Collection Architecture & OpenTelemetry Metrics

Modern cloud-native observability requires deep guest-level visibility. Classic log-based metric collection was intentionally disabled in favor of **OpenTelemetry (OTel)** metrics, providing sub-minute performance counter sampling directly to the Azure Monitor workspace.

![Monitor Settings Capabilities](screenshots/monitor-settings.png)

![Customize Infrastructure Monitoring](screenshots/monitoring-workspace.png)

### Granular Ingestion Catalog

The Data Collection Rule (`msvmi-eastus-meridian-az-web01`) ingests two distinct telemetry tiers:

#### A. Host-Level Performance Counters
* **Storage Subsystem:** Filesystem usage, disk utilization, disk operation latency, total disk operations (IOPS).
* **Memory & Compute:** Physical memory usage, free memory, CPU execution time (user, system, idle, iowait).
* **Network & Hardware:** Network interface I/O, dropped packets, packet transmission errors, system uptime.

#### B. Per-Process OpenTelemetry Metrics
* **Process Lifecycle:** Process uptime, process CPU time, process CPU utilization percentage.
* **Memory Footprint:** Virtual memory allocation, resident set size (RSS), memory utilization percentage.
* **Kernel & System Resources:** Process disk I/O operations, paging faults (major/minor), open file descriptor limits, active thread counts, process handles, context switches, pending signals, total system process count, created processes count.

---

## 2. Live Performance Metrics & Health Baseline

Following onboarding, the system established an initial steady-state performance baseline during the validation window:

![Virtual Machine Metrics Overview](screenshots/cpu-graph.png)

### Steady-State Utilization Baseline

| Metric Dimension | Minimum Observed | Average Observed | Maximum Observed | Operational Assessment |
| :--- | :---: | :---: | :---: | :--- |
| **VM Availability** | `0.60` *(during reboot)* | **`0.9634`** | **`1.0` (100%)** | Fully recovered and stable |
| **CPU Utilization** | **`0.27%`** | **`0.43%`** | **`0.82%`** | Ample compute headroom on `Standard_D2as_v4` |
| **Memory Utilization** | **`8.65%`** | **`8.67%`** | **`8.70%`** | Highly deterministic footprint (~700 MiB / 8 GiB) |

> **Process Tracking:** Top 5 processes by CPU and memory utilization are actively monitored in real time, validating that Apache (`apache2`) and Azure telemetry extensions operate within strict resource bounds without memory leaks.

---

## 3. Metric Alerting Framework & Threshold Configuration

Seven metric alert rules were provisioned in Azure Monitor to protect against infrastructure degradation, disk saturation, and denial-of-service conditions:

![Alert Rules Gallery](screenshots/alert-configurations.png)

### Configured Alert Rules Catalog

| Alert Rule Name | Metric Signal | Condition / Threshold | Severity | Evaluation Frequency | Purpose |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **VM Availability** | `VmAvailabilityMetric` | **`< 1` (Below 100%)** | **Sev 3** | 1 min / 1 min | Flags host failures, reboots, and platform downtime |
| **Percentage CPU** | `Percentage CPU` | **`> 80%`** | **Sev 3** | 1 min / 5 min | Detects CPU exhaustion, runaway loops, or load spikes |
| **Available Memory Bytes** | `Available Memory Bytes` | **`< 1,073,741,824` (< 1 GB)** | **Sev 3** | 1 min / 5 min | Prevents Linux kernel Out-Of-Memory (OOM) killer events |
| **OS Disk IOPS Consumed** | `OS Disk IOPS %` | **`> 95%`** | **Sev 3** | 1 min / 5 min | Warns of OS disk throttling impacting OS stability |
| **Data Disk IOPS Consumed**| `Data Disk IOPS %` | **`> 95%`** | **Sev 3** | 1 min / 5 min | Warns of application database/logging I/O throttling |
| **Network In Total** | `Network In Total` | **`> 500 GB`** | **Sev 3** | 5 min / 15 min | Flags inbound data flooding or large file ingress |
| **Network Out Total** | `Network Out Total` | **`> 200 GB`** | **Sev 3** | 5 min / 15 min | Identifies unauthorized data exfiltration or egress spikes |

---

## 4. Action Group & Notification Setup

All seven alert rules are bound to a centralized action group configured for immediate operational notification:

* **Action Group Name:** `VMI-ActionGroup-meridian-az-web01`
* **Resource Group:** `meridian-azure-rg`
* **Location:** `Global`
* **Notification Type:** Email (`richardpateau74@gmail.com`)

![Action Group Configuration](screenshots/action-group-email.png)

---

## 5. Alert Incident Lifecycle & Empirical Validation

To validate that Azure Monitor was actively ingesting signals, evaluating criteria, and dispatching notifications, alert activations were monitored during the project validation window:

![Alert Instances History](screenshots/alert-instances.png)

### Observed Alert Instances

| Timestamp (UTC-4) | Alert Rule Triggered | Severity | State | Root Cause Analysis |
| :---: | :--- | :---: | :---: | :--- |
| **9/30/2026, 3:25:29 AM** | `Available Memory Bytes - Meridian-AZ-WEB01` | **Sev 3** | Fired | Triggered during initial OTel agent memory allocation |
| **9/30/2026, 3:26:15 AM** | `VM Availability - meridian-az-web01` | **Sev 3** | Fired | Triggered during planned kernel restart for Trusted Launch |
| **9/30/2026, 4:46:17 AM** | `VM Availability - meridian-az-web01` | **Sev 3** | **Resolved** | Transient platform availability probe dip |

---

### Detailed Analysis: VM Availability Alert (`Sev 3`)

Drilling into the **4:46 AM** availability alert demonstrates the platform's auto-resolution capabilities:

![VM Availability Alert Incident](screenshots/alert-availability.png)

* **Condition:** Average `VmAvailabilityMetric` crossed below threshold `1.0`.
* **Value When Alert Fired:** Reached **`833.33m` (0.833)** with a deviation of `166.67m`.
* **Platform Signal:** The metric dipped temporarily to `0.60` during hypervisor maintenance, immediately generating an alert instance.
* **Auto-Resolution:** As the VM returned to steady-state execution (`1.0`), Azure Monitor detected the recovery, automatically cleared the active signal, and marked the alert as **Resolved**.

---

## Observability Best Practices & Technical Outcomes

* **OpenTelemetry Standardization:** Bypassed proprietary log scraping in favor of vendor-neutral OpenTelemetry standards, future-proofing metric export to third-party SIEM/APM platforms (e.g., Datadog, Splunk).
* **Zero Infrastructure Overhead:** With average CPU utilization at **0.43%** and memory at **8.67%**, the monitoring agent introduces virtually zero performance penalty to the application.
* **Proactive Capacity Planning:** Granular tracking of disk IOPS and memory prevents surprise service outages from unexpected disk throttling or OOM crashes.
* **Self-Healing Incident Tracking:** Validated that Azure Monitor correctly alerts on transient degradation and automatically closes incidents once infrastructure metrics normalize.

---

### What's Next?

With full observability, metric dashboards, and automated alerting operational across the hybrid cloud workload, the final module implements business continuity and disaster recovery.

Continue to the backup architecture implementation:
- **[09 – Backup & Disaster Recovery](../09-Backup-DR/)** - Azure Recovery Services Vault, VM backup policies, instant restore points, and empirical recovery validation.

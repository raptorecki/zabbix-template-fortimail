# Zabbix Template for Fortinet FortiMail (SNMP)

This is a comprehensive Zabbix template for monitoring **Fortinet FortiMail** email security appliances. It is a hybrid template that leverages standard `MIB-2` for reliable network interface/uptime monitoring and the proprietary `FORTINET-FORTIMAIL-MIB` for device-specific health and mail queue logic.

## Features

### 1. FortiMail Specific Metrics
* **Mail Queue Health:** Monitors the **Deferred Mail Queue** size. A high number of deferred messages often indicates delivery issues or being blacklisted.
* **System Resources:**
    * **CPU Usage:** Current CPU utilization with tiered alerting (Warning/Critical).
    * **Memory Usage:** Current memory utilization.
    * **Session Count:** Monitoring of active IP sessions.
* **Device Inventory:**
    * **Operation Mode:** Detects if the unit is running in Gateway, Transparent, or Server mode.
    * **System Details:** Model Number, Serial Number, and Firmware Version.

### 2. Network & OS Metrics (Auto-Discovery)
* **Network Interfaces:** Auto-discovery of all physical and logical interfaces (e.g., `port1`, `port2`) via standard `IF-MIB`.
    * **Traffic:** Incoming/Outgoing traffic (Bits/sec).
    * **Errors:** Incoming/Outgoing packet errors.
    * **Status:** Operational Status (Up/Down).
* **IP Address Table:** Auto-discovery of IP addresses and Subnet Masks assigned to interfaces using `ipAddrTable`.
* **System Health:**
    * **Uptime:** Tracks system uptime with reboot detection.
    * **Location & Contact:** SNMP configuration details.

## Requirements

1.  **Zabbix Version:** 6.0 or newer (Template uses `UUIDv4` strict format).
2.  **SNMP:** SNMPv2c must be enabled on the FortiMail interface.
3.  **View Access:** The SNMP user/community must have access to:
    * The Standard MIB-2 tree (`1.3.6.1.2.1`)
    * The Fortinet Enterprise tree (`1.3.6.1.4.1.12356`)

## Macros & Thresholds

| Macro | Default | Description |
| :--- | :--- | :--- |
| `{$SNMP_COMMUNITY}` | public | SNMP Community String. |
| `{$FORTIMAIL.CPU.WARN}` | 75 | Warning threshold (%) for CPU usage. |
| `{$FORTIMAIL.CPU.CRIT}` | 90 | Critical threshold (%) for CPU usage. |
| `{$FORTIMAIL.MEM.CRIT}` | 90 | Critical threshold (%) for Memory usage. |
| `{$FORTIMAIL.QUEUE.WARN}` | 50 | Warning threshold for the number of emails in the Deferred Queue. |

## Triggers (Alerts)

### Availability & Health
* **FortiMail has been rebooted:** Triggers if system uptime is less than 10 minutes.
* **Interface Down:** Alerts if a discovered network interface (e.g., `port1`) changes status to DOWN.

### Performance & Resources
* **High CPU utilization:**
    * **Warning:** CPU > `{$FORTIMAIL.CPU.WARN}`% for 5 minutes.
    * **Critical:** CPU > `{$FORTIMAIL.CPU.CRIT}`% for 5 minutes.
* **High Memory utilization:** Critical alert if Memory usage > `{$FORTIMAIL.MEM.CRIT}`%.

### Mail Delivery
* **High number of deferred emails:** Triggers if the deferred mail queue exceeds `{$FORTIMAIL.QUEUE.WARN}` items for 15 minutes. This prevents alerts on momentary spikes but catches persistent delivery failures.

## Installation

1.  Download the `template_fortimail_snmp.yaml` file.
2.  Log in to your Zabbix Frontend.
3.  Go to **Configuration** > **Templates**.
4.  Click **Import** in the top right corner.
5.  Select the YAML file and click **Import**.
6.  Create a new **Host** for your FortiMail appliance.
    * Add an **SNMP Interface** (Port 161).
    * Set the **SNMP Community** macro (`{$SNMP_COMMUNITY}`).
7.  Link the template `FortiMail Email Security Appliance SNMP` to the host.
8.  Wait for discovery rules to run (default frequency is 1 hour).

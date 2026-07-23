# Standard Operating Procedure: Onboarding Hosts to Zabbix Monitoring System

## 1. Title
**Onboarding Enterprise Infrastructure Hosts (Network Switches, Servers, and Storage) to Zabbix Monitoring System**

## 2. Purpose
This Standard Operating Procedure (SOP) provides step-by-step instructions for adding network switches (HPE, Aruba, Cisco), physical rackmount servers (HPE ProLiant DL series, Dell PowerEdge series), and scale-out enterprise storage (Dell EMC Isilon / PowerScale) into the central Zabbix Monitoring Platform for real-time telemetry, performance graphing, and proactive incident alerting.

## 3. Audience
- Systems Administrators and Infrastructure Engineers
- Network Operations Center (NOC) Engineers
- IT Support Specialists & On-Call System Operators

## 4. Prerequisites
- **Admin Access to Zabbix Web Portal** (Zabbix 6.0 LTS / 7.0 LTS or newer).
- Target device configured with static IPv4 address reachable from Zabbix Server/Proxy over the internal network.
- **SNMP Community String** (`v2c` or `v3` credentials) configured on target switches and storage arrays.
- **Out-of-Band Management (OOBM)** credentials (iLO 5/6 for HPE ProLiant, iDRAC 8/9 for Dell PowerEdge).
- **Zabbix Agent 2** installed on host OS (for OS-level server telemetry).

## 5. Basic Knowledge
- **Zabbix**: Enterprise open-source monitoring platform that collects performance metrics from hardware, operating systems, and network services.
- **SNMP (Simple Network Management Protocol)**: Standard protocol used to monitor network devices, storage systems, and hardware chassis without requiring agent software installation.
- **Low-Level Discovery (LLD)**: Automated Zabbix feature that automatically discovers network interfaces, disk volumes, physical power supplies, and CPU cores on target devices.
- **Out-of-Band Management (iLO / iDRAC)**: Dedicated management processors built into HPE and Dell enterprise servers that allow remote hardware health monitoring (power, thermals, RAID array integrity) independently of the main operating system.

## 6. Workflow Overview
```mermaid
graph TD
    A["Start: New Infrastructure Device Provisioned"] --> B{"Determine Host Category"}
    B -->|"Network Switch: HPE / Aruba / Cisco"| C["Configure SNMP v2c/v3 on Switch CLI"]
    B -->|"Physical Server: HPE DL / Dell"| D["Enable iLO/iDRAC Redfish/SNMP and Install Zabbix Agent"]
    B -->|"Storage: Dell EMC Isilon"| E["Enable SNMP Service in OneFS Web Admin"]
    C --> F["Log into Zabbix Web Portal"]
    D --> F
    E --> F
    F --> G["Navigate to Configuration -> Hosts -> Create Host"]
    G --> H["Enter Hostname, Groups, and SNMP/Agent Interface IPs"]
    H --> I["Link Official Zabbix Hardware Template"]
    I --> J["Set Host Macro: SNMP_COMMUNITY"]
    J --> K["Save Host and Verify Green Status Badge"]
    K --> L["Verify Latest Data and Automated Triggers"]
```

## 7. Step-by-Step Guide

---

### Step 1: Pre-configure Target Hardware Interfaces

#### A. Network Switches (Cisco IOS / HPE Comware / Aruba CX)
1. SSH into the switch CLI using administrator credentials.
2. Enable SNMP v2c read-only community:
   - **Cisco IOS**:
     ```text
     snmp-server community MyCompanySNMP RO
     ```
   - **Aruba CX / HPE ProCurve**:
     ```text
     snmp-server community MyCompanySNMP
     ```
3. Ensure network firewalls permit **UDP port 161** traffic between the Zabbix Server/Proxy IP and the switch management IP.

#### B. Physical Rack Servers (HPE ProLiant DL360/DL380 & Dell PowerEdge R640/R740)
1. **Out-of-Band Hardware Monitoring (iLO / iDRAC)**:
   - Log into HPE iLO or Dell iDRAC web console.
   - Navigate to **Network** → **SNMP Settings**.
   - Enable SNMP Service, set port to `161`, and define Read Community (`MyCompanySNMP`).
2. **Operating System Telemetry (Zabbix Agent 2)**:
   - Install `zabbix-agent2` package on server OS (Linux/Windows).
   - Edit configuration file (`/etc/zabbix/zabbix_agent2.conf`):
     ```ini
     Server=192.168.10.50        # IP of Zabbix Server/Proxy
     ServerActive=192.168.10.50
     Hostname=srv-db-01.company.local
     ```
   - Start and enable agent service:
     ```bash
     sudo systemctl enable --now zabbix-agent2
     ```

#### C. Scale-Out Storage (Dell EMC Isilon / PowerScale)
1. Log into OneFS Web Administration interface.
2. Navigate to **Cluster Management** → **General Settings** → **SNMP**.
3. Check **Enable SNMP Service**.
4. Add Read Community string `MyCompanySNMP`.
5. Save settings. Ensure Cluster Management IP is accessible from Zabbix Server on UDP port `161`.

---

### Step 2: Add Host in Zabbix Web Portal

1. Open browser and log into Zabbix: `https://zabbix.company.local`.
2. Go to **Configuration** → **Hosts** → Click **Create host** button (top right).
3. On the **Host** tab, fill out the parameters:
   - **Host name**: Enter official FQDN (e.g., `sw-core-aruba-01.company.local`).
   - **Visible name**: Friendly display name (e.g., `Core Switch - Aruba 6300M (Rack 02)`).
   - **Templates**: Search and select template based on device type:
     - *Aruba Switch*: `Aruba CX SNMP` or `HPE Enterprise Switch SNMP`
     - *Cisco Switch*: `Cisco IOS SNMP`
     - *HPE ProLiant DL*: `HPE iLO SNMP` AND `Linux by Zabbix agent`
     - *Dell Server*: `Dell iDRAC SNMP` AND `Windows by Zabbix agent`
     - *Dell EMC Isilon*: `Dell EMC Isilon SNMP`
   - **Host groups**: Select `Templates/Network switches`, `Templates/Server hardware`, or `Templates/Storage`.
   - **Interfaces**:
     - Click **Add** → Choose **SNMP** for Switches/Storage/iLO/iDRAC (Port `161`). Enter Target IP.
     - Click **Add** → Choose **Agent** for OS monitoring (Port `10050`). Enter Target IP.
4. On the **Macros** tab:
   - Click **Inherited and host macros**.
   - Set Macro `{$SNMP_COMMUNITY}` = `MyCompanySNMP`.
5. Click **Add** button at the bottom.

---

## 8. Expected Result
- The host is added to the Zabbix Hosts inventory.
- Within 1 to 3 minutes, the **SNMP** or **ZBX** indicator badge next to the host turns **GREEN** in the Zabbix Hosts table.

---

## 9. Verification
1. Navigate to **Monitoring** → **Hosts**.
2. Locate the host and verify the green status badge.
3. Click on the host name → Select **Latest data**.
4. Verify data points are actively populating:
   - *Switches*: Network port status, incoming/outgoing traffic graphs (bits/sec), fan speeds.
   - *Servers*: Physical disk health state, power supply unit status, CPU load averages.
   - *Isilon Storage*: Node status, aggregate cluster capacity, IFS disk pool utilization.

---

## 10. Common Errors
- **Red SNMP Status Badge (`Timeout while connecting to 192.168.x.x:161`)**:
  - *Cause*: SNMP service disabled on target device, community string mismatch, or network firewall blocking UDP 161.
- **Red ZBX Status Badge (`Connection refused`)**:
  - *Cause*: Zabbix Agent 2 service stopped on target OS, or TCP 10050 blocked by OS local firewall (Windows Firewall / `ufw` / `firewalld`).

---

## 11. Troubleshooting
1. **Test SNMP connectivity directly from Zabbix Server CLI**:
   Run `snmpwalk` command to verify target device response:
   ```bash
   snmpwalk -v2c -c MyCompanySNMP 192.168.10.100 1.3.6.1.2.1.1.1
   ```
   *If this command times out, check network routing, ACLs, and switch SNMP configuration.*
2. **Test Zabbix Agent responsiveness**:
   Run `zabbix_get` command from Zabbix Server CLI:
   ```bash
   zabbix_get -s 192.168.10.101 -p 10050 -k agent.ping
   ```
   *Expected Output: `1`*.

---

## 12. FAQ
- **Q: How long does Zabbix take to discover all switch interfaces or Isilon storage pools?**
  - *A: Low-Level Discovery (LLD) rules run on a schedule (typically every 1 hour). To force immediate discovery, go to Configuration -> Hosts -> Discovery rules -> Select all -> Click 'Execute now'.*
- **Q: Can I monitor Dell iDRAC and HPE iLO without installing OS agents?**
  - *A: Yes. iLO and iDRAC provide full hardware health monitoring (power, thermal, disk failures) out-of-band via SNMP/Redfish without needing any software inside the OS.*

---

## 13. Checklist
- [ ] Target IP address configured and pingable from Zabbix Server/Proxy.
- [ ] SNMP v2c/v3 configured on switch / Isilon / iLO / iDRAC.
- [ ] Zabbix Agent 2 installed on server OS (if monitoring OS metrics).
- [ ] Firewall port UDP 161 (SNMP) and TCP 10050 (Agent) opened.
- [ ] Host added in Zabbix UI with correct interface type and IP.
- [ ] Official Zabbix hardware template linked.
- [ ] Host Macro `{$SNMP_COMMUNITY}` defined.
- [ ] Host status indicator badge verified **GREEN**.
- [ ] Latest data validated under Monitoring tab.

---

## 14. References
- [Zabbix Official Documentation: Host Setup](https://www.zabbix.com/documentation/current/en/manual/config/hosts)
- [Official Zabbix Integrations & SNMP Templates](https://www.zabbix.com/integrations)
- [Dell EMC Isilon OneFS Administration Guide](https://www.dell.com/support)

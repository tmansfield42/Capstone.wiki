### Overview
This page contains the draft architecture and methodology for the Cyber Risk Scoring Model. The goal of this model is to translate raw network and device data collected by our Raspberry Pi scanning appliance into a standardized, compliance-friendly risk score suitable for cyber-insurance evaluations.
The model is designed to support frameworks such as HIPAA, NIST CSF, and general best-practice controls.

### *This Risk Model is a work in progress corrected calculations and scaling subject to change as we proceed further*

### *[Examples of Risk Model](https://github.com/tmansfield42/Capstone/wiki/Risk-Model-Examples)*

### Objectives

* Provide a **repeatable, transparent scoring method** for small–medium business networks
* Detect and evaluate risks across:
    * Network exposure
    * Device vulnerabilities
    * Configuration weaknesses
    * IoT security gaps
    * Policy & compliance misalignment
* Output a **single unified score** + a detailed breakdown of risk factors
* Act as the backend for a dashboard


| Risk Component / Sub-score        | Weight of Final Score | Scoring Rules / Notes |
|----------------------------------|------------------------|------------------------|
| **Ports Risk (Network Exposure)** | **30%** | - High-risk ports: −10 to −20 each (Telnet 23, FTP 21, RDP 3389, VNC 5900, SMB 445, NetBIOS 139, rlogin/rsh 512/513, exposed DB ports, SSH w/ password login) <br> - Medium-risk ports: −5 each (HTTP 80, mDNS, UPnP, SIP 5060, RTSP 554, printing 9100) <br> - Low-risk ports: −1 each <br> - Output normalized to 0–100 |
| **Vulnerability Risk** | **25–30%** | - Critical vulns: −25 each (SMBv1, SSL/TLS 1.0, Telnet, FTP, unknown OS + high-risk ports, end-of-life OS) <br> - Medium vulns: −10 each (outdated SSH, outdated Apache/OpenSSH/PHP) <br> - Low vulns: −3 each <br> - Output normalized to 0–100 |
| **Device Risk** | **15%** | - High-risk devices: −15 each (IP cameras, smart TVs, IoT hubs, unknown vendors, consumer routers, smart plugs, smart lights, thermostats) <br> - Critical-role devices w/ issues: double penalty (e.g., EMR servers, medical devices, printers) <br> - Low-risk devices: −2 each <br> - Output normalized to 0–100 |
| **Network Hygiene Risk** | **15%** | - Flat network: −25 <br> - >15 broadcast/multicast devices: −10 <br> - DNS uses ISP resolver: −5 <br> - Duplicate hostnames: −3 <br> - UPnP enabled: −10 <br> - Output normalized to 0–100 |
| **Behavioral Risk (Traffic/Logs)** | **10%** | - Critical anomalies: −20 each (cleartext passwords, brute force attempts, suspicious DNS, C2-like beaconing) <br> - Medium anomalies: −10 each (excessive ARP, strange ports, large SMB/FTP transfers) <br> - Low anomalies: −3 each (protocol weirdness, noisy mDNS) <br> - Output normalized to 0–100 |
| **HIPAA Compliance Modifier** | **±0–20% adjustment** | - Major violations: −20% (unencrypted PHI traffic, exposed medical devices, no segmentation, legacy OS on PHI systems) <br> - Medium violations: −10% (outdated firmware, insecure DNS, no monitoring) <br> - Positive compliance: +5% to +10% for strong practices |



# Categories of Risk to Measure

* Network Exposure Risk (ports services vulnerabilities /services)
* IoT Device Risk (default cred, insecure protocols, unknown devices on network) 
* Asset Inventory Risk (unknown devices, shadow IT (using services such as dropbox that might not be allowed on the network) compliance) 
* Traffic / Behavior Risk (logs from Zeek) 
* Segmentation Risk ( only one subnet or bad subneting) 
* Configuration Risks Patch & Version Risk ( outdated firmware/software)
* Overall Network Hygiene (DNS issues , mDNS, misconfigurations) 
* Score and Standing breakdown 

## Data Input 

* Arp-scan (MAC vendor, IP mapping, device type hints) 

* Nmap ( open ports, service versions, OS guess, vulnerabilities) 

* Zeek ( protocol anomalies, traffic patterns)

* Local Scripts ( Wifi Strength hostname enumeration, TTL analysis) 


# How we calculate risk score

* **Exposure Risk** — 30%

* **Device Risk** — 20%

* **Vulnerability Risk** — 25%

* **Network Hygiene** — 15%

* **Behavioral Risk** — 10%

* **HIPAA Layer** — modifies scores ±10–15% based on violations


## Ports Risk Scoring (30%)


* **High-Risk Ports (critical)** = −10 to −20 each
    * 23 (Telnet)
    * 21 (FTP)
    * 3389 (RDP)
    * 5900 (VNC)
    * 445 (SMB)
    * 139 (NetBIOS-SSN)
    * 512/513 (rlogin/rsh)
    * 3306 (MySQL exposed)
    * 5432 (Postgres exposed)
    * 22 (SSH open with password login detected)
* **Medium-Risk Ports** = −5 each
    * HTTP (80), mDNS, UPnP, SIP (5060), RTSP (554), printing (9100)
* **Low-Risk Ports** = −1 each
    * Any port not explicitly risky.

**Normalize to 0–100**

## Vulnerability Risk Scoring (30%)

* **Critical vulnerabilities** = −25 each
    * SMBv1
    * TLS 1.0 / SSL
    * Telnet
    * Plain FTP
    * Unknown OS + high-risk open ports
    * OS detection = "Windows XP", "Windows 7", “End-of-life Linux kernel”
* **Medium** = −10 each
    * Outdated SSH versions
    * Old server software (Apache 2.2, OpenSSH <7.0, outdated PHP versions)
* **Low** = −3 each
    * Non-critical outdated software
    * Unsupported UPnP/SSDP responses


## Device Risk Scoring (15%)

Based on device type, IoT classification, and critical device roles.

* **High-risk devices** (−15 each)
    * IP cameras
    * Smart TVs
    * IoT hubs
    * Unknown manufacturer (generic MAC vendor)
    * Consumer-grade routers
    * Smart devices (plugs, lights, thermostats)
* **Critical-role devices with issues get double penalties**
    * (Printers, EMR servers, medical devices, storage devices)
    * > **Example:** RDP open on an EMR workstation → −30 instead of −15.
* **Low-risk devices** (−2 each)
    * Workstations
    * Laptops
    * Phones

**Normalize to 0–100.**

## Network Hygiene Scoring (10%)

Based on network configuration & segmentation quality.

* **Penalties:**
    * Flat network (no segmentation) → −25
    * More than 15 broadcast/multicast devices → −10
    * DNS using an ISP resolver, not secure/responsible → −5
    * Devices with duplicate hostnames → −3
    * UPnP enabled → −10

**Normalize to 0–100.**


## Behavioral Risk (Zeek) (10%)

Based on behavioral anomalies.

* **Critical** (−20 each)
    * Cleartext passwords detected
    * Brute-force attempts
    * Repeated failed logins
    * Suspicious DNS patterns
    * Beaconing behavior (C2-like)
* **Medium** (−10 each)
    * Excessive ARP traffic
    * Strange ports used
    * Large SMB/FTP transfers internal to network
* **Low** (−3 each)
    * Protocol weirdness
    * Frequent mDNS chatter

**Normalize to 0–100.**


## HIPAA Compliance Modifier (±20% final score)

This is applied after the base weighted score is calculated.
The model checks for HIPAA violations and adjusts the entire score up or down:

* **Major HIPAA Violations** (−20% total score)
    * PHI-related devices using unencrypted protocols
    * Medical devices or EMR systems with critical ports open
    * No segmentation between guest/BYOD and medical systems
    * Legacy OS on systems that may handle PHI
* **Medium Violations** (−10% total score)
    * Outdated firmware on medical/administrative devices
    * No DNS security
    * No logging/monitoring detected
* **Positive Adjustments** (+5% to +10%)
    * Proper segmentation
    * All medical/clinical devices using encrypted protocols
    * No high-risk ports
    * Modern software/firmware everywhere

> HIPAA makes the model behave like a compliance-aware risk engine, not just a technical scan.
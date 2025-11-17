### Overview
This page contains the draft architecture and methodology for the Cyber Risk Scoring Model. The goal of this model is to translate raw network and device data collected by our Raspberry Pi scanning appliance into a standardized, compliance-friendly risk score suitable for cyber-insurance evaluations.
The model is designed to support frameworks such as HIPAA, NIST CSF, and general best-practice controls.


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


## Categories of Risk to Measure

* Network Exposure Risk (ports services vulnerabilities /services)
* IoT Device Risk (default cred, insecure protocols, unknown devices on network) 
* Asset Inventory Risk (unknown devices, shadow IT (using services such as dropbox that might not be allowed on the network) compliance) 
* Traffic / Behavior Risk (logs from Zeek) 
* Segmentation Risk ( only one subnet or bad subneting) 
* Configuration Risks Patch & Version Risk ( outdated firmware/software)
* Overall Network Hygiene (DNS issues , mDNS, misconfigurations) 
* Score and Standing breakdown 


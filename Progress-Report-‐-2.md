###  Progress Report ‐ 2   Script Development

This week focused on building out our experimental environment and beginning data collection script development.
We began development on a very basic version of the script we will be using to collect data, parse nmap scripts and output results as a formatted JSON file to create the risk report. 

* Created Python script to execute and parse Nmap scans
* Developed service version fingerprinting module
* Built JSON formatter for scan results
* Installed and configured router with default credentials for testing
* Tested scripts against experimental environment


We also started development of the testing environment <br>
Experimental Environment Details: <br>

* 1x Raspberry Pi 5 (16GB RAM) - Scanner/Probe
* 1x Windows 10 Workstation - Test target with SMB shares
* 1x Ubuntu Linux Server - Running Apache 2.4.49, OpenSSH 8.2
* 1x TP-Link Managed Switch (8-port)
* 1x Router configured with WPA2 and weak admin credentials



### Progress Report 2: Environment Setup 

Devices Configured:

* Raspberry Pi 5 (10.0.1.2) - Scanner
* Windows 10 Pro (10.0.1.10) - Test target
* Ubuntu Server 22.04 (10.0.1.3) - Web server
* Wyze Cam v3 (10.0.1.15) - IoT device
* TP-Link Router + 8-port managed switch

Windows 10 Workstation (10.0.1.10) <br>
Intentional Misconfigurations:

* SMB guest access enabled (\\10.0.1.10\CompanyFiles) (In Progress)
* No password on shared folders
* Windows updates paused (21H2 build)
* RDP enabled, firewall allowing 139/445/3389

Running Services:

* SMB/CIFS (file sharing)
* RDP (Remote Desktop)
* WinRM

Test Result: Successfully connected to Windows workstation Pi 

***

Ubuntu Server (10.0.1.3)
Apache 2.4.49 - Vulnerable Version

Apache Misconfigs:

* Directory listing enabled (Options +Indexes)
* ServerSignature exposed
* No HTTPS (port 80 only)
* Symlinks allowed

Test network fully operational. All intentional vulnerabilities validated and detectable. Need to finish setup of SMD other than that Ready to begin probe development
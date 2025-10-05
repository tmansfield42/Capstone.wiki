### Draft of Methodology & Experiments

This Capstone focuses on creating and implementing a portable, automated cyber risk assessment device built on a Raspberry Pi. The device will collect relevant information about a businesses network and IoT architecture, as such we must test out the device on a similar network. We also will need to create a Risk Model to calculate the final risk score. 
The following sections will be a model to the methodology and filled during progress reports.

***

**Experimental Environment** <br>
We will need to setup a mock environment to simulate a small-to-medium business (SMB) network with common real-world assets, misconfigurations, and IoT devices. Here we will outline what is needed for this 

* 1 Windows Workstation

* 1 Linux Host 

* 1 Business grade Router 

* 1 Network Switch 

* Web Server (Apache/Nginx) 

* 1 NAS/SMD Share (File Server) 

* IoT devices (camera,etc)

<br>

**Raspberry Pi Probe:** <br>
Outlined here will be what is needed for our Raspberry Pi Probe, along the setup and software we used. 


* **Hardware:** Raspberry Pi 5 (16gb RAM) 
* **Software:** Nmap, Masscan, Wireshark (Network & Port discovery)

    


<br>

**Pretest:** <br>
We will explain how we setup the mock environment used for testing the device. We will have set up vulnerabilities for the device to detect. 


**Data Collection** <br>
The Raspberry Pi probe will preform both passive and active reconnaissance using open-source tools and custom scripts. Here we will explain our key collection tasks along with the tools we are using.

* **Active Ports & Running Services**

* **Version Fingerprints** 

* **IoT Device Detection** 

* **Authentication Testing**

*  **TLS & Certificate Analysis** 


<br>


**Vulnerability Scanning & Scoring** <br>
The Raspberry Pi will process the collected data with known vulnerability source. The sources we will be using are outlined below 

* ExploitDB
* OSV (Open Source Vulnerability Database)
* NVD (National Vulnerability Database)
* EPSS (Exploit Prediction Scoring System)


**Risk Model** <br>
Here we will outline our risk model and how we calculate the final risk score



**Testing** <br>
Here we will outline how we will test for false positives and ensuring accuracy for things like service detection and fingerprinting. Another mock test environment may be needed for this.  



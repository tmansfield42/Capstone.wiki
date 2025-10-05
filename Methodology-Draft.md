## Draft of Methodology & Experiments

This Capstone focuses on creating and implementing a portable, automated cyber risk assessment device built on a Raspberry Pi. The device will collect relevant information about a businesses network and IoT architecture, as such we must test out the device on a similar network. The data collected form the Raspberry Pi Probe will also need to be sent to our Central Server along with being displayed on our own Web Dashboard. We also will need to create a Risk Model to calculate the final risk score. 
The following sections will be a model to the methodology and filled during progress reports.

***

### **Experimental Environment** <br>
We will need to setup a mock environment to simulate a small-to-medium business (SMB) network with common real-world assets, misconfigurations, and IoT devices. Here we will outline what is needed for this 

* 1 Windows Workstation

* 1 Linux Host 

* 1 Business grade Router 

* 1 Network Switch 

* Web Server (Apache/Nginx) 

* 1 NAS/SMD Share (File Server) 

* IoT devices (camera,etc)

<br>

### **Raspberry Pi Probe:** <br>
The goal of the Raspberry Pi Probe is to execute scans, gather host/service data, and to encrypt and send results to a central server for processing. 
Outlined here will be what is needed for our Raspberry Pi Probe, along the setup and software we used. 

* **Hardware:** Raspberry Pi 5 (16gb RAM) MicroSD card (32GB Minimum)
* **Software:** Nmap, Masscan, Wireshark (Network & Port discovery)<br>
* Python 3.x (Custom scripts data collection & encryption) 

<br>

### **Data Collection** <br>
The Raspberry Pi probe will preform both passive and active reconnaissance using open-source tools and custom scripts. Here we will explain our key collection tasks along with the tools we are using.

* **Active Ports & Running Services**

* **Version Fingerprints** 

* **IoT Device Detection** 

* **Authentication Testing**

*  **TLS & Certificate Analysis** 

Data will be structured into JSON & encrypted before transmission. 

<br>


### **Central Server (Backend)** <br>
We will need to host a central server to process the data from the Raspberry Pi Probe. Here we will outline how we will process that data and how we will setup this server.

**OS:** Ubuntu Server 22.04 LTS <br>
**Services:**
* Flask/FastAPI backend for receiving data from Pi probes.
* PostgreSQL database for storing scan results and vulnerability matches.
* Automated scripts to query NVD, OSV, and EPSS APIs.
* Report generation (PDF/HTML).

**Data Processing:**
Apart of the Central server we will need to outline how we will process the data in detail. 


<br>

### **Pretest:** <br>
We will explain how we setup the mock environment used for testing the device. We will have set up vulnerabilities for the device to detect. 



<br>

### **Vulnerability Scanning & Scoring** <br>
The Central server will process the collected data with known vulnerability source. The sources we will be using are outlined below 

* ExploitDB
* OSV (Open Source Vulnerability Database)
* NVD (National Vulnerability Database)
* EPSS (Exploit Prediction Scoring System)

<br>

### **Risk Model** <br>
Here we will outline our risk model and how we calculate the final risk score

<br>

### **Testing** <br>
Here we will outline how we will test for false positives and ensuring accuracy for things like service detection and fingerprinting. Another mock test environment may be needed for this.  
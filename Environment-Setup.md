<html><body>
<!--StartFragment--><html><head></head><body><h1>Network Infrastructure &amp; Services Configuration Guide</h1>
This is the hard-coded setup of devices and network configurations that we have **so far**. Information here will be expanded upon, modified and changed to work with larger networks and not just a single Win8 endpoint.

<h2>Table of Contents</h2>
<ol>
<li><a href="#network-overview">Network Overview</a></li>
<li><a href="#raspberry-pi---main-controller">Raspberry Pi - Main Controller</a></li>
<li><a href="#windows-8-endpoint---web-server">Windows 8 Endpoint - Web Server</a></li>
<li><a href="#router-configuration">Router Configuration</a></li>
<li><a href="#useful-scripts">Useful Scripts</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Network Overview</h2>
<p>This documentation covers a simple home/lab network configuration with basic services.</p>
<h3>Network Topology</h3>
<pre><code>┌─────────────────┐
│     Router      │
│  (Open Network) │
│   Default GW    │
└────────┬────────┘
         │
         │ 192.168.1.0/24
         │
    ─────┴─────────────────
    │                     │
    │                     │
┌───┴──────────────┐  ┌──┴─────────────────┐
│  Raspberry Pi    │  │  Windows 8 Server  │
│  (Controller)    │  │  (Apache Web)      │
│  192.168.1.142   │  │  192.168.1.143     │
└──────────────────┘  └────────────────────┘
</code></pre>
<h3>Network Details</h3>

Component | IP Address | Role | Services
-- | -- | -- | --
Router | 192.168.1.1 (typical) | Gateway | DHCP, NAT
Raspberry Pi | 192.168.1.142 | Network Controller | nmap, monitoring
Windows 8 Machine | 192.168.1.143 | Web Server | Apache HTTP 2.4.23


<p><strong>Subnet:</strong> 192.168.1.0/24<br>

<hr>
<h2>Raspberry Pi - Main Controller</h2>
<h3>System Information</h3>
<ul>
<li><strong>IP Address:</strong> <code>192.168.1.142</code></li>
<li><strong>Role:</strong> Network monitoring and scanning controller</li>
<li><strong>Key Software:</strong> nmap</li>
</ul>
<h3>Initial Setup</h3>
<h4>1. Set Static IP Address</h4>
<p>Edit the DHCP client configuration:</p>
<pre><code class="language-bash">sudo nano /etc/dhcpcd.conf
</code></pre>
<p>Add the following lines at the end:</p>
<pre><code class="language-conf">interface eth0
static ip_address=192.168.1.142/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
</code></pre>
<p>Restart networking:</p>
<pre><code class="language-bash">sudo systemctl restart dhcpcd
</code></pre>
<h4>2. Install nmap</h4>
<p>Update system and install nmap:</p>
<pre><code class="language-bash">sudo apt update
sudo apt upgrade -y
sudo apt install nmap -y
</code></pre>
<hr>
<h2>Custom Scripts</h2>

```
this is where scripts on the raspberry pi will go



```


<hr>
<h2>Windows 8 Endpoint - Web Server</h2>
<h3>System Information</h3>
<ul>
<li><strong>IP Address:</strong> <code>192.168.1.143</code></li>
<li><strong>Role:</strong> Web server</li>
<li><strong>Software:</strong> Apache HTTP Server 2.4.23</li>
</ul>
<h3>Apache Installation Guide</h3>
<h4>Step 1: Download Apache</h4>
<ol>
<li>Open your web browser</li>
<li>Navigate to: <code>https://www.apachelounge.com/download/</code></li>
<li>Download Apache 2.4.23 (Win64 or Win32 based on your system)</li>
<li>Download the Visual C++ Redistributable if prompted</li>
</ol>
<h4>Step 2: Extract and Install</h4>
<ol>
<li>Extract the downloaded ZIP file</li>
<li>Locate the <code>Apache24</code> folder inside</li>
<li>Copy the entire <code>Apache24</code> folder to <code>C:\</code> (root of C: drive)</li>
<li>Your path should be: <code>C:\Apache24</code></li>
</ol>
<h4>Step 3: Install Apache as a Service</h4>
<ol>
<li>
<p>Open <strong>Command Prompt as Administrator</strong></p>

<li>
<p>Navigate to Apache bin directory:</p>
</li>
</ol>
<pre><code class="language-cmd">cd C:\Apache24\bin
</code></pre>
<ol start="3">
<li>Install the Apache service:</li>
</ol>
<pre><code class="language-cmd">httpd.exe -k install
</code></pre>
<p>You should see: <code>Installing the 'Apache2.4' service</code></p>
<h4>Step 4: Start Apache Service</h4>
<p>Start Apache:</p>
<pre><code class="language-cmd">httpd.exe
</code></pre>

<h4>Step 5: Verify Installation</h4>
<p>Open a web browser and navigate to:</p>
<pre><code>http://localhost
</code></pre>




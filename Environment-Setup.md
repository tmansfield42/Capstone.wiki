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
<strong>Network Type:</strong> Open (No authentication)</p>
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
<p>Verify installation:</p>
<pre><code class="language-bash">nmap --version
</code></pre>
<h3>Usage Examples</h3>
<h4>Basic Network Scan</h4>
<p>Scan all devices on the local network:</p>
<pre><code class="language-bash">sudo nmap -sn 192.168.1.0/24
</code></pre>
<h4>Detailed Host Scan</h4>
<p>Scan a specific host with service detection:</p>
<pre><code class="language-bash">sudo nmap -sV -p- 192.168.1.143
</code></pre>
<h4>Quick Web Server Check</h4>
<p>Check if Apache is running on Windows machine:</p>
<pre><code class="language-bash">nmap -p 80,443 192.168.1.143
</code></pre>
<hr>
<h2>Custom Scripts</h2>
<h3>Bash Scripts</h3>
<p>Create a scripts directory:</p>
<pre><code class="language-bash">mkdir -p ~/scripts
cd ~/scripts
</code></pre>
<h4>Network Health Monitor Script</h4>
<p>Create <code>network_monitor.sh</code>:</p>
<pre><code class="language-bash">nano ~/scripts/network_monitor.sh
</code></pre>
<p>Add your custom bash scripts here:</p>
<pre><code class="language-bash">#!/bin/bash
# Network Health Monitor
# Purpose: Monitor critical hosts and services

# Configuration
HOSTS=("192.168.1.143")
LOG_FILE="$HOME/network_monitor.log"

# Function to check host
check_host() {
    local host=$1
    if ping -c 1 -W 2 $host &gt; /dev/null 2&gt;&amp;1; then
        echo "$(date '+%Y-%m-%d %H:%M:%S') - $host is UP" | tee -a $LOG_FILE
        return 0
    else
        echo "$(date '+%Y-%m-%d %H:%M:%S') - $host is DOWN" | tee -a $LOG_FILE
        return 1
    fi
}

# Main monitoring loop
echo "Starting network monitor..."
for host in "${HOSTS[@]}"; do
    check_host $host
done
</code></pre>
<p>Make it executable:</p>
<pre><code class="language-bash">chmod +x ~/scripts/network_monitor.sh
</code></pre>
<p>Run the script:</p>
<pre><code class="language-bash">~/scripts/network_monitor.sh
</code></pre>
<hr>
<h4>Port Scanner Script</h4>
<p>Create <code>port_scanner.sh</code>:</p>
<pre><code class="language-bash">nano ~/scripts/port_scanner.sh
</code></pre>
<pre><code class="language-bash">#!/bin/bash
# Simple Port Scanner
# Usage: ./port_scanner.sh &lt;target_ip&gt;

TARGET=${1:-192.168.1.143}
COMMON_PORTS=(21 22 23 25 53 80 110 143 443 3306 3389 5900 8080)

echo "Scanning common ports on $TARGET..."
echo "=================================="

for port in "${COMMON_PORTS[@]}"; do
    timeout 1 bash -c "echo &gt;/dev/tcp/$TARGET/$port" 2&gt;/dev/null &amp;&amp; \
        echo "Port $port: OPEN" || \
        echo "Port $port: CLOSED"
done
</code></pre>
<p>Make executable and run:</p>
<pre><code class="language-bash">chmod +x ~/scripts/port_scanner.sh
./port_scanner.sh 192.168.1.143
</code></pre>
<hr>
<h3>Python Scripts</h3>
<h4>Prerequisites</h4>
<p>Install Python 3 and pip (if not already installed):</p>
<pre><code class="language-bash">sudo apt install python3 python3-pip -y
</code></pre>
<p>Create Python scripts directory:</p>
<pre><code class="language-bash">mkdir -p ~/scripts/python
cd ~/scripts/python
</code></pre>
<hr>
<h4>Network Scanner Python Script</h4>
<p>Create <code>network_scanner.py</code>:</p>
<pre><code class="language-bash">nano ~/scripts/python/network_scanner.py
</code></pre>
<p>Add your custom Python scripts here:</p>
<pre><code class="language-python">#!/usr/bin/env python3
"""
Network Scanner
Scans the local network and reports active hosts
"""

import socket
import ipaddress
import concurrent.futures
from datetime import datetime

def ping_host(ip):
    """Check if host is reachable"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((str(ip), 80))
        sock.close()
        return (str(ip), result == 0)
    except:
        return (str(ip), False)

def scan_network(network="192.168.1.0/24"):
    """Scan entire network"""
    print(f"Scanning network: {network}")
    print(f"Started at: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("-" * 50)
    
    net = ipaddress.ip_network(network)
    active_hosts = []
    
    with concurrent.futures.ThreadPoolExecutor(max_workers=50) as executor:
        results = executor.map(ping_host, net.hosts())
        
        for ip, is_active in results:
            if is_active:
                active_hosts.append(ip)
                print(f"[+] {ip} is ACTIVE")
    
    print("-" * 50)
    print(f"Scan complete. Found {len(active_hosts)} active hosts.")
    return active_hosts

if __name__ == "__main__":
    scan_network()
</code></pre>
<p>Make it executable:</p>
<pre><code class="language-bash">chmod +x ~/scripts/python/network_scanner.py
</code></pre>
<p>Run the script:</p>
<pre><code class="language-bash">python3 ~/scripts/python/network_scanner.py
</code></pre>
<hr>
<h4>Service Checker Python Script</h4>
<p>Create <code>service_checker.py</code>:</p>
<pre><code class="language-bash">nano ~/scripts/python/service_checker.py
</code></pre>
<pre><code class="language-python">#!/usr/bin/env python3
"""
Service Checker
Monitors specific services on network hosts
"""

import socket
import requests
from datetime import datetime

# Configuration
HOSTS = {
    "Windows Web Server": {
        "ip": "192.168.1.143",
        "ports": [80, 443],
        "http_check": True
    }
}

def check_port(host, port, timeout=2):
    """Check if a port is open"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((host, port))
        sock.close()
        return result == 0
    except:
        return False

def check_http(url, timeout=5):
    """Check HTTP service"""
    try:
        response = requests.get(url, timeout=timeout)
        return response.status_code == 200
    except:
        return False

def monitor_services():
    """Monitor all configured services"""
    print(f"Service Monitor - {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("=" * 60)
    
    for name, config in HOSTS.items():
        print(f"\n{name} ({config['ip']}):")
        
        # Check ports
        for port in config['ports']:
            status = "UP" if check_port(config['ip'], port) else "DOWN"
            print(f"  Port {port}: {status}")
        
        # Check HTTP if configured
        if config.get('http_check'):
            url = f"http://{config['ip']}"
            http_status = "ACCESSIBLE" if check_http(url) else "NOT ACCESSIBLE"
            print(f"  HTTP Service: {http_status}")
    
    print("\n" + "=" * 60)

if __name__ == "__main__":
    monitor_services()
</code></pre>
<p>Install required Python package:</p>
<pre><code class="language-bash">pip3 install requests
</code></pre>
<p>Make executable and run:</p>
<pre><code class="language-bash">chmod +x ~/scripts/python/service_checker.py
python3 ~/scripts/python/service_checker.py
</code></pre>
<hr>
<h3>Automation with Cron</h3>
<p>To run scripts automatically, edit crontab:</p>
<pre><code class="language-bash">crontab -e
</code></pre>
<p>Add monitoring jobs (examples):</p>
<pre><code class="language-cron"># Run network monitor every 15 minutes
*/15 * * * * /home/pi/scripts/network_monitor.sh

# Run service checker every 5 minutes
*/5 * * * * /usr/bin/python3 /home/pi/scripts/python/service_checker.py &gt;&gt; /home/pi/service_check.log 2&gt;&amp;1

# Daily network scan at 2 AM
0 2 * * * /usr/bin/python3 /home/pi/scripts/python/network_scanner.py &gt;&gt; /home/pi/daily_scan.log 2&gt;&amp;1
</code></pre>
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
<h4>Step 3: Configure Apache</h4>
<p>Edit the configuration file:</p>
<pre><code>C:\Apache24\conf\httpd.conf
</code></pre>
<p>Find and verify these settings:</p>
<pre><code class="language-apache"># Server root
Define SRVROOT "C:/Apache24"
ServerRoot "${SRVROOT}"

# Listen on port 80
Listen 80

# Document root
DocumentRoot "${SRVROOT}/htdocs"
&lt;Directory "${SRVROOT}/htdocs"&gt;
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
&lt;/Directory&gt;
</code></pre>
<h4>Step 4: Install Apache as a Service</h4>
<ol>
<li>
<p>Open <strong>Command Prompt as Administrator</strong></p>
<ul>
<li>Press <code>Win + X</code></li>
<li>Select "Command Prompt (Admin)" or "Windows PowerShell (Admin)"</li>
</ul>
</li>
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
<h4>Step 5: Start Apache Service</h4>
<p>Start Apache:</p>
<pre><code class="language-cmd">httpd.exe -k start
</code></pre>
<p>Alternatively, use Windows Services:</p>
<pre><code class="language-cmd">net start Apache2.4
</code></pre>
<h4>Step 6: Verify Installation</h4>
<p>Open a web browser and navigate to:</p>
<pre><code>http://localhost
</code></pre>
<p>or from another machine:</p>
<pre><code>http://192.168.1.143
</code></pre>
<p>You should see the default Apache welcome page: <strong>"It works!"</strong></p>
<h3>Apache Service Management</h3>
<h4>Using Command Line</h4>
<pre><code class="language-cmd"># Start Apache
httpd.exe -k start

# Stop Apache
httpd.exe -k stop

# Restart Apache
httpd.exe -k restart

# Uninstall service (if needed)
httpd.exe -k uninstall
</code></pre>
<h4>Using Windows Services</h4>
<pre><code class="language-cmd"># Start service
net start Apache2.4

# Stop service
net stop Apache2.4

# Check service status
sc query Apache2.4
</code></pre>
<h3>Basic Apache Configuration</h3>
<h4>Setting Up Your Website</h4>
<ol>
<li>
<p>Place your HTML files in:</p>
<pre><code>C:\Apache24\htdocs\
</code></pre>
</li>
<li>
<p>Example <code>index.html</code>:</p>
</li>
</ol>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;My Web Server&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;h1&gt;Welcome to 192.168.1.143&lt;/h1&gt;
    &lt;p&gt;Apache HTTP Server 2.4.23 on Windows 8&lt;/p&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<h4>Viewing Apache Logs</h4>
<p>Error log:</p>
<pre><code>C:\Apache24\logs\error.log
</code></pre>
<p>Access log:</p>
<pre><code>C:\Apache24\logs\access.log
</code></pre>
<h3>Windows Firewall Configuration</h3>
<p>If you can't access Apache from other machines, allow port 80:</p>
<ol>
<li>Open <strong>Windows Firewall with Advanced Security</strong></li>
<li>Click <strong>Inbound Rules</strong> → <strong>New Rule</strong></li>
<li>Select <strong>Port</strong> → <strong>Next</strong></li>
<li>Select <strong>TCP</strong> and enter <strong>80</strong> → <strong>Next</strong></li>
<li>Select <strong>Allow the connection</strong> → <strong>Next</strong></li>
<li>Apply to all profiles → <strong>Next</strong></li>
<li>Name it "Apache HTTP" → <strong>Finish</strong></li>
</ol>
<p>Or use Command Prompt (Admin):</p>
<pre><code class="language-cmd">netsh advfirewall firewall add rule name="Apache HTTP" dir=in action=allow protocol=TCP localport=80
</code></pre>
<hr>
<h2>Router Configuration</h2>
<h3>Basic Information</h3>
<ul>
<li><strong>Network Type:</strong> Open (No authentication required)</li>
<li><strong>Configuration:</strong> Default factory settings</li>
<li><strong>Subnet:</strong> 192.168.1.0/24</li>
<li><strong>SSID:</strong> Default or unencrypted</li>
</ul>
<h3>Typical Default Settings</h3>
<pre><code>Gateway: 192.168.1.1
Subnet Mask: 255.255.255.0
DHCP Range: 192.168.1.100 - 192.168.1.254
DNS: Automatic (ISP provided)
Security: Open/None
</code></pre>
<h3>Access Router Admin</h3>
<p>Most routers use one of these addresses:</p>
<ul>
<li><code>http://192.168.1.1</code></li>
<li><code>http://192.168.0.1</code></li>
</ul>
<p>Default credentials (common):</p>
<ul>
<li>Username: <code>admin</code></li>
<li>Password: <code>admin</code> or <code>password</code> or blank</li>
</ul>
<blockquote>
<p><strong>⚠️ Security Warning:</strong> Open networks are vulnerable to unauthorized access. Consider implementing WPA2/WPA3 encryption for production environments.</p>
</blockquote>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Issues and Solutions</h3>
<h4>Cannot Access Apache from Raspberry Pi</h4>
<p><strong>Problem:</strong> Can't reach <code>http://192.168.1.143</code> from Raspberry Pi</p>
<p><strong>Solutions:</strong></p>
<ol>
<li>
<p>Verify Windows machine is on:</p>
<pre><code class="language-bash">ping 192.168.1.143
</code></pre>
</li>
<li>
<p>Check if Apache is running on Windows:</p>
<pre><code class="language-cmd">netstat -ano | findstr :80
</code></pre>
</li>
<li>
<p>Verify firewall rules allow port 80</p>
</li>
<li>
<p>Test from Windows itself:</p>
<pre><code>http://localhost
</code></pre>
</li>
</ol>
<h4>Raspberry Pi Can't Scan Network</h4>
<p><strong>Problem:</strong> nmap commands fail or return no results</p>
<p><strong>Solutions:</strong></p>
<ol>
<li>
<p>Run with sudo:</p>
<pre><code class="language-bash">sudo nmap -sn 192.168.1.0/24
</code></pre>
</li>
<li>
<p>Check network connectivity:</p>
<pre><code class="language-bash">ping 192.168.1.1
ip addr show
</code></pre>
</li>
<li>
<p>Verify you're on correct network:</p>
<pre><code class="language-bash">ip route show
</code></pre>
</li>
</ol>
<h4>Apache Won't Start on Windows</h4>
<p><strong>Problem:</strong> <code>httpd.exe -k start</code> fails</p>
<p><strong>Solutions:</strong></p>
<ol>
<li>
<p>Check if port 80 is already in use:</p>
<pre><code class="language-cmd">netstat -ano | findstr :80
</code></pre>
</li>
<li>
<p>Review error logs:</p>
<pre><code>C:\Apache24\logs\error.log
</code></pre>
</li>
<li>
<p>Test configuration:</p>
<pre><code class="language-cmd">httpd.exe -t
</code></pre>
</li>
<li>
<p>Check Visual C++ Redistributable is installed</p>
</li>
</ol>
<h3>Network Diagnostic Commands</h3>
<h4>On Raspberry Pi (Linux)</h4>
<pre><code class="language-bash"># Check network interfaces
ip addr show

# Check routing table
ip route show

# Test connectivity
ping 192.168.1.1
ping 192.168.1.143

# Check open ports
sudo netstat -tulpn

# DNS resolution test
nslookup google.com
</code></pre>
<h4>On Windows 8</h4>
<pre><code class="language-cmd"># Check network configuration
ipconfig /all

# Test connectivity
ping 192.168.1.1
ping 192.168.1.142

# Check listening ports
netstat -ano

# Flush DNS cache
ipconfig /flushdns

# Check Apache service status
sc query Apache2.4
</code></pre>
<hr>
<h2>Maintenance Tasks</h2>
<h3>Regular Maintenance Checklist</h3>
<h4>Weekly</h4>
<ul>
<li>[ ] Check Apache access and error logs</li>
<li>[ ] Verify all services are running</li>
<li>[ ] Review network monitor logs</li>
<li>[ ] Update Raspberry Pi: <code>sudo apt update &amp;&amp; sudo apt upgrade</code></li>
</ul>
<h4>Monthly</h4>
<ul>
<li>[ ] Review firewall rules</li>
<li>[ ] Check disk space on both machines</li>
<li>[ ] Backup Apache configuration</li>
<li>[ ] Review and rotate logs</li>
</ul>
<h3>Backup Important Files</h3>
<h4>On Raspberry Pi</h4>
<pre><code class="language-bash"># Backup scripts
tar -czf ~/backups/scripts-$(date +%Y%m%d).tar.gz ~/scripts/

# Backup crontab
crontab -l &gt; ~/backups/crontab-$(date +%Y%m%d).txt
</code></pre>
<h4>On Windows</h4>
<p>Backup these directories:</p>
<ul>
<li><code>C:\Apache24\conf\</code> (configuration)</li>
<li><code>C:\Apache24\htdocs\</code> (website content)</li>
<li><code>C:\Apache24\logs\</code> (logs if needed)</li>
</ul>
<hr>
<h2>Additional Resources</h2>
<h3>Useful Commands Reference</h3>
<h4>nmap Quick Reference</h4>
<pre><code class="language-bash"># Ping scan (discover hosts)
nmap -sn 192.168.1.0/24

# TCP SYN scan (default)
nmap 192.168.1.143

# Service version detection
nmap -sV 192.168.1.143

# OS detection
sudo nmap -O 192.168.1.143

# Scan all ports
nmap -p- 192.168.1.143

# Fast scan (top 100 ports)
nmap -F 192.168.1.143
</code></pre>
<h4>Apache httpd Commands</h4>
<pre><code class="language-cmd"># Test configuration
httpd.exe -t

# Show compiled-in modules
httpd.exe -M

# Show version
httpd.exe -v

# Show configuration directives
httpd.exe -L
</code></pre>
<hr>
<h2>Notes</h2>
<ul>
<li>This is a basic lab/home network setup</li>
<li>No advanced security measures are implemented</li>
<li>Open network is NOT recommended for production use</li>
<li>All IP addresses are static and manually configured</li>
<li>Default router settings are used</li>
</ul>
<hr>
<p><strong>Last Updated:</strong> [Current Date]<br>
<strong>Network Administrator:</strong> [Your Name]<br>
<strong>Version:</strong> 1.0</p></body></html><!--EndFragment-->
</body>
</html># Network Infrastructure & Services Configuration Guide

## Table of Contents
1. [[Network Overview](https://github.com/tmansfield42/Capstone/wiki/_new#network-overview)](#network-overview)
2. [[Raspberry Pi - Main Controller](https://github.com/tmansfield42/Capstone/wiki/_new#raspberry-pi---main-controller)](#raspberry-pi---main-controller)
3. [[Windows 8 Endpoint - Web Server](https://github.com/tmansfield42/Capstone/wiki/_new#windows-8-endpoint---web-server)](#windows-8-endpoint---web-server)
4. [[Router Configuration](https://github.com/tmansfield42/Capstone/wiki/_new#router-configuration)](#router-configuration)
5. [[Useful Scripts](https://github.com/tmansfield42/Capstone/wiki/_new#useful-scripts)](#useful-scripts)
6. [[Troubleshooting](https://github.com/tmansfield42/Capstone/wiki/_new#troubleshooting)](#troubleshooting)

---

## Network Overview

This documentation covers a simple home/lab network configuration with basic services.

### Network Topology

```
┌─────────────────┐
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
```

### Network Details

| Component | IP Address | Role | Services |
|-----------|------------|------|----------|
| Router | 192.168.1.1 (typical) | Gateway | DHCP, NAT |
| Raspberry Pi | 192.168.1.142 | Network Controller | nmap, monitoring |
| Windows 8 Machine | 192.168.1.143 | Web Server | Apache HTTP 2.4.23 |

**Subnet:** 192.168.1.0/24  
**Network Type:** Open (No authentication)

---

## Raspberry Pi - Main Controller

### System Information

- **IP Address:** `192.168.1.142`
- **Role:** Network monitoring and scanning controller
- **Key Software:** nmap

### Initial Setup

#### 1. Set Static IP Address

Edit the DHCP client configuration:

```bash
sudo nano /etc/dhcpcd.conf
```

Add the following lines at the end:

```conf
interface eth0
static ip_address=192.168.1.142/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
```

Restart networking:

```bash
sudo systemctl restart dhcpcd
```

#### 2. Install nmap

Update system and install nmap:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install nmap -y
```

Verify installation:

```bash
nmap --version
```

### Usage Examples

#### Basic Network Scan

Scan all devices on the local network:

```bash
sudo nmap -sn 192.168.1.0/24
```

#### Detailed Host Scan

Scan a specific host with service detection:

```bash
sudo nmap -sV -p- 192.168.1.143
```

#### Quick Web Server Check

Check if Apache is running on Windows machine:

```bash
nmap -p 80,443 192.168.1.143
```

---

## Custom Scripts

### Bash Scripts

Create a scripts directory:

```bash
mkdir -p ~/scripts
cd ~/scripts
```

#### Network Health Monitor Script

Create `network_monitor.sh`:

```bash
nano ~/scripts/network_monitor.sh
```

Add your custom bash scripts here:

```bash
#!/bin/bash
# Network Health Monitor
# Purpose: Monitor critical hosts and services

# Configuration
HOSTS=("192.168.1.143")
LOG_FILE="$HOME/network_monitor.log"

# Function to check host
check_host() {
    local host=$1
    if ping -c 1 -W 2 $host > /dev/null 2>&1; then
        echo "$(date '+%Y-%m-%d %H:%M:%S') - $host is UP" | tee -a $LOG_FILE
        return 0
    else
        echo "$(date '+%Y-%m-%d %H:%M:%S') - $host is DOWN" | tee -a $LOG_FILE
        return 1
    fi
}

# Main monitoring loop
echo "Starting network monitor..."
for host in "${HOSTS[@]}"; do
    check_host $host
done
```

Make it executable:

```bash
chmod +x ~/scripts/network_monitor.sh
```

Run the script:

```bash
~/scripts/network_monitor.sh
```

---

#### Port Scanner Script

Create `port_scanner.sh`:

```bash
nano ~/scripts/port_scanner.sh
```

```bash
#!/bin/bash
# Simple Port Scanner
# Usage: ./port_scanner.sh <target_ip>

TARGET=${1:-192.168.1.143}
COMMON_PORTS=(21 22 23 25 53 80 110 143 443 3306 3389 5900 8080)

echo "Scanning common ports on $TARGET..."
echo "=================================="

for port in "${COMMON_PORTS[@]}"; do
    timeout 1 bash -c "echo >/dev/tcp/$TARGET/$port" 2>/dev/null && \
        echo "Port $port: OPEN" || \
        echo "Port $port: CLOSED"
done
```

Make executable and run:

```bash
chmod +x ~/scripts/port_scanner.sh
./port_scanner.sh 192.168.1.143
```

---

### Python Scripts

#### Prerequisites

Install Python 3 and pip (if not already installed):

```bash
sudo apt install python3 python3-pip -y
```

Create Python scripts directory:

```bash
mkdir -p ~/scripts/python
cd ~/scripts/python
```

---

#### Network Scanner Python Script

Create `network_scanner.py`:

```bash
nano ~/scripts/python/network_scanner.py
```

Add your custom Python scripts here:

```python
#!/usr/bin/env python3
"""
Network Scanner
Scans the local network and reports active hosts
"""

import socket
import ipaddress
import concurrent.futures
from datetime import datetime

def ping_host(ip):
    """Check if host is reachable"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((str(ip), 80))
        sock.close()
        return (str(ip), result == 0)
    except:
        return (str(ip), False)

def scan_network(network="192.168.1.0/24"):
    """Scan entire network"""
    print(f"Scanning network: {network}")
    print(f"Started at: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("-" * 50)
    
    net = ipaddress.ip_network(network)
    active_hosts = []
    
    with concurrent.futures.ThreadPoolExecutor(max_workers=50) as executor:
        results = executor.map(ping_host, net.hosts())
        
        for ip, is_active in results:
            if is_active:
                active_hosts.append(ip)
                print(f"[+] {ip} is ACTIVE")
    
    print("-" * 50)
    print(f"Scan complete. Found {len(active_hosts)} active hosts.")
    return active_hosts

if __name__ == "__main__":
    scan_network()
```

Make it executable:

```bash
chmod +x ~/scripts/python/network_scanner.py
```

Run the script:

```bash
python3 ~/scripts/python/network_scanner.py
```

---

#### Service Checker Python Script

Create `service_checker.py`:

```bash
nano ~/scripts/python/service_checker.py
```

```python
#!/usr/bin/env python3
"""
Service Checker
Monitors specific services on network hosts
"""

import socket
import requests
from datetime import datetime

# Configuration
HOSTS = {
    "Windows Web Server": {
        "ip": "192.168.1.143",
        "ports": [80, 443],
        "http_check": True
    }
}

def check_port(host, port, timeout=2):
    """Check if a port is open"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((host, port))
        sock.close()
        return result == 0
    except:
        return False

def check_http(url, timeout=5):
    """Check HTTP service"""
    try:
        response = requests.get(url, timeout=timeout)
        return response.status_code == 200
    except:
        return False

def monitor_services():
    """Monitor all configured services"""
    print(f"Service Monitor - {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("=" * 60)
    
    for name, config in HOSTS.items():
        print(f"\n{name} ({config['ip']}):")
        
        # Check ports
        for port in config['ports']:
            status = "UP" if check_port(config['ip'], port) else "DOWN"
            print(f"  Port {port}: {status}")
        
        # Check HTTP if configured
        if config.get('http_check'):
            url = f"http://{config['ip']}"
            http_status = "ACCESSIBLE" if check_http(url) else "NOT ACCESSIBLE"
            print(f"  HTTP Service: {http_status}")
    
    print("\n" + "=" * 60)

if __name__ == "__main__":
    monitor_services()
```

Install required Python package:

```bash
pip3 install requests
```

Make executable and run:

```bash
chmod +x ~/scripts/python/service_checker.py
python3 ~/scripts/python/service_checker.py
```

---

### Automation with Cron

To run scripts automatically, edit crontab:

```bash
crontab -e
```

Add monitoring jobs (examples):

```cron
# Run network monitor every 15 minutes
*/15 * * * * /home/pi/scripts/network_monitor.sh

# Run service checker every 5 minutes
*/5 * * * * /usr/bin/python3 /home/pi/scripts/python/service_checker.py >> /home/pi/service_check.log 2>&1

# Daily network scan at 2 AM
0 2 * * * /usr/bin/python3 /home/pi/scripts/python/network_scanner.py >> /home/pi/daily_scan.log 2>&1
```

---

## Windows 8 Endpoint - Web Server

### System Information

- **IP Address:** `192.168.1.143`
- **Role:** Web server
- **Software:** Apache HTTP Server 2.4.23

### Apache Installation Guide

#### Step 1: Download Apache

1. Open your web browser
2. Navigate to: `https://www.apachelounge.com/download/`
3. Download Apache 2.4.23 (Win64 or Win32 based on your system)
4. Download the Visual C++ Redistributable if prompted

#### Step 2: Extract and Install

1. Extract the downloaded ZIP file
2. Locate the `Apache24` folder inside
3. Copy the entire `Apache24` folder to `C:\` (root of C: drive)
4. Your path should be: `C:\Apache24`

#### Step 3: Configure Apache

Edit the configuration file:

```
C:\Apache24\conf\httpd.conf
```

Find and verify these settings:

```apache
# Server root
Define SRVROOT "C:/Apache24"
ServerRoot "${SRVROOT}"

# Listen on port 80
Listen 80

# Document root
DocumentRoot "${SRVROOT}/htdocs"
<Directory "${SRVROOT}/htdocs">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

#### Step 4: Install Apache as a Service

1. Open **Command Prompt as Administrator**
   - Press `Win + X`
   - Select "Command Prompt (Admin)" or "Windows PowerShell (Admin)"

2. Navigate to Apache bin directory:

```cmd
cd C:\Apache24\bin
```

3. Install the Apache service:

```cmd
httpd.exe -k install
```

You should see: `Installing the 'Apache2.4' service`

#### Step 5: Start Apache Service

Start Apache:

```cmd
httpd.exe -k start
```

Alternatively, use Windows Services:

```cmd
net start Apache2.4
```

#### Step 6: Verify Installation

Open a web browser and navigate to:

```
http://localhost
```

or from another machine:

```
http://192.168.1.143
```

You should see the default Apache welcome page: **"It works!"**

### Apache Service Management

#### Using Command Line

```cmd
# Start Apache
httpd.exe -k start

# Stop Apache
httpd.exe -k stop

# Restart Apache
httpd.exe -k restart

# Uninstall service (if needed)
httpd.exe -k uninstall
```

#### Using Windows Services

```cmd
# Start service
net start Apache2.4

# Stop service
net stop Apache2.4

# Check service status
sc query Apache2.4
```

### Basic Apache Configuration

#### Setting Up Your Website

1. Place your HTML files in:
   ```
   C:\Apache24\htdocs\
   ```

2. Example `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Web Server</title>
</head>
<body>
    <h1>Welcome to 192.168.1.143</h1>
    <p>Apache HTTP Server 2.4.23 on Windows 8</p>
</body>
</html>
```

#### Viewing Apache Logs

Error log:
```
C:\Apache24\logs\error.log
```

Access log:
```
C:\Apache24\logs\access.log
```

### Windows Firewall Configuration

If you can't access Apache from other machines, allow port 80:

1. Open **Windows Firewall with Advanced Security**
2. Click **Inbound Rules** → **New Rule**
3. Select **Port** → **Next**
4. Select **TCP** and enter **80** → **Next**
5. Select **Allow the connection** → **Next**
6. Apply to all profiles → **Next**
7. Name it "Apache HTTP" → **Finish**

Or use Command Prompt (Admin):

```cmd
netsh advfirewall firewall add rule name="Apache HTTP" dir=in action=allow protocol=TCP localport=80
```

---

## Router Configuration

### Basic Information

- **Network Type:** Open (No authentication required)
- **Configuration:** Default factory settings
- **Subnet:** 192.168.1.0/24
- **SSID:** Default or unencrypted

### Typical Default Settings

```
Gateway: 192.168.1.1
Subnet Mask: 255.255.255.0
DHCP Range: 192.168.1.100 - 192.168.1.254
DNS: Automatic (ISP provided)
Security: Open/None
```

### Access Router Admin

Most routers use one of these addresses:
- `http://192.168.1.1`
- `http://192.168.0.1`

Default credentials (common):
- Username: `admin`
- Password: `admin` or `password` or blank

> **⚠️ Security Warning:** Open networks are vulnerable to unauthorized access. Consider implementing WPA2/WPA3 encryption for production environments.

---

## Troubleshooting

### Common Issues and Solutions

#### Cannot Access Apache from Raspberry Pi

**Problem:** Can't reach `http://192.168.1.143` from Raspberry Pi

**Solutions:**

1. Verify Windows machine is on:
   ```bash
   ping 192.168.1.143
   ```

2. Check if Apache is running on Windows:
   ```cmd
   netstat -ano | findstr :80
   ```

3. Verify firewall rules allow port 80

4. Test from Windows itself:
   ```
   http://localhost
   ```

#### Raspberry Pi Can't Scan Network

**Problem:** nmap commands fail or return no results

**Solutions:**

1. Run with sudo:
   ```bash
   sudo nmap -sn 192.168.1.0/24
   ```

2. Check network connectivity:
   ```bash
   ping 192.168.1.1
   ip addr show
   ```

3. Verify you're on correct network:
   ```bash
   ip route show
   ```

#### Apache Won't Start on Windows

**Problem:** `httpd.exe -k start` fails

**Solutions:**

1. Check if port 80 is already in use:
   ```cmd
   netstat -ano | findstr :80
   ```

2. Review error logs:
   ```
   C:\Apache24\logs\error.log
   ```

3. Test configuration:
   ```cmd
   httpd.exe -t
   ```

4. Check Visual C++ Redistributable is installed

### Network Diagnostic Commands

#### On Raspberry Pi (Linux)

```bash
# Check network interfaces
ip addr show

# Check routing table
ip route show

# Test connectivity
ping 192.168.1.1
ping 192.168.1.143

# Check open ports
sudo netstat -tulpn

# DNS resolution test
nslookup google.com
```

#### On Windows 8

```cmd
# Check network configuration
ipconfig /all

# Test connectivity
ping 192.168.1.1
ping 192.168.1.142

# Check listening ports
netstat -ano

# Flush DNS cache
ipconfig /flushdns

# Check Apache service status
sc query Apache2.4
```

---

## Maintenance Tasks

### Regular Maintenance Checklist

#### Weekly
- [ ] Check Apache access and error logs
- [ ] Verify all services are running
- [ ] Review network monitor logs
- [ ] Update Raspberry Pi: `sudo apt update && sudo apt upgrade`

#### Monthly
- [ ] Review firewall rules
- [ ] Check disk space on both machines
- [ ] Backup Apache configuration
- [ ] Review and rotate logs

### Backup Important Files

#### On Raspberry Pi

```bash
# Backup scripts
tar -czf ~/backups/scripts-$(date +%Y%m%d).tar.gz ~/scripts/

# Backup crontab
crontab -l > ~/backups/crontab-$(date +%Y%m%d).txt
```

#### On Windows

Backup these directories:
- `C:\Apache24\conf\` (configuration)
- `C:\Apache24\htdocs\` (website content)
- `C:\Apache24\logs\` (logs if needed)

---

## Additional Resources

### Useful Commands Reference

#### nmap Quick Reference

```bash
# Ping scan (discover hosts)
nmap -sn 192.168.1.0/24

# TCP SYN scan (default)
nmap 192.168.1.143

# Service version detection
nmap -sV 192.168.1.143

# OS detection
sudo nmap -O 192.168.1.143

# Scan all ports
nmap -p- 192.168.1.143

# Fast scan (top 100 ports)
nmap -F 192.168.1.143
```

#### Apache httpd Commands

```cmd
# Test configuration
httpd.exe -t

# Show compiled-in modules
httpd.exe -M

# Show version
httpd.exe -v

# Show configuration directives
httpd.exe -L
```

---

## Notes

- This is a basic lab/home network setup
- No advanced security measures are implemented
- Open network is NOT recommended for production use
- All IP addresses are static and manually configured
- Default router settings are used

---

**Last Updated:** [Current Date]  
**Network Administrator:** [Your Name]  
**Version:** 1.0
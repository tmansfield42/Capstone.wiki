## Progress Report - 3 Data Collection 


### Week 3

Focus this week was on data collection scripting and IoT device integration.

**Activities Completed:**
- Added Wi-Fi IP camera to test network (Wyze Cam v3)
- Developed JSON formatter module for structuring scan results
- Created service version fingerprinting script
- Implemented basic MAC address to vendor lookup for IoT identification
- Tested complete scan-to-JSON pipeline against experimental environment
- Researched and documented NVD API requirements and rate limits


**IoT Device Detection Implementation:**

Successfully identified Wi-Fi camera using MAC address lookup:
```
Device: 10.0.1.15
MAC: 2C:AA:8E:XX:XX:XX
Vendor: Wyze Labs Inc
Device Type: IP Camera (inferred from vendor + open ports 80, 554)
Services: HTTP (80), RTSP (554)
Risk Factors: Default credentials, outdated firmware
```

We have also started formatting of a basic JSON format for collected data
```
{
  "scan_id": "uuid-string",
  "timestamp": "2024-10-28T14:32:11Z",
  "probe_id": "pi-probe-001",
  "network": "10.0.1.0/24",
  "hosts": [
    {
      "ip": "10.0.1.3",
      "hostname": "ubuntu-server",
      "os": "Linux 5.15",
      "services": [
        {
          "port": 80,
          "protocol": "tcp",
          "service": "http",
          "product": "Apache httpd",
          "version": "2.4.49"
        }
      ]
    }
  ],
  "iot_devices": [...],
  "encryption_info": {...}
}
```

**NVD API Research Findings:**

* Rate limit: 5 requests per 30 seconds (without API key)
* Rate limit: 50 requests per 30 seconds (with API key) - registered for key
* CPE matching will be critical for accurate vulnerability correlation
* Need to implement local caching to minimize API calls
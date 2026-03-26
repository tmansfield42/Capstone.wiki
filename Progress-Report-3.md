# Progress Report 3

### Project Structure
 
The codebase is organized into three main directories reflecting the system's architecture:
 
| Directory | Purpose |
|-----------|---------|
| `probepoint/` | Raspberry Pi scanning software, the core of the system |
| `Backend/` | AWS Lambda functions for data ingestion and email notification |
| `Risk Model/` | Vulnerability database and risk scoring logic (in progress) |

### Pipeline Architecture
 
The pipeline is structured into six sequential phases. Each phase reads from and writes back to a shared JSON scan file, allowing downstream phases to build on upstream results. If any critical phase fails, dependent phases are skipped gracefully.
 
| Phase | Name | Module | Description |
|-------|------|--------|-------------|
| 1 | Host Discovery | `scanner.py` | Nmap ping scan (`-sn`) to find live hosts, extract IPs, MACs, and vendor info |
| 2 | Deep Port Scan | `port_scanner.py` | Nmap service/version detection (`-sV`) and OS fingerprinting (`-O`) on each host |
| 3 | Credential Testing | `credential_tester.py` | Hydra-based testing of SSH, FTP, Telnet, and HTTP for default/weak credentials |
| 4 | TLS Scanning | `tls_scanner.py` | OpenSSL checks for expired certs, self-signed certs, weak protocols, and weak ciphers |
| 5 | Nikto Web Scan | `nikto_scanner.py` | Nikto scan of HTTP/HTTPS services for web misconfigurations and known vulnerabilities |
| 6 | Collect & Upload | `collector.py` / `uploader.py` | Aggregates results and POSTs JSON payload to AWS API Gateway with retry logic |

#### Feature Flag System
 
Phases 3 through 5 are controlled by feature flags defined in `config/settings.yaml`. This allows us to enable or disable individual scan types per deployment without modifying code. The deep port scan (Phase 2) always runs because all downstream phases depend on its port and service data.

#### Configuration Management
 
All runtime parameters are centralized in a single YAML file (`config/settings.yaml`). This includes the Raspberry Pi device ID, client identification, network range, scan intensity, timeout values, AWS endpoint and API key, storage paths, Hydra wordlist path, and feature toggles. The configuration loader validates the file at startup and exits cleanly with an error message if the file is missing or contains invalid YAML.
 
#### Logging
 
We are still working on a logging feature and have some some parts of it implemented now. This will help with later debugging and showing active progress on the scan. 


***

## Scanning Module Details
 
### Host Discovery (scanner.py)
 
This module resolves the target network range, either from the YAML config or by auto-detecting the Pi's local IP and assuming a /24 subnet. It runs Nmap in ping-scan mode and parses the resulting XML to extract each live host's IP address, MAC address, and hardware vendor. Results are saved to a timestamped JSON file that serves as the shared data store for all subsequent phases.
 
### Deep Port Scan (port_scanner.py)
 
For each discovered host, this module runs a deep Nmap scan with service version detection (`-sV`) and OS fingerprinting (`-O`). It parses the XML output to extract each open port's protocol, state, service name, product name, and version string, plus the best OS guess. These results are written back into the same JSON file, enriching each host entry with port-level detail.
 
### Credential Testing (credential_tester.py)
 
This module identifies services eligible for credential testing (SSH, FTP, Telnet, HTTP, HTTPS) by matching Nmap service names to Hydra modules. For each eligible service, it runs Hydra with a configurable wordlist and parses stdout for successful login pairs. The wordlist setting supports both file paths for production use and literal strings for quick testing. Results are embedded directly into the corresponding port entry in the JSON scan file.
 
### TLS Analysis (tls_scanner.py)
 
This module targets ports that commonly use TLS (443, 8443, 993, 465, 636) or services identified as HTTPS/SSL by Nmap. For each target, it runs `openssl s_client` and uses regex parsing to extract the certificate expiry date, days until expiry, whether the certificate is self-signed, the negotiated TLS protocol version, and the negotiated cipher suite. It then flags weak configurations including expired certificates, self-signed certificates, legacy protocols (SSLv2, SSLv3, TLS 1.0, TLS 1.1), and weak cipher suites (RC4, DES, NULL, EXPORT, anonymous, MD5).
 
### Web Vulnerability Scanning (nikto_scanner.py)
 
This module identifies HTTP and HTTPS services by port number and Nmap service name, then runs Nikto against each target. Nikto output is written as XML to a temporary file, parsed for individual findings (ID, URL, description, HTTP method), and embedded into the scan JSON under a `web_vulns` key. SSL is automatically enabled for HTTPS ports.
 
---
 
## Backend Infrastructure
 
### AWS Architecture
 
As of now the backend runs on AWS and consists of an API Gateway REST API fronting two Lambda functions.
 
#### API Gateway Configuration
 
We created a REST API named **ProbePointAPI** in the us-east-1 region using a Regional endpoint type. The API exposes a single resource at `/scan` that accepts POST requests. The POST method uses Lambda Proxy Integration, which forwards the entire HTTP request (headers, body, query parameters) directly to the Lambda function as a structured event object.
 
| Setting | Value |
|---------|-------|
| API Name | ProbePointAPI |
| Region | us-east-1 |
| Endpoint Type | Regional |
| Resource Path | `/scan` |
| Method | POST |
| Integration | Lambda Proxy |
| Lambda Target | BackendFunctionTest |
| Stage | prod |
 
CORS was enabled on the `/scan` resource to allow future browser-based dashboard clients to call the API directly. The API was deployed to a stage named `prod`, producing the invoke URL that the Raspberry Pi uses.
 
### Lambda Functions
 
Two Lambda functions handle the server-side processing:
 
- **BackendFunctionTest (lambda_function.py):** This is the primary ingestion function invoked by API Gateway. It parses the JSON body from the incoming request, validates it, and then asynchronously invokes the EmailTest Lambda using the AWS SDK (`boto3`). The asynchronous invocation (`InvocationType: "Event"`) means the ingestion function returns immediately to the Pi without waiting for the email to send. This keeps upload response times fast and decouples data receipt from notification delivery.
 
- **EmailTest (EmailTest.py):** This function receives the scan payload from the ingestion Lambda and sends it as a formatted JSON email via Gmail SMTP using SSL on port 465. Authentication uses a Gmail app password stored in Lambda environment variables. This provides immediate operator notification when a scan completes.

 
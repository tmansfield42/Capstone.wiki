# ProbePoint — Preliminary Findings (Skeleton)

---

## 1. Test Environment

Our test network currently contains the scanning device which has been changing to an Intel NUC connected to the local network alongside a Windows 8 computer running vulnerable versions of Apache specifically ``version 2.4.2.3``. Along with this we have a Netgear consumer router acting as the gateway and we also have two IoT smart cameras setup. This setup mirrors what a real small business might look like, commodity hardware and default configurations, because our target users are cyber insurance underwriters evaluating small to midsize businesses.

## 2. Network Scanning & Data Collection

The Intel NUC currently runs on our main scanning pipeline through main.py, which executes six phases: Nmap host discovery, deep port scanning with service version detection and OS fingerprinting, Hydra credential testing, openssl TLS scanning, Nikto web vulnerability scanning, and finally collection of all results into a shared JSON structure. During a live scan of our test network the pipeline discovered the Netgear router and Windows endpoint successfully. The router was flagged for weak credentials, which is exactly the kind of finding we want to surface for underwriters.

## 3. Data Transmission (Pi to AWS)

The uploader module exists and can send scan data over HTTP and currently points at to our AWS api gateway. The data is sent as plaintext currently, and our scope document specifies encrypted transmission. This will be resolved once the backend is deployed.

## 4. AWS Backend Processing

The backend is planned around API Gateway and Lambda in us-east-1. API Gateway receives the JSON payload, Lambda processes and validates it, and results go to S3. Currently working on this 

## 5. Vulnerability Identification

Built the code for querying the NVD CVE API to match discovered services against known vulnerabilities using CVSS severity scores. This module works as a standalone tool but is not yet wired into the full main scanning pipeline. 

## 6. Risk Score Calculation

Our risk model uses five weighted categories: Ports Risk (30%), Vulnerability Risk (30%), Device Risk (15%), Network Hygiene (15%), and Behavioral Risk (10%), plus a HIPAA Compliance Modifier of up to plus or minus 20%. We identified that the modifier can push scores outside 0 to 100, so a hard cap will be applied.
The scoring engine has not been implemented in the codebase yet.

## 7. Report Generation

> PDF report output — layout, content, readability for non-technical underwriters, and generation performance.

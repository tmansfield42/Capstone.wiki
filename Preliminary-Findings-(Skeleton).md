# ProbePoint — Preliminary Findings (Skeleton)

---

## 1. Test Environment

> Results from our SMB test network setup — topology, devices, IPs, and why we configured it this way.

## 2. Network Scanning & Data Collection

> Scan output from the Raspberry Pi probe — host discovery, open ports, service versions, and JSON data structure.

## 3. Data Transmission (Pi to AWS)

> Results from transmitting scan data to AWS — API Gateway receipt, Lambda processing, and transmission reliability.

## 4. AWS Backend Processing

> Backend processing results — Lambda data handling, S3 storage, and service configuration status.

## 5. Vulnerability Identification

> NVD CVE API matching results — CVEs returned for discovered services, severity scores, and matching accuracy.

## 6. Risk Score Calculation

> Risk model output — individual component scores (Ports, Vulnerability, Device, Hygiene, Behavioral), weighted combination, HIPAA modifier, and final 0–100 score.

## 7. Report Generation

> PDF report output — layout, content, readability for non-technical underwriters, and generation performance.

## 8. End-to-End Pipeline

> Full pipeline validation — probe to report delivery, timing, consistency, and error handling.

## 9. Summary & Next Steps

> Overview of completed vs remaining results and priorities for upcoming development cycles.
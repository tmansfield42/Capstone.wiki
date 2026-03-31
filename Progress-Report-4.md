<html><body>
<!--StartFragment--><html><head></head><body><h1>Progress Report 4</h1>
<h3>This report covers the NVD API integration and backend pipeline changes made this sprint</h3>
<hr>
<h2>What Changed</h2>
<p>Our focus was getting the backend to do some processing with the scan data beyond just forwarding it as raw JSON to an email. Previously, <code>BackendFunctionTest</code> would receive the Pi's POST, immediately invoke <code>EmailTest</code>, and EmailTest would just dump the whole JSON into an email.</p>


<h2>1 - NVD API Integration (BackendFunctionTest)</h2>
<p>We had a PowerShell script (<code>NVDAPIIntegration.ps1</code>) that previously handled CVE lookups. The problem was it expected a simplified flat JSON format that didn't match what the Pi actually POSTs. We converted the script to Python and rewrote the parser to correctly read the Pi's real output structure.</p>
<p>The key structural mismatch that was breaking things:</p>


<hr>
<h2>What it now looks like</h2>
<p>This is and example of what <code>BackendFunctionTest</code> hands off to <code>EmailTest</code>:</p>
<pre><code class="language-json">{
  "scan_meta": {
    "timestamp": "2026-03-19T00:58:32",
    "pi_id": "pi-001",
    "client_name": "Test Network",
    "network_range": "192.168.1.0/24"
  },
  "hosts": {
    "192.168.1.186": {
      "os_guess": "Linux 5.0 - 6.2",
      "ports": {
        "22": {
          "service": "ssh",
          "product": "OpenSSH",
          "version": "10.2p1 Debian 3",
          "credential_test": { "tested": true, "weak_creds_found": false },
          "risk_score": 80,
          "cves": [
            {
              "cve": "CVE-2023-XXXXX",
              "severity": "HIGH",
              "description": "..."
            }
          ]
        }
      }
    }
  }
}
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>EmailTest crashing with <code>KeyError: 'RECIPIENT_EMAIL'</code></strong></p>
<p>Exactly as exepcted we didnt set the environement variable. To fix this just go to <strong>EmailTest > Configuration > Environment Variables > Edit</strong> and add <code>RECIPIENT_EMAIL</code>. We found the error in CloudWatch logs.</p>

<p><strong>Lots of services showing <code>risk_score: 0</code> and empty CVEs</strong></p>
<p>This happens when nmap doesn't detect a version string. The NVD CPE lookup requires a version and without it you cant search with NVD. So the service gets skipped. To fix this we just run the Pi scan with aggressive version detection enabled and we started seeing more hits.</p>
<hr>


<h2>Next Steps</h2>
<ul>
<li>Get nmap returning cleaner version strings so more services actually hit the NVD</li>
<li>Start wiring up the Risk Model scoring on top of the CVE data we're now collecting</li>
<li>Change the Email format to a pdf once we have a real scan with multiple hosts and actual CVE results coming through, possibly connecting an AI for AI Remediation first steps. </li>
</ul></body></html><!--EndFragment-->
</body>
</html>
# Progress Report 5

### This report covers the new Risk Model, PDF report generation, credential testing improvements, and AI integration made since Progress Report 4

All AWS Backend functions can be found [here](https://github.com/tmansfield42/Capstone/tree/main/Backend)

---

## What Changed

Since the last report we went from a 2-function Lambda chain that forwarded raw JSON into an email, to a full 3-function pipeline that enriches scan data with CVEs, scores every host with a risk model, and delivers a formatted PDF report with an AI-written overview. We also overhauled how credential testing works on the Pi side and moved to a fully serverless architecture with no EC2 instance.

## 1 - RiskScorer Lambda (New)

We created a third Lambda function called `RiskScorer` that sits between `BackendTestFunction` and `EmailTest`. The backend now looks like this:

```
Pi -> API Gateway -> BackendTestFunction -> RiskScorer -> EmailTest
```

`BackendTestFunction` still handles the NVD CVE enrichment like before, but instead of invoking `EmailTest` directly it now invokes `RiskScorer`. RiskScorer takes the enriched scan data and scores each host from 0 to 100 across four weighted categories:

- Port Exposure (30%) - checks for high risk ports like 22, 445, 3389
- Vulnerability (40%) - reads the CVE data and CVSS scores from the NVD enrichment
- Device (15%) - infers device type from the OS guess (server, IoT, workstation, etc.)
- Network Hygiene (15%) - flags weak credentials, self-signed certs, weak TLS

Each host gets a composite score and a severity label (CRITICAL, HIGH, MEDIUM, or LOW). RiskScorer then invokes `EmailTest` with the scored payload.

## 2 - PDF Report Generation (EmailTest)


<img width="1211" height="604" alt="image" src="https://github.com/user-attachments/assets/2abf3fd6-bbf5-4700-8be7-d19db3984075" />



Previously `EmailTest` just dumped the raw JSON into an email body. We replaced this with a proper PDF report using ReportLab.

ReportLab is not included in the default Lambda Python runtime so we had to package it as a Lambda Layer. In WSL:

```
mkdir -p reportlab_layer/python
pip install reportlab -t reportlab_layer/python/
cd reportlab_layer
zip -r ../reportlab_layer.zip python/
```

This was uploaded to **Lambda > Layers > Create layer** targeting Python 3.12. The layer was then attached to `EmailTest` under **Configuration > Layers > Add a layer > Custom layers**.

The function code was also updated. `EmailTest.py` and a new `report_generator.py` were zipped together and uploaded as the function code. The handler had to be changed from `lambda_function.lambda_handler` to `EmailTest.lambda_handler` in **Runtime settings** since the file is named `EmailTest.py` and not `lambda_function.py`.

The report now arrives as a PDF attachment named `probepoint_report_YYYYMMDD_HHMM.pdf` with a cover page, executive summary, per-host findings, and risk breakdown.

## 3 - Credential Testing Overhaul

We ran into a problem with Hydra on HTTP form logins. The target router (OpenWrt on .1) returns HTTP 200 on both successful and failed logins, so Hydra was flagging every attempt as a success. We replaced Hydra for HTTP testing with a custom Python script that uses `requests`. It works by sending one known-bad login first, recording the response length, and then comparing every subsequent attempt against that baseline. Anything that comes back with a different response length gets flagged as a potential hit.

Hydra is still used for SSH and FTP testing (10 threads, no timeout).

We also built a wordlist generation pipeline. `generate_wordlist.sh` chains together:

1. gobuster for page discovery on the target
2. CeWL to scrape words from discovered pages (`--with-numbers`, `-d 1 -m 4 --lowercase`)
3. A stopwords filter to remove common English words
4. john with the best64 rule for mangling (75 mutations per word)
5. Combine with `rockyou_slim.txt` into `final_wordlist.txt`

`rockyou_slim.txt` is generated once by `slim_rockyou.sh` which pulls the top 10,000 entries from rockyou.txt, max 8 alphanumeric characters.

We tried RSMangler and hashcat first but both had problems. RSMangler had no way to disable full permutations and would run for 30+ minutes. Hashcat requires GPU memory that the NUC doesn't have. John's best64 rule was the sweet spot.

Known limitation: CeWL strips leading numbers from words. So something like `396mainst` on a webpage becomes `mainst` in the wordlist.

## 4 - Groq AI Overview

<img width="916" height="332" alt="image" src="https://github.com/user-attachments/assets/3ef231d0-882f-4994-bfe3-6f6e412a25b0" />


<img width="910" height="624" alt="image" src="https://github.com/user-attachments/assets/a624505c-4585-41b6-879e-aa47cee58ade" />





We added an AI-generated overview section to the PDF report using the Groq API. `EmailTest` now calls Groq with a summary of the scan findings (critical CVEs, weak credentials, TLS issues) and gets back a plain-English overview that gets rendered into the report.

The Groq SDK was packaged as a second Lambda Layer the same way we did ReportLab. The important difference is that the pip install has to target the correct platform for Lambda's runtime:

```
pip install groq -t groq_layer/python/ --platform manylinux2014_x86_64 --only-binary=:all: --python-version 3.12
```

Without the `--platform` and `--only-binary` flags, pip pulls Windows-compatible wheels and Lambda throws a `ModuleNotFoundError` for `pydantic_core` at runtime.

The `GROQ_API_KEY` environment variable was added to `EmailTest` the same way we added `GMAIL_ADDRESS` and the others. If the Groq API call fails for any reason, the report still generates fine, it just skips the AI overview section.

---

## Troubleshooting

**`upload_test.py` only sending old scan data**

The `JSON_FILE` variable in `upload_test.py` was hardcoded to an old scan filename. So even though we were running new scans, the upload script kept sending stale data. Once we pointed it at the correct file, data from the .143 Windows target started showing up in the pipeline for the first time.

**RiskScorer not scoring weak credentials**

RiskScorer was checking for `weak_creds_found` but the credential tester was setting a `status` field equal to `"weak"` instead. The field name mismatch meant credential findings were being ignored in the score. Fixed by updating RiskScorer to match the actual field name from the Pi's output.

**Groq layer failing with `ModuleNotFoundError: pydantic_core`**

First attempt at the Groq layer was built in WSL without platform flags, which pulled Windows binaries. Lambda runs Amazon Linux so it couldn't load `pydantic_core`. We also accidentally uploaded the layer zip to the function code slot instead of the Layers section on the first try, which is a completely different thing in the AWS console. Rebuilt the zip with the correct `--platform manylinux2014_x86_64` flag and uploaded it as a proper layer.

---

## Next Steps

* Get `upload_test.py` automated into the Pi scan workflow so it runs after every scan
* Wire up the Nikto web vulnerability findings into RiskScorer (right now they're collected but not scored)
* Run a full multi-host scan and verify everything end to end with real data
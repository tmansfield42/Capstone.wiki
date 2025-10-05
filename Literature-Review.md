Michael Mansfield & Louis Mattiolo <br>

# Literature Review <br>


Below is our survey of similar major works that match the product we are designing. We plan to use a raspberry pi which would act as a deployable risk assessment which detects a company's exposure to certain vulnerabilities. It will provide automated visual reports for non-technical users to assist in determining a policy holder’s cyber risk. Generally, the way that people in the past have done this is through two ways; deploying agents that run scans inside an organization to assess things like assets and unpatched CVEs. The other way is by using external services that basically guess a client’s cybersecurity posture through externally visible means. There are certain vendors that do this and also provide things like risk scores and reports for insurance companies. <br>
<br>
<br>


### **SAFE Security (SAFEInside / SAFE One)** <br>
Safe is a cyber risk platform that is made to fully integrate into a company’s infrastructure for continuous monitoring and assessments. They automate these processes using the FAIR model (Factor Analysis of Information Risk) and provide live information to insurance companies to assist in underwriting decision making. <br>
SAFE Security is quite similar to what we are trying to accomplish but it works on an enterprise scale and is bundled with other services that would prove useful to a mega-corporation. Our product would be much more lightweight and could be offered at a cheaper price, targeting mid to small insurance companies. 

<br>

### **Tenable and Qualys** <br>
Tenable and Qualys are two different vendors that do the same thing. They provide continuous authenticated internal vulnerability scanning, asset discovery and CVE detection along with providing reports for security teams to meet compliance. They use an “inside-out” methodology for risk assessment. <br>
These products are mainly meant for technical users and not entirely meant to be insurance-facing. Our product will provide reports that can be read and understood by technical and non technical users so they can be directly used in underwriting decisions. <br>

<br>

### **Corvus** <br>
Corvus runs scans and assembles a “Corvus Score” for underwriting. They use these scans in their quotes and policy decisions. Their main source of information is from an “outside-in” perspective and doesn’t actually run on the clients network and find direct vulnerabilities. <br>
The reason this won't be a problem is because it’s a non-invasive scan meaning that it doesn’t run any sort of scripts on their network or do any real authenticated checks. We feel that insurance companies would want more internal evidence especially when changing something like the policy holder’s rates. Our tool would fill the gap there and would provide clients and underwriters with further information to help make balanced decisions. <br>

<br>


### **SecurityScorecard & BitSight** <br>
SecurityScorecard and Bitsight are two different companies that use “outside-in” security ratings for many of the same use cases that have been mentioned previously. They both use multi factor scoring and ingest them all into one cyber risk score which is then added to a dashboard which underwriters can understand and access. 
While they really hit the nail on the head with providing a product to underwriters that actually makes a difference, they don't do any internal scans for CVE vulnerabilities on local host machines. Our product would be deployed on the network and give reports based on actual evidence which can then be mapped for potential financial or underwriting decisions. <br>

<br>


### **EPSS** <br> 
EPSS is a model that assigns a CVE a probability of exploitation in the next 30 days. It is mainly used for determining which patches need to be rolled out first, so instead of using just severity it considers the likelihood of the vulnerability being exploited.  <br>
This isn’t an obstacle for us because EPSS doesn’t actually know if an organization actually runs or uses a vulnerable component. If you were to combine something like EPSS with a product like ours which makes use of local network host discovery then you’d be able to provide a more accurate cyber risk measurement.  <br>

<br>


**Refrences:** <br>
SAFE Security — SAFEInside, partnerships with insurers.[ Safe Security](https://safe.security/cyber-insurance/)
[Tenable](https://www.tenable.com/products/vulnerability-management) and Qualys <br>

Corvus Scan / Corvus Score [help.corvusinsurance.com](http://help.corvusinsurance.com/) <br>

SecurityScorecard methodology and deep-dive materials.[ SecurityScorecard](https://securityscorecard.com/wp-content/uploads/2025/06/MethodologyDeepDive-3.0-Ebook_14.pdf) <br>

BitSight security rating overview.[ Bitsight](https://www.bitsight.com/security-ratings) <br>

EPSS (Exploit Prediction Scoring System) — FIRST EPSS pages and model description.[ FIRST](https://www.first.org/epss/)


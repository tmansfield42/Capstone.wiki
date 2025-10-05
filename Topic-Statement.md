**Group: Michael Mansfield, Louis Mattiolo**

# Topic Statement

### **Problem:** 
Cybercrime causes a significant amount of insurance claims, with some individual claims rising to nearly $500,000,000. Companies who pay out these claims need a way to determine the likelihood that they’ll have to pay a cyber insurance claim.
<br>

### **Solution:** 
We introduce our device that cyber insurance companies can sell to their policy holders, much like how progressive sells the Progressive Snapshot device. This device will be connected to the policy holder’s network and gather information about their cyber infrastructure. Some examples of this would be checking for active services, version fingerprinting for said services, active ports, IoT devices, authentication requirements, and more. <br>
<br>
After it gathers the information about the user’s infrastructure, the device will generate automated reports. The reports provide the insurance company and the policy holder with a clean, readable report about how their cyber risk affected their policy price.
<br>

### **Scope:** 
We plan to use active services, version fingerprinting, known poor IoT device vendors (i.e. x IoT device was made by x company which is known to make vulnerable or bad products) along with using services like Censys to determine risk. Not only that, using things like TLS certificates, custom scripts that determine authentication methods, and checking for usage of default credentials will all go into the risk score. We will not be making automated scripts for things like poor configuration (ex. using GET requests to see if directory listings are available on an apache website like we did in sec 260) even though that would likely assist in making a more accurate risk assessment. <br>

This raw data will be sent to a central server that we run which will format the data and process it in a way that can help match it against potential vulnerabilities. Using sites like the [NVD search](https://nvd.nist.gov/vuln/search#/nvd/home?resultType=records), OSV and potentially ExploitDB we can update a list of known vulnerabilities. For example, if we know they are using Apache v2.1, we can associate certain vulnerabilities with that version and therefore increase the risk score (this is a crude example but explains it in a way that makes sense). <br>

Once all of the risks are accounted for, it will create an automated vulnerability report, documenting specific vulnerabilities the device believes you are susceptible to, and all other factors that contribute to the risk score. The first few pages of this document will be an easily readable “at a glance” page which can be understood by non-technical users. This will be what helps cyber insurance companies determine their pricing for their cyber insurance policy per client. <br>
<br> 

<br>

**References:** <br>

https://nvd.nist.gov/vuln/search#/nvd/home?resultType=records  <br>
https://osv.dev/ <br>
https://search.censys.io/
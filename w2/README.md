# Penetration Testing Proof of Concept (PoC)

## Footprinting, Reconnaissance & Network Scanning

**Program:** Cybersecurity Internship --- NETWORKWALKS\
**Week:** 02\
**Author:** Debonmoy Pal\
**Date:** 14 November 2026\
**Modules:** W2-PM1 --- Multiple Kali Linux Tools; W2-PM5 --- Zenmap
Scanning

------------------------------------------------------------------------

## 1. Disclaimer and Scope

This document describes educational reconnaissance and network-discovery
activities. Testing must be limited to systems for which explicit
permission has been granted and networks/devices owned by the tester.

The reference report supplied for this write-up describes reconnaissance
of `networkwalks.com` and a Zenmap scan of a personal local network.
Before submission, confirm that these were also the exact authorized
targets and activities performed by the author. Replace any sample
observations, addresses, dates, and screenshots with evidence collected
during your own work.

No exploitation or vulnerability validation is documented here. The
observations below are information-disclosure and network-discovery
findings, not proof that a vulnerability exists.

## 2. Objective

The objective of this practical was to understand two early stages of a
penetration test:

1.  **Footprinting and reconnaissance:** collect publicly available
    information about a domain, its DNS configuration, web technologies,
    and HTTP response characteristics.
2.  **Network scanning and discovery:** identify active devices on an
    authorized local network and visualize their relationships using
    Zenmap.

These activities demonstrate how a tester builds an initial picture of
an environment before any deeper security assessment.

## 3. Environment and Tools

  Tool / Platform          Purpose
  ------------------------ -----------------------------------------------------
  Kali Linux               Environment used for command-line reconnaissance
  WHOIS                    Retrieve public domain-registration information
  WhatWeb                  Identify publicly detectable web technologies
  `nslookup`               Resolve a domain name through DNS
  `curl -I`                Inspect HTTP response headers
  WAFW00F                  Check for indications of a web application firewall
  DNSRecon                 Enumerate publicly available DNS records
  Zenmap                   GUI-based network discovery and scan visualization
  Windows Command Prompt   Identify local IP configuration

## 4. Methodology and Observations

### 4.1 Footprinting and Reconnaissance

The following tools were used in the reference practical to gather
different categories of public information about the domain.

#### 4.1.1 WHOIS

**Objective:** Review publicly available domain-registration
information, including registrar and name-server details.

**Command:**

``` bash
whois networkwalks.com
```

**Observation:** The reference evidence shows domain-registration
details and the domain's name servers.

**Security relevance:** Registration and name-server information can
help an assessor understand parts of an organization's public-facing
infrastructure. Such information is not, by itself, a vulnerability.

**Evidence:** Add your own terminal screenshot here.

#### 4.1.2 WhatWeb

**Objective:** Identify technologies that can be fingerprinted from the
public website.

**Command:**

``` bash
whatweb https://networkwalks.com
```

**Observation in the supplied reference report:** WhatWeb identified
WordPress and WP Download Manager, with version information reported by
the tool.

**Security relevance:** Public technology fingerprints can help
defenders identify software that should be reviewed and kept up to date.
Version detection may be imperfect, so findings should be independently
verified before drawing conclusions.

**Evidence:** Add your own terminal screenshot here.

#### 4.1.3 DNS Lookup

**Objective:** Resolve the domain name to an IP address.

**Command:**

``` bash
nslookup networkwalks.com
```

**Observation in the supplied reference report:** The reported address
was `192.232.216.135`.

**Security relevance:** DNS resolution reveals the address associated
with a public service at the time of testing. Hosting arrangements and
DNS records can change, so record the date and resolver used.

**Evidence:** Add your own terminal screenshot here.

#### 4.1.4 HTTP Response Headers

**Objective:** Inspect the HTTP response headers returned by the
website.

**Command:**

``` bash
curl -I https://networkwalks.com
```

**Observation in the supplied reference report:** The response included
web-server and application-related header information. The report also
noted the WordPress REST API path `/wp-json/`.

**Security relevance:** Response headers may disclose implementation
details useful for technology fingerprinting. Review headers for
unnecessary information and ensure security-related headers are
configured appropriately.

**Evidence:** Add your own terminal screenshot here.

#### 4.1.5 WAF Detection

**Objective:** Check whether the website appears to be protected by a
Web Application Firewall (WAF).

**Command:**

``` bash
wafw00f https://networkwalks.com
```

**Observation in the supplied reference report:** WAFW00F identified
ModSecurity (SpiderLabs).

**Security relevance:** Identifying a WAF provides context about the
site's defensive controls. Detection results do not establish how
effectively the WAF is configured or whether it blocks all relevant
attacks.

**Evidence:** Add your own terminal screenshot here.

#### 4.1.6 DNS Enumeration

**Objective:** Collect publicly available DNS information, such as name
servers, mail-related records, TXT records, and service records.

**Command:**

``` bash
dnsrecon -d networkwalks.com
```

**Observation in the supplied reference report:** DNSRecon returned DNS
infrastructure information, including NS, MX, TXT, and SRV-related
records.

**Security relevance:** DNS records can reveal details about an
organization's email and service infrastructure. Organizations should
periodically review records and remove entries that are no longer
required.

**Evidence:** Add your own terminal screenshot here.

### 4.2 Local Network Discovery with Zenmap

**Objective:** Identify active devices on a personally owned or
explicitly authorized local network and create a basic network topology.

#### Step 1 --- Identify the local network

On Windows, run:

``` cmd
ipconfig
```

Record the active adapter's IPv4 address, subnet mask, and default
gateway. Determine the correct subnet from that information before
scanning.

**My network details:**

  Field                             Result
  --------------------------------- -----------------------
  Local IPv4 address                `[Enter your result]`
  Subnet mask                       `[Enter your result]`
  Network/subnet in CIDR notation   `[Enter your result]`
  Default gateway                   `[Enter your result]`

#### Step 2 --- Discover live hosts

Open Zenmap, enter only the authorized local subnet as the target, and
select **Ping Scan**. Run the scan and review the hosts reported as
active.

**Results:**

  Host   IP address        MAC address       Notes / Device identity
  ------ ----------------- ----------------- -------------------------
  1      `[Your result]`   `[Your result]`   `[If known]`
  2      `[Your result]`   `[Your result]`   `[If known]`
  3      `[Your result]`   `[Your result]`   `[If known]`
  ...    ...               ...               ...

The supplied reference report contains example addresses (`10.0.0.1`,
`10.0.0.2`, and `10.0.0.10`) and example MAC-address evidence. These are
**not presented as the author's scan results**. Replace this table with
the actual output from your own network.

#### Step 3 --- Review the topology

In Zenmap, open the **Topology** view, enable the legend if needed, and
inspect the discovered hosts and their displayed relationships. Export
or save the topology as a PDF if required by the practical.

**Evidence to include:** - Screenshot of the Zenmap scan results. -
Screenshot of the Topology view with the legend visible. - Exported
topology PDF, if generated.

## 5. Summary of Findings and Risk Analysis

The following table summarizes the types of observations described in
the supplied reference report. Confirm each item against your own
evidence before treating it as a finding in the final submission.

  ------------------------------------------------------------------------
                     \# Observation      Potential        Indicative risk
                                         security         
                                         relevance        
  --------------------- ---------------- ---------------- ----------------
                      1 Web technology   Could help an    Medium
                        and version      attacker         
                        information may  identify         
                        be identifiable  software that    
                                         warrants further 
                                         review           

                      2 The domain       Reveals the      Low
                        resolves to a    network address  
                        public IP        associated with  
                        address          the web service  

                      3 HTTP response    May assist       Low
                        headers expose   technology       
                        technical        fingerprinting   
                        details          and further      
                                         enumeration      

                      4 WAF technology   Reveals          Low
                        is identifiable  information      
                                         about part of    
                                         the web security 
                                         architecture     

                      5 DNS records      Can help build a Medium
                        expose           broader picture  
                        infrastructure   of mail and      
                        details          service          
                                         infrastructure   

                      6 Multiple devices Unexpected or    Medium
                        respond on the   unrecognized     
                        local network    devices may      
                                         require          
                                         investigation    
  ------------------------------------------------------------------------

**Important:** These are potential risks arising from information
exposure or asset visibility. They are not confirmed vulnerabilities. A
software version, public IP address, DNS record, WAF fingerprint, or
live host does not independently prove that a system is exploitable.
Risk ratings should be revisited using the actual evidence, business
context, and authorized validation.

## 6. Recommendations

1.  **Review technology exposure:** Understand what web-platform and
    plugin details are publicly visible and whether that disclosure is
    necessary.
2.  **Maintain software updates:** Keep the CMS, plugins, server
    software, and dependencies patched.
3.  **Review HTTP headers:** Avoid exposing unnecessary implementation
    details and configure appropriate security headers.
4.  **Audit DNS records:** Periodically verify that DNS entries are
    accurate, necessary, and maintained securely.
5.  **Maintain WAF protections:** Keep the WAF appropriately configured,
    updated, monitored, and tested.
6.  **Perform regular asset discovery:** Scan owned networks
    periodically to maintain an accurate inventory of active devices.
7.  **Investigate unknown hosts:** Identify unexpected devices and
    confirm whether they are authorized.
8.  **Document network topology:** Keep network diagrams and asset
    records current.
9.  **Respect authorization boundaries:** Conduct reconnaissance and
    scanning only within the approved scope.

## 7. Limitations

-   Results represent what the tools could observe at the time of
    testing.
-   DNS responses, IP addresses, software fingerprints, and active-host
    lists can change.
-   Technology-detection tools may return incomplete or inaccurate
    version information.
-   A ping scan identifies responsive hosts; it does not provide a
    complete security assessment of those hosts.
-   No exploitation, authentication testing, or vulnerability validation
    is claimed in this report.
-   Any reference values retained from the supplied example must be
    replaced or explicitly identified as reference data.

## 8. Conclusion

This practical introduced me to the information-gathering and discovery
stages of a cybersecurity assessment. Using Kali Linux tools, I explored
how WHOIS, WhatWeb, `nslookup`, `curl`, WAFW00F, and DNSRecon can reveal
different aspects of a public domain's footprint. I also reviewed how
Zenmap can be used to discover active devices on an authorized local
network and visualize them through its topology feature.

The main lesson was that reconnaissance is not simply about collecting
data; it is about interpreting observations carefully, documenting
evidence, and understanding their security relevance without overstating
what they prove. I also reinforced the importance of staying within an
explicitly authorized scope.

------------------------------------------------------------------------

## 9. Evidence Checklist

Before submitting, attach your own screenshots and verify that each one
corresponds to the command and result described above.

-   [ ] WHOIS output
-   [ ] WhatWeb output
-   [ ] `nslookup` output
-   [ ] `curl -I` response headers
-   [ ] WAFW00F output
-   [ ] DNSRecon output
-   [ ] Windows `ipconfig` output (with sensitive details redacted where
    appropriate)
-   [ ] Zenmap Ping Scan results
-   [ ] Zenmap Topology view
-   [ ] Exported topology PDF, if required

## Author

**Debonmoy Pal**\
Cybersecurity Intern\
**Program:** Cybersecurity Internship --- NETWORKWALKS\
**Week:** 02

## Project Information

-   **Project:** Footprinting, Reconnaissance & Network Scanning
-   **Modules:** W2-PM1 (Multiple Kali Tools), W2-PM5 (Zenmap Scanning)

# NETWORKWALKS-ZAINAB-B083-WK4-PENETRATION-TESTING

## Week 4 – Web Application Penetration Testing

**Internship Program:** Cybersecurity & Ethical Hacking  
**Organization:** Networkwalks Security Academy  
**Name:** Zainab Zulfiqar  
**Batch:** B083  
**Module:** Week 4 – Penetration Testing

## Project Overview

During Week 4, I performed an authorized black-box penetration testing assessment of the **Mediroza General Hospital** web application.

The objective was to identify potential security vulnerabilities through reconnaissance, network scanning, directory discovery, authentication testing, and web application vulnerability assessment.

I used tools such as Nmap, Gobuster, cURL, WhatWeb, OWASP ZAP, and John the Ripper during the assessment.

**Target:** https://medirozahospital.com/

---

## 1. Reconnaissance & Information Gathering

### Step 1 – Nmap Port and Service Enumeration

I used Nmap to scan the target IP address and identify open ports and running services.

The scan identified 11 open TCP ports, while most services returned tcpwrapped responses.

**Screenshot 1: Nmap Port Scan Results**

[Nmap Scan](Screenshots/E-01-nmap-scan.png)

### Step 2 – Subdomain Enumeration

I performed subdomain enumeration to identify publicly exposed subdomains associated with the target domain.

**Screenshot 2: Subdomain Enumeration Results**

[Subdomain Enumeration](Screenshots/E-02-subdomain-enumeration.png)

### Step 3 – HTTP Header Analysis

I used the cURL command to examine HTTP response headers and identify information about the web server.

The response disclosed LiteSpeed server information.

**Screenshot 3: HTTP Header Analysis**

[HTTP Headers](Screenshots/E-03-http-headers.png)

### Step 4 – Web Technology Identification

I used WhatWeb to identify the technologies used by the target website.

**Screenshot 4: WhatWeb Results**

[WhatWeb Scan](Screenshots/E-04-whatweb.png)

---

## 2. Web Application Security Testing

### Step 1 – SQL Injection Assessment

I tested the patient login functionality and observed a database error after submitting a specially crafted input. Further testing indicated a potential authentication bypass.

**Screenshot 5: SQL Injection Testing**

[SQL Injection Evidence](Screenshots/E-05-sql-injection.png)

### Step 2 – Directory Browsing

During manual testing, I discovered a publicly accessible directory listing at `/staff/`. It displayed the available file `login.php` and directory information.

**Screenshot 6: Publicly Accessible Directory**

[Directory Listing](Screenshots/E-06-directory-listing.png)

### Step 3 – PDF Password Assessment

I performed password recovery analysis on the provided PDF test files to assess their password protection.

**Screenshot 7: PDF Password Assessment**

[PDF Password Testing](Screenshots/E-07-pdf-password.png)

---

## 3. Vulnerability Assessment Using OWASP ZAP

### Step 1 – Automated Vulnerability Scanning

I used OWASP ZAP to scan the web application and identify potential security issues.

The scan reported several alerts related to application security, configuration, and information disclosure.

**Screenshot 8: OWASP ZAP Alerts**

[ZAP Scan Results](Screenshots/E-08-zap-alerts.png)

### Step 2 – SQL Injection – Time-Based Alert

OWASP ZAP identified a potential time-based SQL Injection issue in the `username` parameter of the staff login endpoint. The alert was classified as High Risk with Medium Confidence and required manual verification.

**Screenshot 9: Time-Based SQL Injection Alert**

[SQL Injection Alert](Screenshots/E-09-time-based-sqli.png)

---

## 4. Manual Content Discovery

### Step 1 – Database Backup Discovery

During manual content discovery, I identified an accessible directory at `/old/` containing a database backup file named `mediroza_db_backup_2019.sql`.

The file was publicly downloadable without authentication.

**Screenshot 10: Publicly Exposed Database Backup**

[Database Backup Evidence](Screenshots/E-10-database-backup.png)

### Step 2 – Database Backup Assessment

The backup contained database structures and staff and shareholder records. This finding demonstrated the risk of exposing sensitive organizational information through publicly accessible backup files.

**Screenshot 11: Database Backup Assessment**

[Backup Assessment](Screenshots/E-11-backup-assessment.png)

---

## 5. Key Findings

The assessment identified the following security findings:

1. SQL Injection – Authentication Bypass
2. Weak PDF Password Protection
3. Directory Browsing
4. Publicly Exposed Database Backup File
5. Potential Time-Based SQL Injection
6. Publicly Exposed Subdomains
7. Web Server Information Disclosure
8. Exposed Network Services

---

## 6. Learning Outcomes

Through this assessment, I learned:

- How to perform reconnaissance and information gathering.
- How to identify open ports and services using Nmap.
- How to perform subdomain and directory enumeration.
- How to analyze HTTP response headers.
- How to assess login functionality for SQL Injection indicators.
- How to use OWASP ZAP for vulnerability scanning.
- How to identify publicly exposed directories and backup files.
- How to document security findings, impacts, and recommendations.

---

## 7. Conclusion

Week 4 provided practical experience in web application penetration testing. I learned how to identify potential security weaknesses, analyze scan results, perform manual testing, and document findings with appropriate recommendations.

The assessment highlighted the importance of protecting sensitive information, securing authentication mechanisms, and regularly reviewing web application security.

---

## Project Report

The complete Week 4 report includes the testing methodology, identified findings, risk analysis, recommendations, and supporting evidence.

[**View / Download Week 4 Report (PDF)**](Wk4.pdf)

---

**Submitted by:** Zainab Zulfiqar  
**Program:** Cybersecurity & Ethical Hacking  
**Organization:** Networkwalks Security Academy  
**Batch:** B083  
**Week:** 04

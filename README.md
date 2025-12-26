# DNS Enumerator  
**Python DNS Reconnaissance Tool (Educational Project)**

---

## Overview
This project is a **Python-based DNS enumeration tool** created for educational purposes to demonstrate how **DNS records can be queried and analyzed** as part of domain reconnaissance.

The script retrieves multiple DNS record types for a target domain, helping illustrate how publicly available DNS information can reveal important details about an organization’s infrastructure and email configuration.

---

## Project Description
The tool queries a target domain for common DNS record types using the `dnspython` library.  
For each record type, the script attempts resolution and prints the results if records are found.

The enumerated records provide insight into:
- IP address mappings
- Mail server configuration
- Domain aliases
- Text-based metadata
- Authoritative DNS configuration

This project focuses on **information gathering and analysis**, not exploitation.

---

## Supported DNS Record Types
- **A** – IPv4 address records  
- **AAAA** – IPv6 address records  
- **CNAME** – Canonical name (alias) records  
- **MX** – Mail exchange records  
- **TXT** – Text records (SPF, DKIM, verification data)  
- **SOA** – Start of Authority records  

---

## Technologies Used
- **Python**
- **dnspython (`dns.resolver`)** – DNS querying and resolution
- **Exception handling** – Graceful handling of missing records

---

## Educational Goals
Through this project, I gained experience with:
- DNS architecture and record types
- Querying authoritative and recursive DNS servers
- Understanding how DNS data contributes to attack surface discovery
- Interpreting DNS configurations for security analysis
- Automating reconnaissance tasks in Python

This project strengthened my understanding of **how much information DNS can expose** and why proper DNS configuration is essential for security.

---

## Ethical Disclaimer
⚠️ **This project is intended strictly for educational and authorized use only.**

- It must only be used on domains you own or have permission to analyze  
- It must not be used for unauthorized reconnaissance  
- It must not be used as part of malicious activity  

DNS enumeration can reveal sensitive infrastructure details and should always be performed responsibly and legally.

---

## Relevance
DNS enumeration is a fundamental step in:
- Penetration testing
- Security assessments
- Asset discovery
- Infrastructure analysis

Understanding DNS behavior helps organizations:
- Identify misconfigurations
- Protect exposed services
- Improve visibility over public-facing assets
- Strengthen overall security posture

---

## Possible Improvements
Potential future enhancements include:
- Support for additional DNS record types  
- Domain input via command-line arguments  
- Output formatting (JSON / CSV)  
- Integration with subdomain enumeration tools  
- Timeout and retry configuration  

# Black-Box Penetration Testing – Mediroza General Hospital

## Project Overview

This project was completed as part of the Networkwalks Cybersecurity Internship. The assessment focused on authorized black-box penetration testing and vulnerability assessment of Mediroza General Hospital's web infrastructure.

The objective was to identify security vulnerabilities, demonstrate their impact, assess risks, collect technical evidence, and provide actionable remediation recommendations.

## Project Information

| Attribute | Details |
|---|---|
| Penetration Tester | Steven Clarke |
| Program | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Assignment | Week 4 |
| Assessment Type | Black-Box Penetration Testing |
| Client | Mediroza General Hospital |
| Testing Duration | 5 Days |
| Original Submission | November 26, 2026 |
| Project Status | Completed |
| Overall Risk | 🔴 Critical |

## Scope and Rules of Engagement

- Authorized web infrastructure testing.
- Testing limited to the designated target domain.
- No social engineering.
- No denial-of-service attacks.
- No out-of-scope testing.
- Independent assessment and documentation.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| Firefox ESR | Web application testing |
| cURL | HTTP requests and reconnaissance |
| Networkwalks Hash Calculator | Hash analysis |
| Networkwalks Password Cracker | Password recovery |
| Hashcat | Password recovery |
| QPDF | PDF decryption |
| ExifTool 13.25 | Metadata extraction and analysis |
| ChatGPT | Data organization |

## Penetration Testing Methodology

### Milestone 1 – Initial Access

- Conducted manual web application reconnaissance.
- Examined robots.txt for application and legacy directories.
- Identified username enumeration weaknesses.
- Identified SQL error disclosure.
- Demonstrated a reported SQL injection authentication bypass.
- Accessed the patient portal containing three password-protected documents.

### Milestone 2 – Crack the Encryption

- Analyzed three password-protected PDF documents.
- Used Networkwalks Hash Calculator and Password Cracker for the first two documents.
- Used Hashcat in Kali Linux for the third document.
- Successfully opened all three patient reports.
- Removed PDF password protection using QPDF.
- Documented the results through screenshot evidence.

### Milestone 3 – Deep Reconnaissance

- Extracted metadata from all three PDF documents using ExifTool.
- Identified Mediroza CMS 1.4.2 and the Lab Reporting Module.
- Discovered an internal administrative comment within document metadata.
- Identified an exposed database backup directory.
- Examined readable SQL backup contents.
- Analyzed 30 hospital employee records.
- Analyzed 10 hospital shareholder records.
- Organized the extracted information into structured tables.

## Vulnerability Findings

| ID | Vulnerability | Severity |
|---|---|---|
| V-001 | Username enumeration | 🟡 Medium |
| V-002 | SQL injection authentication bypass | 🔴 Critical |
| V-003 | Patient PDFs accessible following bypass | 🟠 High |
| V-004 | Recoverable PDF passwords | 🟠 High |
| V-005 | Sensitive PDF metadata | 🟡 Medium |
| V-006 | Exposed backup directory listing | 🔴 Critical |
| V-007 | Readable confidential SQL backup | 🔴 Critical |

## Risk Assessment Summary

| Severity | Findings | Percentage |
|---|---:|---:|
| 🔴 Critical | 3 | 42.86% |
| 🟠 High | 2 | 28.57% |
| 🟡 Medium | 2 | 28.57% |
| 🟢 Low | 0 | 0.00% |
| **Total** | **7** | **100%** |

**Overall Risk Rating: 🔴 CRITICAL**

Severity classifications are qualitative and based on the likelihood and confidentiality impact demonstrated during the assessment rather than calculated CVSS scores.

## Database Security Assessment

The exposed SQL database backup contained confidential employee and shareholder information.

### Employee Records

- 30 employee records
- Employee names
- Job titles
- Monthly salaries
- Email addresses
- Telephone numbers

### Shareholder Records

- 10 shareholder records
- Shareholder names
- Ownership percentages
- Number of shares held
- Share classifications
- Total of 1,000,000 shares
- 100% ownership accounted for

## Remediation Recommendations

| Finding | Severity | Recommended Remediation |
|---|---|---|
| V-001 | 🟡 Medium | Implement uniform authentication failure messages and monitor repeated login attempts. |
| V-002 | 🔴 Critical | Implement parameterized SQL queries, least-privilege database accounts, and generic error handling. |
| V-003 | 🟠 High | Enforce server-side authorization and store protected documents outside the web root. |
| V-004 | 🟠 High | Implement strong, unique document passwords and secure document delivery. |
| V-005 | 🟡 Medium | Remove unnecessary metadata and verify sanitized documents before distribution. |
| V-006 | 🔴 Critical | Disable directory listing and remove backups from web-accessible storage. |
| V-007 | 🔴 Critical | Restrict database backup access, encrypt backups, and review access logs. |

## Skills Demonstrated

- Black-box penetration testing
- Ethical hacking
- Web application reconnaissance
- Authentication security testing
- SQL injection assessment
- Vulnerability identification
- Password recovery
- PDF decryption
- Metadata extraction
- Database security analysis
- Linux command-line operations
- Digital evidence collection
- Risk assessment
- Remediation planning
- Professional technical report writing

## Project Deliverables

- [Completed Penetration Testing Report](Networkwalks_Week4_Pentest_Project.pdf)
- [Screenshot Evidence](Screenshots/)

The full report contains 15 pages and 16 evidence figures documenting the assessment methodology, findings, database analysis, risk classifications, and remediation recommendations.


## Conclusion

The assessment identified significant security weaknesses affecting the confidentiality of patient, employee, and shareholder information.

The overall risk was classified as 🔴 **Critical** due to the reported authentication bypass and exposure of the readable database backup.

Immediate remediation and a follow-up security assessment are recommended to verify that the identified vulnerabilities have been resolved.

## Ethical Disclaimer

This penetration testing project was conducted as part of the authorized Networkwalks Cybersecurity Internship for educational and professional development purposes.

## Author

**Steven Clarke**

Cybersecurity | IT Support | Ethical Hacking | Penetration Testing | Vulnerability Assessment

[GitHub Profile](https://github.com/sclarke-tech)

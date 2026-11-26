# Networkwalks-Week4--Penetration-Test-Mediroza-Hospital
Authorized black-box penetration testing and vulnerability assessment of Mediroza General Hospital — Networkwalks Week 4, Batch B084.
# Penetration Testing Report
## Mediroza General Hospital

**Penetration Tester:** Steven Clarke  
**Program:** Networkwalks Cybersecurity Internship  
**Batch:** B084  
**Assignment:** Week 4 – Penetration Testing Project  
**Assessment Type:** Black-Box Penetration Testing  
**Authorization:** Granted by Networkwalks  
**Environment:** Simulated Educational Training

---

## 01. Executive Summary

The objective of this project was to conduct an authorized black-box penetration test of Mediroza General Hospital to identify security weaknesses, demonstrate their potential impact, and provide actionable remediation recommendations.

The assessment included website reconnaissance, retrieval of confidential patient laboratory reports, password recovery, file metadata analysis, and identification of sensitive database exposure.

The assessment resulted in the following findings:

- Retrieval of three confidential patient PDF laboratory reports.
- Successful password recovery for all three PDF documents.
- Identification of an exposed SQL database backup.
- Exposure of confidential employee salary and shareholder information.
- Identification of inadequate protection of sensitive information.

The overall proposed security risk was classified as **Critical**.

## 02. Scope and Methodology

### Scope

The assessment was conducted within the authorized Networkwalks training environment. Testing was restricted to the assigned target domain.

Social engineering, denial-of-service attacks, and testing outside the authorized scope were prohibited.

### Tools and Technologies

- Kali Linux
- Oracle VirtualBox
- Burp Suite
- Hashcat 8.0.0
- Networkwalks Password Cracker
- ExifTool
- SHA-256 checksum utilities
- Web browser
- Linux terminal

### Methodology

The assessment followed a structured approach consisting of reconnaissance, application security assessment, sensitive file retrieval, password recovery, metadata analysis, integrity verification, and vulnerability reporting.

### Limitations

The initially installed version of Hashcat, version 6.2.6, presented difficulties identifying the PDF hash format. Hashcat was upgraded to version 8.0.0, which successfully identified the required hash mode and supported password recovery.

## 03. Findings and Proof of Exploitation

### 3.1 – Milestone 1: Initial Access and Data Retrieval

The first milestone focused on identifying weaknesses within the target web application and retrieving confidential patient laboratory reports.

**Results:**

- Conducted website reconnaissance.
- Identified application entry points.
- Examined authentication mechanisms.
- Retrieved three password-protected patient PDF laboratory reports.

### 3.2 – Milestone 2: Password Recovery

The second milestone focused on analyzing the protection mechanisms of the retrieved PDF documents and recovering their passwords.

**Results:**

- Analyzed PDF password protection.
- Identified appropriate password recovery techniques.
- Upgraded Hashcat from version 6.2.6 to version 8.0.0.
- Successfully recovered the passwords for all three PDF documents.
- Verified successful access to the protected documents.

### 3.3 – Milestone 3: Confidential SQL Database Exposure

**Finding ID:** F-03  
**Vulnerability:** Sensitive Data Exposure – Unprotected SQL Database Backup  
**Risk Rating:** Critical (Proposed)  
**Affected File:** mediroza_db_backup_2019.sql  
**Database:** mediroza_hr

During the authorized penetration testing assessment, I identified an exposed SQL database backup containing confidential employee and shareholder information.

The backup contained sensitive information stored in plaintext SQL statements, allowing its contents to be examined without additional database authentication or decryption after retrieval.

Analysis of the database backup identified the following:

- 30 employee records containing confidential employment and salary information.
- 10 shareholder records containing ownership and shareholding information.
- Shareholdings representing 1,000,000 shares.
- Ordinary and preferential share classifications.
- Sensitive database information stored in plaintext.

The exposure demonstrated the potential consequences of inadequate protection of database backup files.

In a real-world environment, this vulnerability could result in unauthorized disclosure of confidential information, identity theft, financial fraud, regulatory compliance violations, and reputational damage.

### 3.4 – Supporting Technical Analysis

ExifTool was used to examine the metadata and encryption properties of the three retrieved PDF documents.

The analysis identified:

- PDF version 1.4.
- Standard V2.3 encryption.
- 128-bit encryption.
- Password-protected documents.

SHA-256 checksums were generated for all three PDF files. Subsequent verification confirmed that all three files matched their newly established checksum baseline.

### 3.5 – Supporting Evidence

Screenshot evidence is maintained separately within the Screenshots directory of this repository.

The evidence documents the testing process, password recovery results, metadata analysis, integrity verification, and SQL database exposure.

## 04. Risk Rating

| Finding ID | Vulnerability | Proposed Severity |
|---|---|---|
| F-01 | Exposure of confidential patient documents | High |
| F-02 | Recoverable PDF passwords | High |
| F-03 | Exposure of confidential SQL database backup | Critical |

### Risk Rating Justification

**F-01 – High:** Exposure of confidential patient documents creates significant confidentiality and privacy risks.

**F-02 – High:** Successful password recovery demonstrated that the document protection was insufficient to prevent access using the tested recovery methods.

**F-03 – Critical:** Exposure of plaintext employee and shareholder information represents a significant confidentiality risk. The proposed rating reflects the sensitivity of the information and should be evaluated alongside the access controls protecting the backup location.

No modification of database records or disruption of system availability was demonstrated.

## 05. Recommendations and Remediation

### Application Security

- Strengthen authentication and authorization controls.
- Implement server-side access control validation.
- Restrict access to confidential patient documents.
- Conduct regular application security assessments.

### Document Security

- Implement modern encryption standards.
- Enforce strong and unique passwords.
- Establish secure document storage and distribution procedures.
- Restrict access to authorized personnel.

### Database Backup Security

- Store database backups outside publicly accessible web directories.
- Encrypt confidential database backups using AES-256.
- Implement access controls based on the principle of least privilege.
- Monitor and log access to sensitive backup files.
- Establish secure backup retention and disposal policies.
- Conduct periodic assessments to identify unintended data exposure.

### Conclusion

This project provided practical experience in penetration testing, vulnerability assessment, password recovery, digital file analysis, sensitive data exposure identification, and professional security reporting.

The findings demonstrate the importance of effective access controls, strong encryption, secure backup management, and continuous security monitoring.

---

## Skills Demonstrated

- Black-Box Penetration Testing
- Web Application Security
- Vulnerability Assessment
- Password Recovery
- Hash Identification
- Metadata Analysis
- File Integrity Verification
- SQL Database Analysis
- Risk Assessment
- Security Reporting
- Remediation Planning

---

## Disclaimer

This project was conducted exclusively for educational purposes within an authorized Networkwalks cybersecurity training environment.

All patient, employee, salary, and shareholder information associated with this assignment is simulated training data.

Testing was performed within the authorized scope. The techniques demonstrated in this project must not be applied to systems without explicit authorization.

---

**Steven Clarke**  
Networkwalks Cybersecurity Internship  
Batch B084 | Week 4


# Milestone 3 – Deep Reconnaissance

## Overview

Supporting technical evidence for metadata extraction, database backup discovery, and confidential data analysis performed during the authorized Mediroza General Hospital penetration testing project.

## Tools Used

- Kali Linux
- ExifTool 13.25
- Firefox ESR
- ChatGPT (Data Organization)

## Screenshot Evidence

- PDF 1 metadata extraction
- PDF 2 metadata extraction
- PDF 3 metadata extraction
- Internal administrative metadata disclosure
- Exposed database backup directory
- SQL database backup structure
- Hospital employee records
- Hospital shareholder records

## Security Findings

| ID | Vulnerability | Severity |
|---|---|---|
| V-005 | Sensitive PDF metadata | 🟡 Medium |
| V-006 | Exposed backup directory listing | 🔴 Critical |
| V-007 | Readable confidential SQL backup | 🔴 Critical |

## Results

- Successfully extracted metadata from all three PDFs.
- Identified Mediroza CMS 1.4.2.
- Discovered an exposed SQL database backup.
- Analyzed 30 hospital employee records.
- Analyzed 10 hospital shareholder records.
- Organized extracted information into structured tables.

## Overall Milestone Risk

🔴 **Critical**

**Networkwalks | Week 4 | Batch B084**

All records displayed are simulated educational training data.

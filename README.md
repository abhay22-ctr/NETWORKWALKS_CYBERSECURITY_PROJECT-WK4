# NETWORKWALKS_CYBERSECURITY_PROJECT-WK4

## Project Overview

This repository documents my Week 4 penetration testing exercise for the Networkwalks Cybersecurity Training Program – Batch B083.

The project focused on a black-box web application penetration testing assessment of the Mediroza General Hospital lab environment.

The objective was to perform reconnaissance, investigate authentication mechanisms, analyze protected PDF documents, examine document metadata, and identify potential security exposures.

**Target:** `https://medirozahospital.com`

**Project Type:** Black-Box Penetration Testing

**Duration:** 5 Days

## Objectives

The project was divided into four milestones:

| Milestone | Objective |
|---|---|
| M1 – Initial Access | Attack the website and retrieve three confidential patient PDF lab reports. |
| M2 – Data Extraction | Crack the encryption on all three retrieved files. |
| M3 – Security Exposure | Find staff salaries and shareholder details of the hospital. |
| M4 – Pentest Report | Write a professional penetration testing report for the client. |

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| cURL | HTTP requests and reconnaissance |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | PDF password auditing |
| John the Ripper (JTR) | Dictionary-based password auditing |
| ExifTool | PDF metadata analysis |

## Step-by-Step Methodology


### 1. Reconnaissance

- Examined the target website.
- Identified publicly referenced application paths.
- Discovered patient and staff login portals.
- Investigated the website's publicly accessible structure.


### 2. Authentication Testing

- Examined login form behaviour.
- Investigated username enumeration.
- Tested input handling for SQL injection indicators.
- Documented authentication and access-control observations.


### 3. PDF Hash and Password Analysis

- Worked with the three PDF documents provided within the authorized lab workflow.
- Extracted password hashes using the Networkwalks Hash Calculator.
- Used the Networkwalks Password Cracker for password auditing.
- Explored John the Ripper and dictionary-based auditing.
- Examined PDF access and encryption behaviour.

### 4. PDF Metadata Analysis

Used ExifTool to examine document metadata, key findings being:

- Author: j.malik
- Comments: DB backup moved to /old before site migration, do not delete

Investigated metadata clues as part of the deeper reconnaissance process.


### 5. Backup Exposure Investigation

Investigated the legacy `/old/` path based on the document metadata findings.

Evaluated the security implications of directory listing and exposed backup files.

No confidential patient records, credentials or database dumps are included in this public repository.

## Key Learning Outcomes

- Improved web application reconnaissance skills.
- Understood authentication testing and username enumeration.
- Learned about SQL injection indicators and input validation.
- Gained experience with PDF hash extraction and password auditing.
- Practiced using John the Ripper and QPDF.
- Learned to inspect document metadata using ExifTool.
- Understood the security impact of directory listing and backup exposure.
- Improved vulnerability documentation and penetration testing reporting.


LinkedIn: [Ayush Bhardwaj](https://www.linkedin.com/)

---

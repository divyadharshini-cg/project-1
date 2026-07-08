# project-1
AI-assisted petition filing, case classification, and court document tracking system

# NyayaFlow: AI Court Petition & Case File Management System

## Project Overview

NyayaFlow is an AI-assisted court petition filing and document management system. It helps citizens, advocates, police, government officers, and court registry staff classify petitions, verify documents, route cases to the correct court section, track soft copies and hard copies, and manage the case lifecycle from filing to judgment.

## Problem Statement

Courts face delays because document classification, petition scrutiny, defect checking, and physical file tracking are often handled manually. This can cause wrong routing, missing documents, delayed registry verification, and difficulty finding hard copy records.

## Proposed Solution

NyayaFlow uses AI-based document classification and workflow management to support the court filing process. The system can identify case type, suggest the correct court section, check missing documents, mark defects, manage resubmission, record case number and CNR details, track hearing documents, and maintain physical file storage location.

## Main Users

- Citizen / New Petitioner
- Advocate
- Police / Government Officer
- Court Registry Staff
- Record Room Staff
- Admin

## Features

- User login based on role
- Citizen petition filing flow
- Advocate filing flow
- Police criminal document filing flow
- AI document classification
- Case type prediction
- Required document checklist
- Registry scrutiny workflow
- Defect marking and correction
- Hard copy submission tracking
- Case number and CNR record management
- Judge listing and cause list tracking
- Hearing and argument record storage
- Judgment upload and case closure
- Appeal analysis and appeal petition preparation
- Physical file location tracking using room, rack, shelf, box, and file number

## System Flowchart

```mermaid
flowchart TD

A[User Login] --> B{User Type?}

B --> C[Citizen / New Petitioner]
B --> D[Advocate]
B --> E[Police / Government Officer]
B --> F[Court Registry Staff]

C --> C1[Describe Problem]
C1 --> C2[Upload Collected Documents]
C2 --> C3[AI Classifies Case Type]
C3 --> C4{Need Lawyer?}
C4 -->|Yes| C5[Show Lawyer List with Requirements]
C4 -->|No| C6[Self Filing Option]
C5 --> C7[Prepare Petition Package]
C6 --> C7

D --> D1[Enter Client Details]
D1 --> D2[Upload Petition and Documents]
D2 --> D3[Select Case Type]
D3 --> C7

E --> E1[Enter FIR / Official Reference]
E1 --> E2[Upload FIR / Charge Sheet / Evidence]
E2 --> E3[AI Checks Criminal Section]
E3 --> C7

C7 --> G[AI Validation and Section Routing]
G --> H{Correct Section and Complete Documents?}

H -->|No| I[Mark Defect]
I --> J[Send Back for Correction]
J --> C7

H -->|Yes| K[Registry Accepts Filing]
K --> L[Hard Copy Submission / Verification]
L --> M[Generate / Record Case Number and CNR]
M --> N[Allocate Court Section / Judge as per Roster]
N --> O[Case Listed Before Judge / Cause List]

O --> P[Notice to Opposite Party]
P --> Q[Hearing and Arguments]
Q --> R[Soft Copy and Hard Copy Hearing Records Stored]
R --> S[Judgment / Final Order]

S --> T{Party Satisfied?}
T -->|Yes| U[Close Case File]
T -->|No| V[Appeal Analysis]
V --> W[Prepare Appeal Petition]
W --> C7

U --> X[Archive Digital and Physical Records]

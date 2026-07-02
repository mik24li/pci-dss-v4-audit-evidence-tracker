# PCI DSS v4.0 Audit Evidence Tracker (Excel)

This repository contains an Excel-based **Audit Evidence Tracker** designed for PCI DSS v4.0 assessments.  
It helps organize, track, and review audit evidence mapped to specific PCI DSS requirements, owners, and due dates, so QSAs and internal teams have a single source of truth during assessments.

---

## 1. Purpose

PCI DSS defines baseline technical, physical, and operational controls to protect cardholder data.
In practice, one of the biggest challenges is **collecting and managing evidence** across dozens of requirements, systems, and stakeholders.

This tracker is meant to:

- Centralize **all evidence requests** for PCI DSS v4.0 in one place.  
- Map each item to a **PCI DSS requirement, control owner, and system (CDE / connected systems)**.
- Track **status, review results, and gaps** so remediation can be prioritized before the QSA arrives.

---

## 2. File overview

Main file: `PCI_DSS_v4_Audit_Evidence_Tracker.xlsx`

The workbook is structured into three core sheets:

### 2.1 Evidence Tracker

A tabular view of all evidence items collected for the assessment. Typical columns include:

- `Evidence ID` – unique identifier for each request.  
- `Requirement` – PCI DSS v4.0 requirement (e.g., 1.1.1, 3.4.2, 10.1).
- `Requirement Description` – short summary of the requirement.  
- `System / Scope` – CDE or related system (e.g., payment gateway, firewall cluster, logging platform). 
- `Evidence Description` – what is being requested (e.g., firewall rule set, network diagram, key management policy, log sample).
- `Evidence Type` – policy, procedure, diagram, log export, report, config, ticket, etc. 
- `Owner` – team/person responsible (Network, Security, App, Infra, Vendor).  
- `Request Date` / `Due Date` – timeline for providing evidence.  
- `Status` – Not Started, In Progress, Received – Pending Review, Accepted, Rework Needed.  
- `Review Result` – Sufficient, Insufficient, Not Applicable, Follow-up Required.  
- `Evidence Location` – link/path to the repository or ticket (e.g., SharePoint, GRC tool, ticket ID). 
- `Comments` – notes from the auditor/assessor.  

This sheet is designed for filtering by requirement, system, owner, status, and due date, so you can quickly see **where evidence is missing or overdue**.

### 2.2 Requirement Control Map

A mapping of PCI DSS v4.0 requirements to typical evidence and control owners. Example entries are inspired by common evidence checklists:

- **Requirement 1 – Network security**  
  - Network diagrams, firewall rule sets, segmentation testing results, change management logs.  

- **Requirement 3 – Protect stored cardholder data**  
  - Encryption policies, key management procedures, cryptographic architecture documentation, data retention policy. 

- **Requirement 10 – Log and monitor all access**  
  - Audit logs, log retention policy, monitoring reports, threat detection logs, incident investigation records. 

- **Requirement 12 – Support information security with policies and programs**  
  - Information security policy, risk assessment reports, training records, incident response plan, third-party AOCs and contracts.  

This sheet helps users quickly identify **what evidence is typically expected per requirement** and who should provide it.

### 2.3 SOP / Usage Guide

A short, practical SOP that explains:

- **Scope** – The tracker is used for PCI DSS v4.0 assessments of the cardholder data environment (CDE) and connected systems.
- **Workflow** – How to log new evidence requests, assign owners, review evidence, and close items.  
- **Evidence standards** – What “good” evidence looks like (authoritative source, correct date range, sufficient detail).
- **Retention & audit trail** – Recommendations on storing and retaining evidence for future assessments and internal reviews.

---

## 3. How this helps in practice

Using a structured evidence tracker aligns with PCI DSS guidance on documentation and audit trails:

- QSAs can see **exactly which evidence** supports each requirement.  
- Internal teams can spot **gaps early** (missing diagrams, outdated policies, incomplete logs).  
- GRC and security leads can prioritize remediation and follow-up where evidence is weak or inconsistent.  

This Excel template is intentionally simple so it can be:

- Used standalone in smaller environments.  
- Or mirrored inside a GRC platform (ServiceNow GRC, ZenGRC, etc.) as a more automated workflow.

---

## 4. Who is this for?

- Security / GRC professionals preparing for **PCI DSS v4.0 assessments**.  
- Teams that want a **repeatable evidence collection process** instead of ad‑hoc email threads.  
- Candidates who need a **portfolio project** to demonstrate understanding of PCI DSS audit preparation in interviews.

---

## 5. How to use in your environment

1. **Customize the requirement list** to match your actual PCI DSS scope (merchant/service provider, SAQ type, etc.).
2. **Add your systems and owners** so each evidence item has a clear responsible team.  
3. **Run internal “mock audits”** using the tracker to identify missing documentation before a QSA review. 
4. Keep the file in a controlled repository and apply your organization’s **access and retention policies**.

---

## 6. Disclaimer

This tracker is a **supporting tool**, not an official PCI DSS document.  
For authoritative requirements and guidance, always refer to the PCI Security Standards Council documentation and PCI DSS v4.0 standard.

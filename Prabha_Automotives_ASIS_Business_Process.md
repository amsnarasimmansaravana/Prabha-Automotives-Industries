# Prabha Automotives Industries
## AS-IS Business Process Documentation
### Purchase Order | Gate Entry | Invoice Verification | SAP Posting | GRN Generation

---

| Document Attribute | Details |
|---|---|
| Document Title | AS-IS Business Process – Purchase Order, Gate Entry, Invoice Verification, SAP Posting & GRN Generation |
| Client Name | Prabha Automotives Industries |
| Industry | Automobile Manufacturing |
| Business Domain | Spare Parts Procurement & Vendor Management |
| Document Type | Business Requirement Documentation (BRD) / Process Analysis |
| Document Version | 1.0 |
| Document Status | Draft – For Review |
| Prepared By | Enterprise Business Analysis Team |
| Date | June 2026 |
| Classification | Internal – Confidential |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Client & Business Overview](#2-client--business-overview)
3. [Scope of the Document](#3-scope-of-the-document)
4. [Organizational Context & Departments Involved](#4-organizational-context--departments-involved)
5. [Actors – Roles and Responsibilities](#5-actors--roles-and-responsibilities)
6. [Complete AS-IS Business Process](#6-complete-as-is-business-process)
   - 6.1 [Step 1 – Purchase Order Creation](#61-step-1--purchase-order-creation)
   - 6.2 [Step 2 – Vendor Dispatch & Partial Delivery](#62-step-2--vendor-dispatch--partial-delivery)
   - 6.3 [Step 3 – Material Receiving at Gate](#63-step-3--material-receiving-at-gate)
   - 6.4 [Step 4 – Gate Entry Number Creation](#64-step-4--gate-entry-number-creation)
   - 6.5 [Step 5 – SAP Invoice Processing](#65-step-5--sap-invoice-processing)
   - 6.6 [Step 6 – Manual Verification](#66-step-6--manual-verification)
   - 6.7 [Step 7 – Gate Entry Mapping in SAP](#67-step-7--gate-entry-mapping-in-sap)
   - 6.8 [Step 8 – GRN Generation](#68-step-8--grn-generation)
7. [Exception Handling Process](#7-exception-handling-process)
8. [Business Rules](#8-business-rules)
9. [Data Elements & Data Model](#9-data-elements--data-model)
10. [Business Challenges – Detailed Analysis](#10-business-challenges--detailed-analysis)
11. [Business Risks](#11-business-risks)
12. [Pain Point Analysis](#12-pain-point-analysis)
13. [Process Flow Diagram](#13-process-flow-diagram)
14. [Swimlane Process Diagram](#14-swimlane-process-diagram)
15. [Sequence Diagram](#15-sequence-diagram)
16. [AS-IS Architecture Diagram](#16-as-is-architecture-diagram)
17. [Automation Opportunities – Future TO-BE Proposal](#17-automation-opportunities--future-to-be-proposal)
18. [AI Solution Recommendation](#18-ai-solution-recommendation)
19. [Future TO-BE Architecture](#19-future-to-be-architecture)
20. [Conclusion](#20-conclusion)
21. [Complete Implementation Action Plan & Project Tracker](#21-complete-implementation-action-plan--project-tracker)
    - 21.1 [Implementation Roadmap (Gantt)](#211-implementation-roadmap-gantt)
    - 21.2 [Master Action Item Register](#212-master-action-item-register)
    - 21.3 [Phase 1 – Foundation (Month 0–3)](#213-phase-1--foundation-month-03)
    - 21.4 [Phase 2 – Digitization & Rules (Month 3–6)](#214-phase-2--digitization--rules-month-36)
    - 21.5 [Phase 3 – Intelligence & Integration (Month 6–12)](#215-phase-3--intelligence--integration-month-612)
    - 21.6 [Phase 4 – Full Automation & AI (Month 12–18)](#216-phase-4--full-automation--ai-month-1218)
    - 21.7 [Ownership & RACI Matrix](#217-ownership--raci-matrix)
    - 21.8 [Dependency Map](#218-dependency-map)
    - 21.9 [Action Plan Status Dashboard](#219-action-plan-status-dashboard)

---

## 1. Executive Summary

Prabha Automotives Industries is an automobile manufacturing company engaged in the procurement of spare parts from multiple vendors. The current procurement-to-GRN workflow is predominantly manual, paper-based, and heavily dependent on human judgment at every critical decision point. This document captures the complete **AS-IS (Current State)** business process covering all stages from Purchase Order creation through Vendor Dispatch, Gate Entry, Invoice Verification, SAP Posting, and Goods Receipt Note (GRN) Generation.

The AS-IS process involves eight primary workflow steps, multiple exception paths, cross-departmental handoffs, physical document movement, and manual data re-entry into SAP. The absence of digital tracking, intelligent document processing, automated Purchase Order matching, and structured exception management creates significant operational inefficiencies, financial risks, compliance gaps, and inventory inaccuracies.

The key business pain points identified include:

- **Manual Purchase Order Search and Mapping** – SAP operators manually scan multiple Purchase Orders to find the correct PO for an invoice, with no intelligent matching.
- **No Digital Gate Entry Tracking** – Gate Entry Numbers are handwritten on physical invoices with no digital record or traceability.
- **Partial Delivery Complexity** – A single Purchase Order may have multiple deliveries and multiple invoices, creating mapping complexity that is handled entirely manually.
- **Exception Loops** – Any validation mismatch triggers a physical paper return cycle between departments, causing multi-day delays.
- **Wrong Purchase Order Closure** – Operators resort to selecting the closest available PO just to close transactions, causing financial inaccuracies in SAP.
- **No Audit Trail** – There is no system-generated audit log for any transaction step, creating compliance and reconciliation risks.

This document is intended to serve as the foundational input for Business Requirement Documentation (BRD), Functional Requirement Documentation (FRD), Solution Architecture Design, AI Automation Design, SAP Integration Planning, and Development Roadmap creation.

---

## 2. Client & Business Overview

### 2.1 Client Profile

| Attribute | Details |
|---|---|
| Client Name | Prabha Automotives Industries |
| Industry Sector | Automobile Manufacturing |
| Primary Business | Manufacturing of automobile components and spare parts |
| Key Business Activity | Procurement of spare parts from multiple vendors for manufacturing operations |
| Core ERP System | SAP (Enterprise Resource Planning) |
| Current Process Mode | Manual, Paper-Based, Human-Dependent |
| Process Maturity Level | Level 1 – Initial (Ad-hoc, manual, no consistent digital workflow) |

### 2.2 Business Context

Prabha Automotives Industries operates a high-volume spare parts procurement function that involves managing relationships with multiple vendors, receiving physical materials at a central warehouse, verifying and reconciling incoming goods against Purchase Orders, posting receipts in SAP, and generating Goods Receipt Notes (GRN) as official proof of receipt.

The procurement cycle is a critical business function because:

- Material availability directly impacts manufacturing schedules.
- Accurate GRN generation triggers vendor payment cycles.
- GST compliance depends on accurate invoice-to-PO matching.
- Inventory accuracy depends on correct received quantity posting in SAP.
- Financial reporting depends on accurate Purchase Order utilization and closing.

The current state of operations relies entirely on manual intervention, physical document handling, and SAP data entry without any supporting automation, intelligence, or digital tracking layer. This creates an environment where the business is continuously exposed to errors, delays, compliance gaps, and financial inaccuracies.

### 2.3 Business Areas in Scope

| Business Area | Description |
|---|---|
| Spare Parts Procurement | Raising and managing Purchase Orders for spare parts from vendors |
| Vendor Management | Communication, dispatch coordination, and reconciliation with vendors |
| Material Receiving | Physical receipt of materials at the organization's gate/warehouse |
| Gate Entry | Manual recording of incoming material and vehicle information |
| SAP Purchase Processing | Manual SAP data entry for invoice processing and PO matching |
| Goods Receipt Note (GRN) | Official documentation of received goods in the SAP system |

---

## 3. Scope of the Document

This document covers the complete end-to-end AS-IS business process from the moment a Purchase Order is created by the Purchase Department to the final generation of a Goods Receipt Note (GRN) in SAP. It includes:

- All primary process steps
- All actors and their individual roles
- All data elements exchanged between departments
- All business rules governing the process
- All exception paths and their handling
- All business challenges and root causes
- All business and financial risks
- Complete Mermaid-based process diagrams
- Detailed pain point analysis
- Automation opportunities and AI solution recommendations
- Future TO-BE architecture proposal

This document does **not** cover:
- Vendor contract management and negotiation
- Purchase Requisition workflow (pre-PO creation)
- Accounts Payable payment processing (post-GRN)
- SAP configuration details

---

## 4. Organizational Context & Departments Involved

The AS-IS workflow spans **seven primary departments** and one oversight function. Each department operates largely in silos with coordination happening through physical document exchange and verbal communication.

| Department | Primary Role in Process | Mode of Operation |
|---|---|---|
| Purchase Department | Creates and issues Purchase Orders | Manual – MS Excel / SAP |
| Vendor | Dispatches materials against PO | External – Physical Dispatch |
| Security / Gate Entry Team | Records incoming material and creates Gate Entry | Manual – Paper Register |
| Warehouse | Receives and stores physical materials | Manual – Physical Inspection |
| SAP Entry Team | Processes invoices and posts GRN in SAP | Manual – SAP System |
| GRN Team | Validates GRN and manages goods receipts | Manual – SAP + Paper |
| Accounts Department | Validates invoices for payment processing | Manual – Physical Documents |
| Management | Reviews process performance | Ad-hoc – No Dashboard |

---

## 5. Actors – Roles and Responsibilities

### 5.1 Purchase Department

The Purchase Department is the initiating actor of the entire procurement cycle. Their responsibilities include:

- **Purchase Order Creation**: The Purchase Department identifies the need for spare parts based on production requirements, minimum stock levels, or specific manufacturing orders. They create Purchase Orders in SAP or manually using standardized PO formats.
- **Vendor Selection**: They select the appropriate vendor based on approved vendor lists, historical pricing, negotiated rates, and material availability.
- **PO Distribution**: The Purchase Order is transmitted to the vendor through email, physical document, or portal. In the current process, this is done via email or printed document.
- **PO Tracking**: The department is responsible for tracking open Purchase Orders, pending deliveries, and over or under delivery situations.
- **PO Closure Oversight**: They are expected to ensure POs are closed accurately once full delivery is received. However, due to the manual nature of the process, PO closure is not always accurately tracked.
- **Partial Delivery Management**: When a vendor delivers partially, the Purchase Department must track remaining quantities and ensure subsequent deliveries occur.

**Key Business Challenge**: The Purchase Department has no real-time visibility into what quantities have been received against a PO, creating dependency on reports from the SAP team or physical verification.

---

### 5.2 Vendor

The Vendor is an external actor who is responsible for fulfilling the Purchase Order. Their role in the process includes:

- **Material Preparation**: Upon receiving the Purchase Order, the vendor prepares the materials, packages them appropriately, and arranges transportation.
- **Tax Invoice Generation**: The vendor generates a Tax Invoice complying with GST regulations. The invoice includes Invoice Number, Date, Vendor GST Number, Buyer GST Number, Part Number, Description, Quantity, Unit Rate, Total Amount, and applicable GST breakup (CGST/SGST/IGST).
- **Delivery Challan (if applicable)**: For partial deliveries or non-taxable movement, a Delivery Challan may accompany the goods.
- **Vehicle Dispatch**: The vendor arranges transportation through their own fleet or a third-party logistics provider. The vehicle number is communicated to the buyer.
- **Partial Delivery Decisions**: In many cases, vendors deliver partial quantities due to stock shortages, production delays, or logistical constraints. The vendor may not always proactively communicate the partial delivery to the Purchase Department.

**Key Business Challenge**: Prabha Automotives has no automated notification from the vendor when a shipment is dispatched, creating situations where the Gate Entry team receives materials without prior notification.

---

### 5.3 Gate Entry Team (Security / Receiving)

The Gate Entry Team operates at the physical entry point of the Prabha Automotives facility. They are the first internal touchpoint when vendor materials arrive.

- **Material Receipt Recording**: Upon arrival of a vehicle, the Gate Entry operator inspects and records all incoming goods manually in a physical register.
- **Document Collection**: The operator collects the physical Tax Invoice and Delivery Challan from the vehicle driver.
- **Gate Entry Number Generation**: The operator manually generates a sequential Gate Entry Number (e.g., GE000145) from the physical register.
- **GRN Decision**: The operator makes the initial decision on whether a GRN is required for the incoming material. This determination is based on the type of material and whether it is a purchased item requiring SAP posting.
- **Physical Invoice Annotation**: The operator writes the Gate Entry Number on the backside of the physical Tax Invoice paper, which serves as the linking reference between the physical receipt and SAP.
- **Invoice Sealing and Transfer**: The annotated invoice is sealed and physically handed to the SAP Entry Team for further processing.
- **Exception Handling**: When the SAP team identifies errors, the physical invoice is returned to the Gate Entry team for correction, and the team must manually investigate and rectify discrepancies.

**Key Business Challenge**: The Gate Entry Team has no digital system. All records are in a physical register, making it impossible to query or cross-verify gate entry numbers quickly.

---

### 5.4 Warehouse

The Warehouse team is responsible for the physical storage and management of received materials.

- **Material Inspection**: The warehouse team physically inspects received materials against the Delivery Challan and Tax Invoice for quantity and quality.
- **Material Storage**: Materials are placed in designated storage locations within the warehouse.
- **Discrepancy Reporting**: If physical quantities do not match document quantities, the warehouse raises a discrepancy, which must be resolved before GRN posting.
- **Material Availability**: The warehouse ensures that materials are available for production scheduling. Delayed GRN postings directly impact warehouse reporting.

**Key Business Challenge**: Warehouse physical stock records are not synchronized in real-time with SAP because GRN posting depends on the SAP team's processing speed, creating inventory accuracy gaps.

---

### 5.5 SAP Operator (SAP Entry Team)

The SAP Operator is the most critical actor in the current AS-IS process and carries the highest manual burden.

- **Invoice Receipt**: The SAP operator receives the sealed physical invoice from the Gate Entry team.
- **Invoice Number Entry in SAP**: The operator manually types the Invoice Number into SAP to retrieve vendor information.
- **Purchase Order Search**: Since SAP does not automatically map an invoice to a Purchase Order, the operator must manually search for the correct PO using multiple search criteria including Vendor Name, Part Number, Quantity, Rate, and approximate matches.
- **PO Comparison**: The operator manually opens and compares multiple Purchase Orders until the correct one is identified.
- **Manual Validation**: All invoice fields — quantity, rate, GST, vendor, branch, part number — are manually validated against the selected Purchase Order.
- **Gate Entry Mapping**: The operator searches for and maps the handwritten Gate Entry Number from the physical invoice into SAP.
- **Posting Decision**: Based on successful validation, the operator posts the transaction in SAP.
- **Exception Management**: When any validation fails, the operator manually writes remarks on the physical invoice and sends it back to the Gate Entry team.

**Key Business Challenge**: The SAP operator is a single point of failure and knowledge dependency. The accuracy of the entire transaction depends on their individual judgment and experience. Volume spikes cause significant backlogs.

---

### 5.6 GRN Team

The GRN Team is responsible for confirming and managing the Goods Receipt Notes generated by SAP.

- **GRN Validation**: After the SAP operator posts the transaction, the GRN team validates the GRN output for correctness.
- **GRN Record Management**: The team maintains records of all GRNs and links them to corresponding Purchase Orders and invoices.
- **Pending GRN Tracking**: The GRN team tracks POs that have not yet received GRNs and follows up with the SAP team.
- **Partial GRN Management**: For partial deliveries, the team ensures that open quantities on the PO are correctly reflected for future deliveries.

**Key Business Challenge**: GRN generation is entirely dependent on SAP posting completion. Any bottleneck in the SAP Entry Team directly delays GRN availability, impacting downstream processes.

---

### 5.7 Accounts Department

The Accounts Department handles vendor payment processing and GST compliance.

- **Invoice Verification for Payment**: The accounts team verifies physical invoices against GRN records before approving vendor payments.
- **GST Reconciliation**: They reconcile GST amounts on vendor invoices against the GST portal (GSTR-2A/2B matching).
- **Payment Processing**: After GRN confirmation, the accounts team initiates payment to the vendor within agreed payment terms.
- **Dispute Management**: When invoice amounts do not match GRN values, the accounts team raises disputes with vendors.
- **Financial Reporting**: Monthly and quarterly financial reports depend on accurate and timely GRN generation to correctly record material costs.

**Key Business Challenge**: Delayed GRN generation directly delays vendor payment cycles, damaging vendor relationships and potentially attracting penalties. GST input credit cannot be claimed until invoices are properly matched and posted.

---

### 5.8 Management

Management is the oversight actor responsible for overall process governance and performance monitoring.

- **Process Performance Review**: Management reviews procurement cycle efficiency, turnaround times, and vendor performance.
- **Issue Escalation**: When process bottlenecks escalate, management intervenes to resolve cross-departmental conflicts.
- **Compliance Oversight**: Management is accountable for GST compliance, audit readiness, and financial accuracy.

**Key Business Challenge**: Management has no real-time dashboard or analytics. Process visibility depends on periodic manual reports, making proactive intervention impossible.

---

## 6. Complete AS-IS Business Process

### 6.1 Step 1 – Purchase Order Creation

**Actor**: Purchase Department

**Trigger**: Production requirement, minimum stock threshold, or specific material request.

**Detailed Process Description**:

The procurement cycle begins when the Purchase Department identifies a requirement for spare parts. This identification may arise from:

- **Production Planning**: The manufacturing team communicates material shortages.
- **Minimum Stock Level Breach**: When warehouse stock falls below a defined minimum quantity.
- **Special Requirements**: One-time or project-specific material needs.

The Purchase Department creates a Purchase Order in SAP or using manual documentation. The PO is a legally binding procurement document that specifies the exact terms under which Prabha Automotives will purchase materials from the selected vendor.

**Purchase Order Fields and Content**:

| PO Field | Description | Example |
|---|---|---|
| PO Number | Unique system-generated or manually assigned identifier | PO10025 |
| Vendor Name | Registered name of the supplying vendor | ABC Pvt Ltd |
| Vendor Code | Internal code assigned to the vendor in SAP | V00234 |
| Branch Information | Prabha Automotives branch receiving the material | Chennai Branch |
| PO Date | Date of PO creation | 01-Jun-2026 |
| Delivery Date | Expected delivery date | 10-Jun-2026 |
| Part Number | Unique identifier for the spare part | PN-4521-B |
| Part Description | Descriptive name of the spare part | Clutch Plate Assembly |
| Ordered Quantity | Total quantity ordered | 100 Units |
| Unit Rate | Price per unit agreed with vendor | ₹ 450.00 |
| Total Amount | Ordered Quantity × Unit Rate | ₹ 45,000.00 |
| GST Rate | Applicable GST percentage | 18% |
| CGST Amount | Central GST component | ₹ 4,050.00 |
| SGST Amount | State GST component | ₹ 4,050.00 |
| Total Invoice Value | Total Amount + GST | ₹ 53,100.00 |
| Delivery Terms | Freight terms (Ex-Works, FOB, etc.) | Ex-Works |
| Payment Terms | Payment period from GRN date | 30 Days from GRN |

**Example Purchase Order**:

> **PO Number**: PO10025
>
> **Vendor**: ABC Pvt Ltd
>
> | Line Item | Part Number | Description | Ordered Qty | Unit Rate | Total |
> |---|---|---|---|---|---|
> | 1 | PN-4521-B | Clutch Plate Assembly | 100 | ₹ 450 | ₹ 45,000 |
> | 2 | PN-7832-A | Brake Shoe Set | 50 | ₹ 280 | ₹ 14,000 |
>
> **Sub Total**: ₹ 59,000 | **GST (18%)**: ₹ 10,620 | **Grand Total**: ₹ 69,620

**Key Points**:

- A single Purchase Order may contain multiple line items (multiple parts).
- The PO is transmitted to the vendor through email, fax, or physical copy.
- Once sent, the PO is considered open until all quantities are fully received or the PO is manually closed.
- There is no automated status tracking between PO creation and material receipt.

---

### 6.2 Step 2 – Vendor Dispatch & Partial Delivery

**Actor**: Vendor (External)

**Trigger**: Receipt of Purchase Order from Prabha Automotives.

**Detailed Process Description**:

Upon receiving the Purchase Order, the vendor reviews the requirements and begins material preparation. However, in the current business context, **partial delivery is a frequent and significant occurrence** that creates downstream complexity in the entire matching and verification process.

**Reasons for Partial Delivery**:

| Reason | Description |
|---|---|
| Stock Shortage | Vendor does not have sufficient inventory to fulfill the complete PO quantity |
| Production Delay | Vendor's manufacturing is delayed, allowing only partial dispatch |
| Partial Shipment | Vendor deliberately splits shipment for logistical reasons |
| Back Order | A portion of the PO is placed on back-order for future delivery |
| Business Constraints | Financial, capacity, or contractual constraints limit dispatch quantity |
| Quality Hold | Some items are held for quality inspection before dispatch |

**Example of Partial Delivery Scenario**:

> **Purchase Order PO10025** – Ordered Quantity: **100 Units** (Clutch Plate Assembly)
>
> - **Delivery 1**: Vendor dispatches **60 Units** → Invoice INV-V-001 (Qty: 60)
> - **Delivery 2**: Vendor dispatches **30 Units** → Invoice INV-V-002 (Qty: 30)
> - **Delivery 3**: Vendor dispatches **10 Units** → Invoice INV-V-003 (Qty: 10)
> - **Total Received**: 100 Units → PO10025 Fully Closed

**Documents Dispatched by Vendor**:

| Document | Description | Mandatory |
|---|---|---|
| Tax Invoice | GST-compliant invoice with full billing details | Yes |
| Delivery Challan | Document accompanying goods for non-taxable movement | If applicable |
| Packing List | List of packages with part numbers and quantities | Sometimes |
| E-Way Bill | Government-mandated document for goods movement above ₹50,000 | Yes (if applicable) |
| Test Certificate | Quality certificate for specific parts | If required |

**Complex Business Scenarios**:

1. **One PO – Multiple Deliveries – Multiple Invoices**: A single PO may receive materials in 3–5 separate deliveries, each with a separate invoice. The SAP operator must match all these invoices to the same PO.

2. **One Invoice – Multiple Parts**: A single vendor invoice may include multiple spare parts belonging to different PO line items, requiring the operator to split the matching across multiple PO lines.

3. **Delivery Quantity Mismatch**: The quantity physically delivered may not match the quantity shown on the Tax Invoice due to damages in transit, short loading, or count errors.

4. **Invoice Date vs. Delivery Date Mismatch**: The vendor may pre-date the invoice, causing GST compliance issues.

---

### 6.3 Step 3 – Material Receiving at Gate

**Actor**: Gate Entry Team (Security / Receiving Operator)

**Trigger**: Vendor vehicle arrives at the facility gate with materials and documents.

**Detailed Process Description**:

When a vendor's vehicle arrives at the facility gate, the Gate Entry operator initiates the material receiving process. This is a critical step because the information recorded here forms the physical record of what was received, when it was received, and from whom.

**Process Actions**:

1. The Gate Entry operator receives the physical Tax Invoice and Delivery Challan from the vehicle driver.
2. The operator performs a visual inspection to confirm the number of packages matches the invoice.
3. The operator manually records the following information in the Gate Entry Register (physical paper register):

**Gate Entry Register Fields**:

| Field | Description | Entry Method |
|---|---|---|
| Date | Date of material arrival | Manual entry |
| Time | Time of vehicle arrival | Manual entry |
| Invoice Number | Invoice number from vendor's Tax Invoice | Manual copy from invoice |
| Invoice Date | Date on the vendor's invoice | Manual copy from invoice |
| Vendor Name | Name of the supplying vendor | Manual entry |
| Vehicle Number | Vehicle registration number | Manual from vehicle |
| Driver Name | Name of the vehicle driver | Manual from driver |
| Number of Packages | Total number of packages/boxes delivered | Physical count |
| Received Quantity | Total quantity of items received | Manual count |
| Part Number | Part number of the material received | Manual copy from invoice |
| Material Description | Description of the received material | Manual copy from invoice |
| Invoice Amount | Amount stated on the invoice | Manual copy from invoice |

4. **GRN Required Decision**: The operator makes a critical process-branching decision:

   - **GRN Required: YES** → The material is a purchased item requiring SAP posting and GRN generation. The process continues through the full workflow.
   - **GRN Required: NO** → The material does not require a GRN (e.g., returnable packaging, samples, free replacements). Only Gate Entry is recorded and the process ends here.

**Decision Logic**:

The GRN Required decision is currently based on the operator's knowledge and judgment. There is no formal decision tree, business rule engine, or system prompt. This introduces the risk of incorrect decisions being made, particularly for new operators or unusual material types.

---

### 6.4 Step 4 – Gate Entry Number Creation

**Actor**: Gate Entry Team (Operator)

**Trigger**: Completion of Gate Entry Register recording.

**Detailed Process Description**:

After recording the material receipt in the physical register, the Gate Entry operator generates a **Gate Entry Serial Number**. This number serves as the critical linking identifier that connects the physical receipt event to the SAP posting.

**Gate Entry Number Format**: `GE` followed by a 6-digit sequential number.
**Example**: `GE000145`

**Process Actions**:

1. The operator determines the next available Gate Entry serial number from the physical register.
2. The Gate Entry number is **manually written on the backside of the physical Tax Invoice paper** using a pen or stamp.
3. The invoice paper is reviewed by the operator and a supervisor (if available).
4. The physical invoice, now annotated with the Gate Entry Number on the back, is **sealed** (e.g., placed in an envelope or folded and stapled).
5. The sealed invoice is physically carried by the operator or a runner to the SAP Entry Team's workstation.

**Critical Problem Points**:

- **No Digital Record**: The Gate Entry Number exists only in the physical register and on the back of the invoice paper. There is no digital database entry.
- **Handwriting Legibility**: Handwritten Gate Entry Numbers may be misread by the SAP operator, causing failures at the SAP mapping stage.
- **Sequential Number Management**: If the physical register is misplaced, damaged, or has incorrect sequence numbers, the integrity of Gate Entry numbering is compromised.
- **No Timestamps on Invoice**: The time between Gate Entry and SAP handoff is not recorded, making process time measurement impossible.
- **Physical Loss Risk**: The sealed invoice can be lost, damaged, or misfiled during physical transfer between departments.
- **No Acknowledgment Receipt**: When the SAP team receives the invoice, there is no formal acknowledgment of receipt, making it impossible to track where a document is in the process.

---

### 6.5 Step 5 – SAP Invoice Processing

**Actor**: SAP Operator

**Trigger**: Receipt of the sealed physical invoice from the Gate Entry Team.

**Detailed Process Description**:

The SAP Invoice Processing step is the most complex and error-prone step in the entire AS-IS workflow. The SAP operator receives a sealed physical invoice and must manually navigate SAP to identify the correct Purchase Order for the invoice — a process that has no intelligent system assistance.

**Sub-Step 5.1 – Invoice Number Entry**:

The operator opens the relevant SAP transaction (typically MIRO – Logistics Invoice Verification or a custom transaction) and manually types the Invoice Number from the physical document.

SAP responds by retrieving basic Vendor Information linked to the entered vendor details. However, SAP does **not** automatically suggest or identify the matching Purchase Order.

**Sub-Step 5.2 – Purchase Order Search (The Critical Challenge)**:

Since SAP cannot automatically identify which Purchase Order belongs to the incoming invoice, the SAP operator must conduct a **fully manual Purchase Order search**. This is the single most time-consuming and error-prone activity in the entire process.

**Manual Search Methods Used by Operator**:

| Search Method | Description | Reliability |
|---|---|---|
| Vendor Name | Search all open POs for the vendor | Medium – Multiple POs per vendor |
| Part Number | Search POs containing the specific part | Medium – Part may appear in multiple POs |
| Quantity Match | Compare invoice quantity to PO quantities | Low – Partial deliveries complicate this |
| Rate Match | Compare invoice unit rate to PO rate | Medium – Rate may have changed |
| Approximate Quantity | Look for POs with quantities close to invoice | Low – Unreliable for partial deliveries |
| Approximate Rate | Look for POs with rates close to invoice | Low – Rate variations exist |
| Date Range | Filter POs by creation date range | Medium – Useful for narrowing |

**Manual PO Opening and Comparison**:

The operator manually opens POs one by one and compares each PO's details (part number, quantity, rate, vendor, branch, GST) against the invoice. In a high-volume scenario, the operator may open and compare:

> **PO1** → Not matching
> **PO2** → Not matching
> **PO3** → Partial match but wrong quantity
> **PO4** → Matching vendor but different part
> **PO5** → Correct match ✓

**The Worst-Case Business Scenario – Wrong PO Selection**:

When no exact PO match is found (which can happen due to partial deliveries, rate discrepancies, or PO data inconsistencies), the SAP operator resorts to:

> *"If no exact Purchase Order is found, the operator selects a Purchase Order having the lowest remaining quantity just to close the Purchase Order."*

This is one of the most significant business problems in the entire workflow because:

- The wrong PO is marked as partially or fully received in SAP.
- The correct PO remains open with incorrect remaining quantities.
- Financial accruals against the wrong PO distort cost center reporting.
- Vendor reconciliation becomes inaccurate.
- Audit trails show incorrect PO consumption.
- The matching error may not be discovered until month-end reconciliation, by which time multiple subsequent transactions have compounded the error.

---

### 6.6 Step 6 – Manual Verification

**Actor**: SAP Operator

**Trigger**: A Purchase Order has been tentatively selected.

**Detailed Process Description**:

Once the operator has identified a candidate Purchase Order, a comprehensive manual verification is performed by comparing every relevant field from the physical invoice against the PO data in SAP.

**Verification Checklist**:

| Verification Item | Invoice Source | SAP Source | Verification Method |
|---|---|---|---|
| Invoice Quantity | Physical Invoice | PO Remaining Quantity | Manual comparison |
| Part Number | Physical Invoice | PO Line Item | Manual comparison |
| Part Description | Physical Invoice | PO Line Item | Manual comparison |
| Unit Price | Physical Invoice | PO Unit Rate | Manual comparison |
| Vendor Name | Physical Invoice | PO Vendor | Manual comparison |
| Vendor GST Number | Physical Invoice | Vendor Master in SAP | Manual comparison |
| Branch Number | Physical Invoice | PO Branch | Manual comparison |
| Invoice Amount | Physical Invoice | Calculated PO Value | Manual arithmetic check |
| GST Amount | Physical Invoice | Calculated from PO Rate | Manual arithmetic check |
| Tax Components | Physical Invoice (CGST/SGST/IGST) | Tax configuration in SAP | Manual comparison |
| Invoice Date | Physical Invoice | PO Date Range | Manual validation |
| Delivery Terms | Physical Invoice | PO Terms | Manual comparison |

**Challenges in Manual Verification**:

- **Human Fatigue**: High volumes of invoices processed daily increase the probability of human error.
- **No Structured Checklist Tool**: Operators rely on individual memory and experience to perform the verification. There is no system-enforced checklist.
- **No Tolerance Rules**: There is no formal business rule defining acceptable tolerance for quantity or rate differences (e.g., ±2%). Operators make subjective decisions.
- **Multi-Invoice Scenario**: When a single invoice contains multiple parts mapped to different PO line items, the operator must validate each line item independently, significantly increasing complexity and error risk.

---

### 6.7 Step 7 – Gate Entry Mapping in SAP

**Actor**: SAP Operator

**Trigger**: Manual verification has been successfully completed.

**Detailed Process Description**:

SAP contains a designated field for Gate Entry Number. The SAP operator must enter the Gate Entry Number that was handwritten on the back of the physical invoice by the Gate Entry operator.

**Process Actions**:

1. The SAP operator physically flips the invoice to read the Gate Entry Number written on the back.
2. The operator manually types the Gate Entry Number into the SAP Gate Entry field.
3. SAP validates the entered Gate Entry Number against its database.
4. If the Gate Entry Number is valid, SAP retrieves the linked Gate Entry record and associates it with the current invoice posting.
5. The operator confirms the mapping.

**Critical Failure Point**:

> *"If Gate Entry Number is incorrect, the SAP process cannot continue."*

Scenarios that cause Gate Entry Number failures:

| Failure Scenario | Root Cause | Business Impact |
|---|---|---|
| Illegible handwriting | Gate Entry Number written unclearly | SAP operator types wrong number → Posting fails |
| Wrong number written | Gate Entry operator made a manual error | Transaction blocked → Physical return process initiated |
| Gate Entry not created | Material received but Gate Entry skipped | SAP posting impossible → GRN delayed |
| Duplicate Gate Entry | Same number used for two different deliveries | Wrong record mapped → Financial error |
| Gate Entry number not in SAP | SAP and physical register out of sync | Posting blocked → Investigation required |

---

### 6.8 Step 8 – GRN Generation

**Actor**: SAP Operator / GRN Team

**Trigger**: All validations (Steps 6 and 7) completed successfully.

**Detailed Process Description**:

Upon successful completion of all manual validations and Gate Entry mapping, the SAP operator clicks the **OK / Post** button in SAP. SAP then:

1. **Creates a Material Document** – SAP posts the goods receipt against the identified Purchase Order, reducing the open PO quantity by the received quantity.
2. **Generates the GRN Number** – SAP automatically generates a unique Goods Receipt Note (GRN) number. Example: `GRN5000234789`
3. **Updates Inventory** – SAP updates the warehouse inventory to reflect the received quantity.
4. **Updates Purchase Order Status** – The consumed quantity is deducted from the PO's open quantity. If the full PO quantity is received, the PO is marked as fully received.
5. **Creates Accounting Entry** – SAP generates the corresponding accounting entries (Goods Receipt / Invoice Receipt) for financial reporting.
6. **GRN Document Printing** – The GRN document is printed and filed by the GRN team.

**GRN Document Contents**:

| GRN Field | Description |
|---|---|
| GRN Number | System-generated unique GRN identifier |
| GRN Date | Date of GRN generation |
| PO Number | Purchase Order reference |
| Vendor Name | Supplying vendor |
| Invoice Number | Vendor Tax Invoice reference |
| Gate Entry Number | Gate Entry reference |
| Part Number | Received part identifier |
| Part Description | Description of received part |
| Received Quantity | Quantity posted against GRN |
| Unit Rate | Price per unit |
| GRN Value | Total value of goods received |
| GST Amount | Tax amount posted |
| Branch | Receiving branch |

**Downstream Impact of GRN**:

- **Accounts Payable**: The Accounts Department uses the GRN to process vendor payment within agreed payment terms.
- **Inventory Management**: Warehouse inventory is updated in SAP based on GRN quantity.
- **Financial Reporting**: Material costs are recorded in the correct cost center and GL account.
- **GST Compliance**: ITC (Input Tax Credit) can be claimed only after the GRN is posted against a valid GST invoice.

---

## 7. Exception Handling Process

The AS-IS exception handling process is entirely manual and creates significant delays through a physical document return cycle.

### 7.1 Exception Triggers

The following conditions prevent the SAP operator from completing the posting and trigger the exception process:

| Exception Condition | Description |
|---|---|
| Incorrect Gate Entry Number | The Gate Entry Number written on the invoice does not exist in SAP or is misread |
| Quantity Mismatch | The invoice quantity does not match the expected PO quantity or received quantity |
| Vendor Mismatch | The vendor on the invoice does not match the PO vendor |
| GST Number Mismatch | The GST number on the invoice does not match the vendor master in SAP |
| Branch Mismatch | The branch code on the invoice does not match the PO |
| Invoice Not Found | The invoice number does not exist or has already been processed (potential duplicate) |
| Purchase Order Not Found | No matching PO can be identified for the invoice |
| Wrong PO Selected | A PO was selected but subsequent validation reveals it is incorrect |
| Rate Discrepancy | The invoice unit rate deviates significantly from the PO rate |
| Missing Invoice | The physical invoice has not been received or has been misplaced |
| Duplicate Invoice | The same invoice number has already been posted in SAP |

### 7.2 Exception Handling Workflow

When an exception occurs, the following manual process is triggered:

**Step E1**: The SAP operator identifies the specific discrepancy or error condition.

**Step E2**: The SAP operator **manually writes remarks on the physical invoice paper**. The remarks describe the specific problem encountered (e.g., "Gate Entry Number GE000145 not found in SAP – Please verify").

**Step E3**: The SAP operator physically sends the invoice back to the Gate Entry Team. This physical transfer may take hours depending on the physical distance between workstations and availability of personnel.

**Step E4**: The Gate Entry Team receives the returned invoice and reads the written remarks.

**Step E5**: The Gate Entry operator manually investigates the issue by referring to the physical Gate Entry Register.

**Step E6**: Once the issue is identified and corrected, the Gate Entry operator updates the register, re-annotates the invoice with the correct information, and sends the invoice back to the SAP team.

**Step E7**: The SAP operator receives the corrected invoice and re-initiates the entire SAP processing workflow from Step 5.

**Step E8**: If the correction resolves all validation issues, the process proceeds to GRN generation. If a new exception is encountered, the cycle repeats.

### 7.3 Impact of Exception Handling

| Metric | Impact |
|---|---|
| Average Cycle Time per Exception | 2–4 hours per exception loop |
| Maximum Exception Loops | 3–5 loops observed for complex cases |
| Total Delay per Complex Invoice | 1–3 business days |
| Invoices in Exception Queue | No tracking – unknown |
| Exception Resolution Accountability | No owner – no escalation path |
| Audit Visibility of Exception | Zero – no digital record of exceptions |

---

## 8. Business Rules

The following business rules govern the AS-IS procurement and GRN process at Prabha Automotives Industries.

### 8.1 Purchase Order Rules

| Rule ID | Business Rule | Description |
|---|---|---|
| BR-PO-001 | A Purchase Order must be created before any material can be received against it | No GRN can be generated without a matching PO in SAP |
| BR-PO-002 | Partial delivery is allowed against a Purchase Order | A vendor may deliver less than the ordered quantity; the PO remains open for the balance |
| BR-PO-003 | Multiple deliveries are allowed against a single Purchase Order | A PO may receive materials in multiple shipments over time |
| BR-PO-004 | A Purchase Order remains open until the full ordered quantity is received | The PO is only closed when cumulative received quantity equals ordered quantity |
| BR-PO-005 | Invoice quantity received against a PO cannot exceed the remaining open PO quantity without explicit business approval | Over-delivery requires a separate business approval and process |
| BR-PO-006 | One Purchase Order may have multiple invoices associated with it | Each partial delivery generates a separate invoice |
| BR-PO-007 | A single invoice may reference multiple PO line items | When a vendor consolidates multiple parts into one invoice |

### 8.2 Gate Entry Rules

| Rule ID | Business Rule | Description |
|---|---|---|
| BR-GE-001 | A Gate Entry Number must exist and be valid in SAP before invoice posting can proceed | SAP will not accept a Gate Entry mapping if the number does not exist |
| BR-GE-002 | Each physical delivery must have a unique Gate Entry Number | The same Gate Entry Number cannot be used for two different deliveries |
| BR-GE-003 | The Gate Entry Number must be written on the physical invoice before it is sent to the SAP team | This is the physical linking mechanism in the current process |
| BR-GE-004 | Gate Entry must be created on the date of material receipt | Back-dated or future-dated Gate Entries are not allowed |
| BR-GE-005 | The GRN Required decision must be made at Gate Entry | Only materials marked as "GRN Required: YES" proceed to SAP posting |

### 8.3 Invoice Verification Rules

| Rule ID | Business Rule | Description |
|---|---|---|
| BR-INV-001 | The GST Number on the vendor invoice must match the vendor's registered GST Number in SAP vendor master | GST mismatch is a blocking exception |
| BR-INV-002 | The Branch Number on the invoice must match the branch specified in the Purchase Order | Branch mismatch blocks SAP posting |
| BR-INV-003 | Duplicate invoices (same invoice number from the same vendor) must not be posted | Duplicate invoice detection is currently manual |
| BR-INV-004 | The invoice date must be within the validity period of the Purchase Order | Post-expiry invoices require special handling |
| BR-INV-005 | The unit rate on the invoice should match the PO rate within an acceptable tolerance | Currently no formal tolerance rule exists |

### 8.4 GRN Generation Rules

| Rule ID | Business Rule | Description |
|---|---|---|
| BR-GRN-001 | GRN is generated only after successful completion of all mandatory validations | Any open exception prevents GRN posting |
| BR-GRN-002 | GRN quantity must equal the physically received and verified quantity | GRN cannot be posted for quantities not physically received |
| BR-GRN-003 | Each GRN must be linked to exactly one Gate Entry Number | One-to-one mapping between Gate Entry and GRN |
| BR-GRN-004 | GRN generation triggers automatic inventory update in SAP | Stock levels are updated only upon GRN posting |
| BR-GRN-005 | GRN triggers accounts payable entry | Vendor liability is recorded in SAP only after GRN |

---

## 9. Data Elements & Data Model

### 9.1 Complete Data Element Catalogue

| Field Name | Data Type | Source | Destination | Mandatory | Description |
|---|---|---|---|---|---|
| PO Number | Alphanumeric | Purchase Department / SAP | SAP / Invoice / GRN | Yes | Unique identifier for the Purchase Order. Example: PO10025 |
| PO Date | Date | Purchase Department | SAP | Yes | Date on which the Purchase Order was created |
| PO Status | Enumerated | SAP | SAP | Yes | Open, Partially Received, Fully Received, Closed, Cancelled |
| Invoice Number | Alphanumeric | Vendor | SAP / Gate Entry | Yes | Unique invoice number generated by the vendor. Example: INV-V-001 |
| Invoice Date | Date | Vendor | SAP | Yes | Date of the vendor's Tax Invoice |
| Vendor Name | Text | Vendor / SAP Vendor Master | SAP | Yes | Legal name of the supplying vendor. Example: ABC Pvt Ltd |
| Vendor Code | Alphanumeric | SAP Vendor Master | SAP | Yes | Internal SAP identifier for the vendor |
| Vendor GST Number | Alphanumeric (15 chars) | Vendor Invoice | SAP Vendor Master | Yes | GSTIN of the vendor. Must match SAP vendor master |
| Buyer GST Number | Alphanumeric (15 chars) | Prabha Automotives | Invoice | Yes | GSTIN of Prabha Automotives (buyer) |
| Part Number | Alphanumeric | Purchase Department / Vendor | SAP | Yes | Unique identifier for the spare part. Example: PN-4521-B |
| Part Description | Text | Purchase Department / Vendor | SAP | Yes | Descriptive name of the spare part |
| Ordered Quantity | Numeric | Purchase Department | SAP PO | Yes | Total quantity ordered on the Purchase Order |
| Received Quantity | Numeric | Gate Entry / Warehouse | SAP | Yes | Quantity physically received and entered at Gate Entry |
| Pending Quantity | Numeric (Calculated) | SAP | SAP | Yes | Ordered Quantity minus Cumulative Received Quantity |
| Invoice Quantity | Numeric | Vendor Invoice | SAP | Yes | Quantity shown on the vendor's Tax Invoice |
| Unit Price | Currency | Purchase Department / Vendor | SAP PO / Invoice | Yes | Price per unit of the spare part |
| Invoice Amount | Currency | Vendor Invoice | SAP | Yes | Total pre-tax amount on the invoice |
| CGST Amount | Currency | Vendor Invoice | SAP | If applicable | Central Goods and Services Tax amount |
| SGST Amount | Currency | Vendor Invoice | SAP | If applicable | State Goods and Services Tax amount |
| IGST Amount | Currency | Vendor Invoice | SAP | If applicable | Integrated Goods and Services Tax amount (for inter-state) |
| Total Invoice Value | Currency | Vendor Invoice | SAP | Yes | Invoice Amount + Total GST |
| Vehicle Number | Alphanumeric | Vendor / Driver | Gate Entry Register | Yes | Vehicle registration number of the delivery vehicle |
| Driver Name | Text | Driver | Gate Entry Register | No | Name of the vehicle driver |
| Number of Packages | Numeric | Physical Count | Gate Entry Register | Yes | Total number of packages/boxes delivered |
| Gate Entry Number | Alphanumeric | Gate Entry Team | Gate Entry Register / Invoice / SAP | Yes | Sequential Gate Entry reference. Example: GE000145 |
| Gate Entry Date | Date | Gate Entry Team | Gate Entry Register | Yes | Date of Gate Entry creation |
| Gate Entry Time | Time | Gate Entry Team | Gate Entry Register | Yes | Time of Gate Entry creation |
| GRN Required Flag | Boolean (Yes/No) | Gate Entry Team | Gate Entry Register | Yes | Whether GRN processing is required for this receipt |
| Branch Number | Alphanumeric | Purchase Order | SAP / Invoice | Yes | Receiving branch identifier within Prabha Automotives |
| Delivery Date | Date | Vendor / Gate Entry | Gate Entry / SAP | Yes | Date materials were physically delivered |
| GRN Number | Alphanumeric | SAP (System Generated) | SAP / GRN Team / Accounts | Yes | SAP-generated Goods Receipt Note number. Example: GRN5000234789 |
| GRN Date | Date | SAP (System Generated) | SAP | Yes | Date on which the GRN was posted in SAP |
| GRN Value | Currency | SAP (Calculated) | SAP | Yes | Received Quantity × Unit Price |
| Status | Enumerated | SAP / Process | SAP | Yes | Invoice processing status: Pending, In Progress, Posted, Exception, Rejected |
| Remarks | Text | SAP Operator / Gate Entry | Physical Invoice / SAP | No | Manual remarks written during exception handling |
| Exception Code | Text | SAP Operator | Physical Invoice | No | Description of the specific exception encountered |
| Delivery Challan Number | Alphanumeric | Vendor | Gate Entry Register | If applicable | Number of the Delivery Challan accompanying the goods |
| E-Way Bill Number | Alphanumeric | Vendor | Gate Entry Register | If applicable | Government-issued E-Way Bill for goods movement |

### 9.2 Data Relationship Model

```
PURCHASE ORDER (1) ────────────── (M) INVOICE
     │                                    │
     │                                    │
     │ (1)                               (M)
     │                                    │
PURCHASE ORDER LINE ITEM           INVOICE LINE ITEM
     │                                    │
     │                                    │
     └─────────────── (M) ───────────────┘
                       │
                   PART NUMBER
                       │
                      (1)
                       │
                  GATE ENTRY (1) ───── (1) GRN
```

---

## 10. Business Challenges – Detailed Analysis

### 10.1 Manual Paper Movement

**Description**: The entire workflow relies on the physical movement of paper documents between departments. The Tax Invoice travels from the Vendor → Gate Entry Team → SAP Entry Team → (in exception cases) back to Gate Entry Team → SAP Entry Team again. Each physical transfer introduces delay, loss risk, and process opacity.

**Impact**: Physical documents can be lost, damaged, delayed, or misfiled. There is no way to know the current location of a document at any point in time. Urgent invoices cannot be expedited through the system. Physical transfer time ranges from 30 minutes to several hours depending on departmental distances and personnel availability.

**Root Cause**: Complete absence of document digitization infrastructure. No scanning, no digital filing, no document management system.

---

### 10.2 Manual Invoice Verification

**Description**: Every field on every invoice is manually compared against SAP data by the SAP operator. This includes Part Number, Quantity, Rate, GST, Vendor details, Branch, and Invoice Amount. The comparison is done by eye, with no automated cross-referencing.

**Impact**: Human error in comparison leads to incorrect postings. High invoice volumes cause operator fatigue, increasing error rates. The time per invoice for manual verification ranges from 10–30 minutes depending on complexity.

**Root Cause**: No Intelligent Document Processing (IDP), no OCR, no automated field extraction, no automated comparison engine.

---

### 10.3 Manual Purchase Order Search

**Description**: SAP cannot automatically identify which Purchase Order corresponds to an incoming invoice. The operator must manually search through all open POs for a given vendor and manually compare PO details against invoice details.

**Impact**: This is the single largest time sink in the process. For vendors with many open Purchase Orders, the search may take 20–45 minutes per invoice. The probability of selecting the wrong PO is high, particularly for vendors with similar-quantity orders for the same part.

**Root Cause**: No PO matching algorithm, no AI-based matching engine, no confidence scoring system in the current SAP setup.

---

### 10.4 Manual Gate Entry Number Creation

**Description**: Gate Entry Numbers are generated manually from a physical sequential register. The number is handwritten on the invoice paper, which is the only record linking the Gate Entry event to the SAP transaction.

**Impact**: Handwriting errors, illegible writing, and register management issues create frequent SAP posting failures at the Gate Entry mapping step. The manual sequential approach also risks duplicate numbers if the register is not managed properly.

**Root Cause**: No digital Gate Entry system, no barcode or QR code generation, no automated sequential number management.

---

### 10.5 No Digital Tracking

**Description**: There is no digital system tracking the movement of a document or the status of any invoice through the process. Once a physical invoice is handed from Gate Entry to the SAP team, there is no visibility into its status.

**Impact**: Management cannot view processing status. Vendors calling to confirm GRN receipt cannot get real-time answers. Bottlenecks cannot be identified or proactively addressed. Processing SLAs cannot be measured or enforced.

**Root Cause**: No workflow management system, no process monitoring dashboard, no digital status tracking.

---

### 10.6 Partial Delivery Issues

**Description**: Vendors frequently deliver partial quantities against a Purchase Order. Each partial delivery comes with a separate invoice. The SAP operator must correctly identify which PO line item the partial delivery belongs to and ensure that cumulative received quantities do not exceed the PO quantity.

**Impact**: Partial deliveries dramatically increase the complexity of PO matching. An operator may accidentally post a partial delivery against a PO that has already been partially consumed, leading to over-receipt situations or PO quantity exhaustion before all deliveries are received.

**Root Cause**: No intelligent partial delivery tracking, no visual PO consumption dashboard, no automated remaining quantity calculation at the time of invoice processing.

---

### 10.7 Purchase Order Mapping Problems

**Description**: A single vendor may have multiple open Purchase Orders at any given time, with similar quantities and part numbers across POs. The operator has no intelligent tool to narrow down the correct PO quickly.

**Impact**: Time waste due to manual scanning of multiple POs. High error rate in PO selection. Financial and inventory data integrity compromise in SAP.

**Root Cause**: No multi-field matching algorithm, no historical mapping intelligence, no PO suggestion engine.

---

### 10.8 Wrong Purchase Order Selection

**Description**: When no exact match is found, operators select the PO with the lowest remaining quantity to artificially close it. This is a workaround born of time pressure and lack of system guidance.

**Impact**: Systematic financial inaccuracies. Incorrect POs are marked as received. True POs remain open indefinitely or are closed incorrectly at month-end. Vendor reconciliation becomes impossible. This practice compounds over time, corrupting the entire procurement ledger.

**Root Cause**: No system-enforced validation preventing wrong PO selection, no exception workflow forcing a supervisor review when no exact match is found.

---

### 10.9 Delayed GRN Generation

**Description**: Every manual step in the process adds time. The cumulative effect is that GRN generation may take several hours to multiple days after materials are physically received.

**Impact**: Inventory records are not updated until GRN is posted, making production planning based on inventory data unreliable. Vendor payment cycles are delayed, potentially triggering late payment penalties and damaging vendor relationships.

**Root Cause**: Manual process at every step, exception loops, physical document transfer, single SAP operator dependency.

---

### 10.10 Human Errors

**Description**: Every manually performed activity in this process is subject to human error — transcription errors, calculation errors, comparison errors, judgment errors, and omission errors.

**Impact**: Data quality in SAP is directly dependent on individual human accuracy. Errors discovered post-GRN require complex correction procedures (reversals) in SAP. Some errors are never discovered, permanently corrupting financial and inventory data.

**Root Cause**: Process design philosophy that relies entirely on human accuracy with no system-level validation or error prevention safeguards.

---

### 10.11 Repeated Data Entry

**Description**: The same data (Invoice Number, Vendor Name, Part Number, Quantity, Rate) is manually entered multiple times across multiple systems and registers: Gate Entry Register, SAP entry, GRN documentation.

**Impact**: Each re-entry is an opportunity for error. Operator time is consumed by repetitive data entry rather than value-added activities. Data consistency between registers and SAP cannot be guaranteed.

**Root Cause**: No single source of truth, no data integration between Gate Entry and SAP, no digital document capture.

---

### 10.12 Lack of Workflow Visibility

**Description**: No one in the organization — including management — can see the current state of any invoice at any point in the process. There is no dashboard, no status screen, no notification system.

**Impact**: Bottlenecks are invisible until they manifest as missed deadlines or vendor complaints. Prioritization of urgent invoices is impossible. Cross-departmental coordination is reactive rather than proactive.

**Root Cause**: No workflow management system, no process monitoring infrastructure.

---

### 10.13 No Audit Trail

**Description**: There is no system-generated log of who performed what action on which document at what time. The only record is what is written in physical registers and on paper invoices.

**Impact**: Audit preparedness is severely compromised. In case of disputes, investigation requires physical document retrieval. Accountability cannot be established. Regulatory audits become laborious and unreliable.

**Root Cause**: Paper-based process with no digital record-keeping layer.

---

### 10.14 No Exception Dashboard

**Description**: Exceptions are handled through physical paper notes. There is no centralized view of all exceptions, their status, their age, or their resolution status.

**Impact**: Exceptions can languish unresolved for extended periods without anyone being aware. There is no accountability for exception resolution. Repeat exceptions on the same vendors or POs cannot be identified.

**Root Cause**: No exception management system or workflow tool.

---

### 10.15 No Intelligent Matching

**Description**: The PO-to-invoice matching is entirely human-driven. There is no algorithm, scoring system, or recommendation engine to assist the operator.

**Impact**: Matching accuracy is limited by human capability. Speed is limited by manual search time. The cost of mismatch (wrong PO selection) is borne by the financial and inventory data quality.

**Root Cause**: No AI/ML matching engine integrated with SAP.

---

### 10.16 No AI Assistance

**Description**: The process contains no artificial intelligence component at any stage. No predictive analytics, no anomaly detection, no pattern recognition.

**Impact**: Historical patterns that could reduce errors and improve PO matching are unused. Known vendor behaviors (e.g., always partial delivery) are not leveraged.

**Root Cause**: Zero investment in AI capabilities for the procurement workflow.

---

### 10.17 No Confidence Score

**Description**: When the SAP operator selects a Purchase Order, there is no system indicator of how confident the system is in that selection.

**Impact**: Wrong PO selections are made without any system warning. The operator has no quantitative signal about selection quality.

**Root Cause**: No matching algorithm produces a confidence score; no system feedback loop exists.

---

### 10.18 No OCR

**Description**: Physical paper invoices are not scanned, digitized, or processed through Optical Character Recognition (OCR). All data is re-entered manually into SAP.

**Impact**: Maximum manual effort, maximum error rate, maximum processing time per invoice.

**Root Cause**: No document digitization infrastructure.

---

### 10.19 No Document Digitization

**Description**: The entire document lifecycle — from invoice receipt to GRN filing — is paper-based. Documents are stored in physical files and cabinets.

**Impact**: Document retrieval for audits, disputes, or re-verification requires physical search. Documents can be lost, damaged, or destroyed. Storage costs increase with volume.

**Root Cause**: No Document Management System (DMS), no electronic filing.

---

## 11. Business Risks

### 11.1 Financial Risk

**Description**: The manual PO matching process, particularly the practice of selecting the nearest available PO when no exact match is found, creates systematic financial inaccuracies. Incorrect POs are consumed, leading to distorted cost center reporting, incorrect material accruals, and inaccurate Purchase Order utilization.

**Magnitude**: High. Financial distortions discovered at month-end or year-end require complex correction entries that consume significant accountant time and may introduce further errors.

**Likelihood**: High. The wrong PO selection practice is a known, acknowledged behavior in the current process.

---

### 11.2 Inventory Risk

**Description**: Since GRN generation is delayed and can be posted against wrong POs, inventory records in SAP may not accurately reflect physical stock levels. Materials received but not yet GRN-posted appear as inventory gaps, while incorrectly posted quantities cause phantom inventory.

**Magnitude**: High. Incorrect inventory data directly affects production planning, material requirements planning (MRP), and procurement decisions.

**Likelihood**: Medium-High. Any delay in GRN posting creates a temporary inventory discrepancy.

---

### 11.3 Purchase Risk

**Description**: Open Purchase Orders that have been incorrectly marked as consumed may prevent reordering when materials are actually needed. Conversely, POs that are never properly closed may allow unplanned additional receipts.

**Magnitude**: Medium-High. Production disruptions can result from unavailable materials caused by incorrect PO status.

**Likelihood**: Medium.

---

### 11.4 Vendor Reconciliation Risk

**Description**: When multiple invoices are mapped to incorrect POs, the cumulative vendor ledger in SAP does not accurately reflect what was received from each vendor. This makes vendor statement reconciliation extremely difficult.

**Magnitude**: High. Disputes with vendors over payment amounts become irresolvable when the underlying SAP data is incorrect.

**Likelihood**: High. This is a consequence of the wrong PO selection practice.

---

### 11.5 Audit Risk

**Description**: The absence of a digital audit trail means that any audit — internal, statutory, or GST — must rely on physical document verification. Physical documents may be misfiled, lost, or incomplete. The inability to demonstrate a clear chain of custody from PO to GRN to payment represents a significant audit failure risk.

**Magnitude**: High. Regulatory penalties and audit qualifications can result from inadequate documentation.

**Likelihood**: Medium. Depends on audit scope and examiner rigor.

---

### 11.6 Compliance Risk

**Description**: GST compliance requires accurate matching of vendor invoices to purchases. Input Tax Credit (ITC) can only be claimed if invoices are correctly posted. Incorrect PO mapping or delayed posting can result in ITC disallowance, creating a tax liability.

**Magnitude**: High. Disallowed ITC is a direct financial cost. GST department scrutiny can escalate to penalties and prosecution.

**Likelihood**: Medium-High. Any period of systematic wrong PO selection creates ITC risk.

---

### 11.7 GST Validation Risk

**Description**: GST Number on the vendor invoice must match the vendor master in SAP. Currently, this is manually validated. Any manual oversight in GST validation means an incorrect GST number could be posted, creating complications in GST returns (GSTR-3B) and reconciliation (GSTR-2A/2B).

**Magnitude**: High.

**Likelihood**: Medium.

---

### 11.8 Duplicate Posting Risk

**Description**: Since duplicate invoice detection is entirely manual, the same vendor invoice could potentially be posted twice in SAP — once by the regular operator and once during an exception resolution cycle. This would create duplicate vendor payments and inflated inventory counts.

**Magnitude**: High. Duplicate payments are direct financial losses.

**Likelihood**: Low-Medium. However, even one duplicate posting has significant financial consequences.

---

### 11.9 Incorrect Purchase Order Closure

**Description**: The practice of selecting the lowest remaining quantity PO to force closure means POs are being artificially closed in SAP without representing actual business transactions. This corrupts the purchase order ledger and prevents accurate vendor contract utilization tracking.

**Magnitude**: High.

**Likelihood**: High. Confirmed as a current practice.

---

### 11.10 Delayed Material Availability

**Description**: Until GRN is posted in SAP, the received material is not reflected in inventory and cannot be formally issued to production. Delayed GRN posting extends the time between physical receipt and production-availability.

**Magnitude**: Medium-High. Production delays have cascading effects on delivery schedules and customer commitments.

**Likelihood**: Medium-High. GRN delays are a frequent occurrence given the manual process.

---

### 11.11 Operational Delay Risk

**Description**: Exception handling loops, physical document transfer, and manual re-verification cycles can extend processing times from hours to multiple days. During high-volume periods, backlogs accumulate faster than they can be processed.

**Magnitude**: Medium-High.

**Likelihood**: High. Predictable outcome of an entirely manual process.

---

### 11.12 Manual Dependency Risk

**Description**: The entire process is critically dependent on specific individuals — particularly the SAP operator who performs PO matching. If this individual is absent, the entire invoice processing queue stalls.

**Magnitude**: High. Single point of failure.

**Likelihood**: High. Human absence is an inevitable occurrence.

---

## 12. Pain Point Analysis

| # | Pain Point | Root Cause | Business Impact | Risk Level | Affected Department | Frequency | Priority |
|---|---|---|---|---|---|---|---|
| PP-001 | No automatic PO matching for incoming invoices | SAP limitation; no AI matching engine | Wrong PO selection; financial inaccuracies; time waste | Critical | SAP Team, Accounts, Finance | Every Invoice | P1 |
| PP-002 | Gate Entry Number handwritten on physical invoice | No digital Gate Entry system | SAP posting failures; illegible numbers; physical loss | High | Gate Entry, SAP Team | Every Receipt | P1 |
| PP-003 | Physical invoice movement between departments | No digital document management | Delays; loss risk; no tracking; exception loops | High | All Departments | Every Invoice | P1 |
| PP-004 | Manual PO search across multiple open POs | No search intelligence or AI recommendation | Excessive time per invoice; wrong PO selection | Critical | SAP Team | Every Invoice | P1 |
| PP-005 | Wrong PO selected to force PO closure | No system validation; no supervisor approval workflow | Financial data corruption; inventory errors | Critical | SAP Team, Finance, Accounts | Frequent | P1 |
| PP-006 | No duplicate invoice detection | Manual process; no system check | Duplicate payments; financial loss; vendor disputes | High | Accounts, SAP Team | Occasional | P1 |
| PP-007 | Exception handling is fully manual and paper-based | No exception management system | 2–4 hour delay per exception; no tracking; no SLA | High | SAP Team, Gate Entry | Daily | P1 |
| PP-008 | No real-time inventory update until GRN posted | GRN depends on manual process completion | Production planning on stale data; material shortage | High | Warehouse, Production | Every Receipt | P2 |
| PP-009 | GST validation is entirely manual | No automated GST verification | ITC disallowance; compliance risk; penalties | High | Accounts, SAP Team | Every Invoice | P2 |
| PP-010 | No workflow visibility for management | No dashboard; no status tracking | Reactive management; no SLA measurement | Medium | Management, All Depts | Continuous | P2 |
| PP-011 | Repeated data entry across Gate Entry register and SAP | No integration between systems | Wasted time; transcription errors; data inconsistency | Medium | Gate Entry, SAP Team | Every Invoice | P2 |
| PP-012 | Partial delivery tracking is entirely manual | No partial delivery intelligence system | PO over-consumption; missed deliveries; supplier disputes | High | Purchase Dept, SAP Team | Frequent | P2 |
| PP-013 | No OCR or document digitization | No scanning/IDP infrastructure | Maximum manual effort; zero automation possible | Critical | All Departments | Every Invoice | P1 |
| PP-014 | No audit trail for any transaction | Paper-based process | Audit failures; compliance risk; dispute irresolvability | High | All Departments | Ongoing | P1 |
| PP-015 | Vendor GRN confirmation delay | GRN posting delay; manual process | Vendor payment delays; relationship damage | Medium | Accounts, Vendors | Regular | P2 |
| PP-016 | No exception queue or escalation system | Manual remark-based exception handling | Exceptions age without resolution; no accountability | High | SAP Team, Gate Entry | Daily | P1 |
| PP-017 | Single SAP operator dependency | No process automation; no backup system | Process standstill when operator is absent | High | SAP Team | Periodically | P2 |
| PP-018 | No confidence score for PO matching | No AI/scoring system | No operator guidance; wrong selections made silently | Critical | SAP Team | Every Invoice | P1 |
| PP-019 | Branch number not validated automatically | Manual comparison only | Wrong branch posting; inter-branch reconciliation issues | Medium | SAP Team, Finance | Occasional | P3 |
| PP-020 | No vendor dispatch notification | No integration with vendor system | Gate Entry receives unexpected deliveries; quantity surprises | Medium | Gate Entry, Purchase Dept | Frequent | P3 |

---

## 13. Process Flow Diagram

```mermaid
flowchart TD
    A([START: Purchase Need Identified]) --> B[Purchase Department Creates Purchase Order]
    B --> C[PO Sent to Vendor]
    C --> D[Vendor Prepares Materials]
    D --> E{Full or Partial Delivery?}
    E -->|Full Delivery| F[Vendor Dispatches All Items]
    E -->|Partial Delivery| G[Vendor Dispatches Partial Quantity\nRemaining Qty Backordered]
    F --> H[Vendor Generates Tax Invoice\nDelivery Challan + E-Way Bill]
    G --> H
    H --> I[Vehicle Arrives at Prabha Automotives Gate]
    I --> J[Gate Entry Operator Receives\nPhysical Invoice & Documents]
    J --> K[Gate Entry Operator Records\nInvoice No, Vendor, Vehicle No,\nQty, Packages, Date, Time]
    K --> L{GRN Required?}
    L -->|NO| M([Gate Entry Completed\nProcess Ends])
    L -->|YES| N[Gate Entry Operator Generates\nGate Entry Serial Number\nExample: GE000145]
    N --> O[GE Number Written MANUALLY\non Back of Physical Invoice]
    O --> P[Invoice Sealed and Physically\nTransferred to SAP Entry Team]
    P --> Q[SAP Operator Receives\nPhysical Invoice]
    Q --> R[SAP Operator Enters\nInvoice Number in SAP]
    R --> S[SAP Retrieves Basic\nVendor Information]
    S --> T[SAP Operator Manually Searches\nfor Matching Purchase Order]
    T --> U{Matching PO Found?}
    U -->|No Exact Match| V[Operator Selects PO with\nLowest Remaining Quantity\n⚠️ BUSINESS RISK]
    U -->|Match Found| W[Operator Selects Correct PO]
    V --> X[Manual Verification of All Fields:\nQty, Rate, GST, Vendor,\nBranch, Part No, Amount]
    W --> X
    X --> Y{All Fields Valid?}
    Y -->|Validation Failed| Z[Operator Writes Remarks\non Physical Invoice]
    Z --> AA[Invoice Physically Returned\nto Gate Entry Team]
    AA --> AB[Gate Entry Team Investigates\nand Corrects Issue]
    AB --> P
    Y -->|Validation Passed| AC[SAP Operator Enters\nGate Entry Number in SAP Field]
    AC --> AD{Gate Entry Number\nValid in SAP?}
    AD -->|GE Number Invalid| Z
    AD -->|GE Number Valid| AE[SAP Maps Gate Entry\nto Invoice and PO]
    AE --> AF[SAP Operator Clicks OK / Post]
    AF --> AG[SAP Generates GRN Number\nExample: GRN5000234789]
    AG --> AH[SAP Updates:\nInventory + PO Quantity\n+ Accounting Entry]
    AH --> AI[GRN Document Printed\nand Filed by GRN Team]
    AI --> AJ[Accounts Dept Receives\nGRN for Payment Processing]
    AJ --> AK([PROCESS COMPLETE:\nGRN Generated + Vendor\nPayment Initiated])

    style V fill:#ff6b6b,color:#fff
    style Z fill:#ffa500,color:#fff
    style AA fill:#ffa500,color:#fff
    style AB fill:#ffa500,color:#fff
    style M fill:#95a5a6,color:#fff
    style AK fill:#27ae60,color:#fff
    style A fill:#3498db,color:#fff
```

---

## 14. Swimlane Process Diagram

```mermaid
flowchart LR
    subgraph PD["🏢 PURCHASE DEPARTMENT"]
        PD1[Identify\nMaterial Need]
        PD2[Create\nPurchase Order]
        PD3[Send PO\nto Vendor]
        PD4[Track PO\nStatus]
    end

    subgraph VD["🚚 VENDOR"]
        V1[Receive PO]
        V2[Prepare Materials]
        V3[Generate Tax Invoice]
        V4[Dispatch Vehicle]
    end

    subgraph GE["🔒 GATE ENTRY TEAM"]
        G1[Receive Vehicle\n& Documents]
        G2[Inspect Packages\n& Qty]
        G3[Record Gate Entry\nin Register]
        G4[Generate GE Number\nManually]
        G5[Write GE Number\non Invoice Back]
        G6[Seal & Transfer\nInvoice to SAP Team]
        G7[Receive Returned\nException Invoice]
        G8[Investigate\n& Correct]
    end

    subgraph SAP["💻 SAP ENTRY TEAM"]
        S1[Receive Physical\nInvoice]
        S2[Enter Invoice\nNumber in SAP]
        S3[Manual PO\nSearch]
        S4[Open & Compare\nMultiple POs]
        S5[Select PO\nManually]
        S6[Manual Field\nVerification]
        S7[Enter Gate Entry\nNumber in SAP]
        S8[Post Transaction]
        S9[Write Exception\nRemarks on Invoice]
        S10[Return Invoice\nto Gate Entry]
    end

    subgraph WH["📦 WAREHOUSE"]
        W1[Receive Physical\nMaterials]
        W2[Inspect & Store\nMaterials]
    end

    subgraph GRN["📋 GRN TEAM"]
        GR1[SAP Generates\nGRN Number]
        GR2[GRN Document\nPrinted & Filed]
        GR3[Confirm GRN\nto Stakeholders]
    end

    subgraph AC["💰 ACCOUNTS"]
        A1[Receive GRN\nDocument]
        A2[Verify Invoice\nvs GRN]
        A3[Process Vendor\nPayment]
    end

    PD1 --> PD2 --> PD3 --> VD
    VD --> V1 --> V2 --> V3 --> V4
    V4 --> GE
    GE --> G1 --> G2 --> G3 --> G4 --> G5 --> G6
    G6 --> SAP
    G7 --> G8 --> G6
    SAP --> S1 --> S2 --> S3 --> S4 --> S5 --> S6
    S6 -->|Exception| S9 --> S10 --> GE
    S6 -->|Valid| S7 --> S8
    S8 --> GRN
    GRN --> GR1 --> GR2 --> GR3
    GR3 --> AC
    AC --> A1 --> A2 --> A3
    V4 --> WH
    WH --> W1 --> W2
    PD4 -.->|Monitor PO Status| SAP

    style S9 fill:#ffa500,color:#fff
    style S10 fill:#ffa500,color:#fff
    style G7 fill:#ffa500,color:#fff
    style G8 fill:#ffa500,color:#fff
```

---

## 15. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant PD as Purchase Dept
    participant VD as Vendor
    participant GE as Gate Entry Team
    participant WH as Warehouse
    participant SAP as SAP Operator
    participant GRN as GRN Team
    participant ACC as Accounts Dept

    PD->>VD: Issue Purchase Order (PO10025)
    Note over PD,VD: PO contains Part, Qty, Rate, GST, Branch

    VD->>VD: Prepare Materials (Partial/Full)
    VD->>GE: Deliver Materials + Physical Tax Invoice
    VD->>WH: Physical Material Delivery

    GE->>GE: Inspect packages and count quantity
    GE->>GE: Record Gate Entry in Physical Register
    Note over GE: Invoice No, Vendor, Vehicle No,\nDate, Time, Qty, Packages

    GE->>GE: Generate Gate Entry Number (GE000145)
    GE->>GE: Write GE Number on back of Invoice

    alt GRN Required: YES
        GE->>SAP: Physically Transfer Sealed Invoice
        Note over GE,SAP: Physical paper movement — no digital tracking

        SAP->>SAP: Enter Invoice Number in SAP
        SAP->>SAP: SAP retrieves Vendor Information

        SAP->>SAP: Manual PO Search (Multiple POs Opened)
        Note over SAP: PO1, PO2, PO3, PO4, PO5 manually compared

        alt Exact PO Found
            SAP->>SAP: Select Correct PO
        else No Exact Match
            SAP->>SAP: ⚠️ Select PO with Lowest Remaining Qty
        end

        SAP->>SAP: Manual Validation (Qty, Rate, GST, Vendor, Branch)

        alt Validation FAILS
            SAP->>SAP: Write Remarks on Physical Invoice
            SAP->>GE: Return Invoice (Physical)
            Note over SAP,GE: Exception loop — hours to days of delay

            GE->>GE: Investigate and Correct Issue
            GE->>SAP: Return Corrected Invoice (Physical)

            Note over SAP: Process restarts from invoice entry
        end

        SAP->>SAP: Enter Gate Entry Number (GE000145) in SAP

        alt Gate Entry Number Valid
            SAP->>SAP: Map Gate Entry to Invoice and PO
            SAP->>SAP: Click OK / Post Transaction
            SAP->>GRN: SAP Generates GRN Number
            Note over SAP,GRN: GRN5000234789 Generated

            GRN->>GRN: Print and File GRN Document
            GRN->>ACC: Forward GRN to Accounts
            GRN->>PD: Notify PO Consumption Update

            ACC->>ACC: Verify Invoice vs GRN
            ACC->>VD: Process Vendor Payment
        else Gate Entry Number Invalid
            SAP->>SAP: Write Remarks on Physical Invoice
            SAP->>GE: Return Invoice for Correction
        end

    else GRN Required: NO
        GE->>GE: Gate Entry Complete — Process Ends
        Note over GE: No SAP posting required
    end
```

---

## 16. AS-IS Architecture Diagram

```mermaid
graph TB
    subgraph EXTERNAL["🌐 EXTERNAL LAYER"]
        VND[("🏭 Vendor\nABC Pvt Ltd")]
        VND_INV["📄 Tax Invoice\n+ Delivery Challan\n+ E-Way Bill"]
        VND --> VND_INV
    end

    subgraph PHYSICAL["📦 PHYSICAL LAYER — On-Premise Manual"]
        VEHICLE["🚛 Delivery Vehicle\n(Physical Transport)"]
        GATE_REG["📒 Gate Entry Register\n(Physical Paper Register)"]
        GATE_STAMP["✍️ Manual GE Number\nWritten on Invoice Back"]
        INVOICE_SEALED["📫 Sealed Physical Invoice\n+ Handwritten GE Number"]
        PAPER_MOVE["🏃 Physical Document\nMovement by Hand"]
        EXCEPTION_NOTE["⚠️ Remarks Written\non Invoice Paper"]
        PAPER_RETURN["🔄 Physical Return\nto Gate Entry"]

        VEHICLE --> GATE_REG
        GATE_REG --> GATE_STAMP
        GATE_STAMP --> INVOICE_SEALED
        INVOICE_SEALED --> PAPER_MOVE
    end

    subgraph INTERNAL_DEPTS["🏢 INTERNAL DEPARTMENTS — Manual Operations"]
        PD_DESK["🖥️ Purchase Department\nSAP PO Creation"]
        GE_DESK["🔒 Gate Entry Workstation\nPaper Register Only"]
        SAP_DESK["💻 SAP Entry Workstation\nManual Data Entry"]
        WH_FLOOR["📦 Warehouse Floor\nPhysical Storage"]
        GRN_DESK["📋 GRN Team\nPrint & File GRN"]
        ACC_DESK["💰 Accounts Department\nManual Payment Processing"]
    end

    subgraph SAP_SYSTEM["🖥️ SAP ERP SYSTEM"]
        SAP_MIRO["MIRO\nLogistics Invoice Verification"]
        SAP_PO["Purchase Order\nModule"]
        SAP_VENDOR["Vendor Master\nModule"]
        SAP_INVENTORY["Inventory\nManagement"]
        SAP_FI["Financial\nAccounting (FI)"]
        SAP_GRN["GRN Document\nGeneration"]

        SAP_MIRO --> SAP_PO
        SAP_MIRO --> SAP_VENDOR
        SAP_PO --> SAP_GRN
        SAP_GRN --> SAP_INVENTORY
        SAP_GRN --> SAP_FI
    end

    subgraph CHALLENGES["❌ AS-IS GAPS — No Digital Infrastructure"]
        GAP1["❌ No OCR / IDP"]
        GAP2["❌ No AI PO Matching"]
        GAP3["❌ No Digital Gate Entry"]
        GAP4["❌ No Workflow Tracking"]
        GAP5["❌ No Audit Trail"]
        GAP6["❌ No Exception Dashboard"]
        GAP7["❌ No Confidence Score"]
        GAP8["❌ No Duplicate Detection"]
    end

    VND_INV --> VEHICLE
    VEHICLE --> GE_DESK
    PD_DESK --> SAP_PO
    GE_DESK --> GATE_REG
    PAPER_MOVE --> SAP_DESK
    SAP_DESK --> SAP_MIRO
    SAP_GRN --> GRN_DESK
    GRN_DESK --> ACC_DESK
    VEHICLE --> WH_FLOOR

    SAP_DESK -->|Exception Detected| EXCEPTION_NOTE
    EXCEPTION_NOTE --> PAPER_RETURN
    PAPER_RETURN --> GE_DESK

    style CHALLENGES fill:#fff3cd,stroke:#ffc107
    style GAP1 fill:#ffcccc,stroke:#ff0000
    style GAP2 fill:#ffcccc,stroke:#ff0000
    style GAP3 fill:#ffcccc,stroke:#ff0000
    style GAP4 fill:#ffcccc,stroke:#ff0000
    style GAP5 fill:#ffcccc,stroke:#ff0000
    style GAP6 fill:#ffcccc,stroke:#ff0000
    style GAP7 fill:#ffcccc,stroke:#ff0000
    style GAP8 fill:#ffcccc,stroke:#ff0000
    style PHYSICAL fill:#fff8e1,stroke:#ffa000
    style EXTERNAL fill:#e8f5e9,stroke:#4caf50
```

---

## 17. Automation Opportunities – Future TO-BE Proposal

This section identifies every dimension of the current AS-IS process that can be addressed through digital transformation, intelligent automation, AI, and system integration.

### 17.1 Invoice OCR (Optical Character Recognition)

**Current Pain**: All invoice data is manually read and re-entered into SAP.

**Proposed Solution**: Deploy an OCR engine (e.g., Azure AI Document Intelligence, Google Document AI, AWS Textract) to automatically capture all fields from physical or digital vendor invoices. The engine would extract Invoice Number, Date, Vendor Name, GSTIN, Part Numbers, Quantities, Rates, GST amounts, and other fields without human intervention.

**Business Value**: Elimination of manual data entry for all invoice fields. Reduction of transcription errors to near zero. Processing time reduced from 10–30 minutes per invoice to under 60 seconds.

---

### 17.2 Intelligent Document Processing (IDP)

**Current Pain**: Multiple document types (Tax Invoice, Delivery Challan, E-Way Bill) are processed manually with no intelligence.

**Proposed Solution**: An IDP platform classifies and extracts data from all incoming document types. The platform handles different vendor invoice formats, validates extracted data against confidence thresholds, and flags low-confidence extractions for human review.

**Business Value**: Uniform handling of all document types. Automatic field validation and confidence scoring. Structured digital data output ready for downstream processing.

---

### 17.3 Purchase Order Matching Engine (AI-Powered)

**Current Pain**: SAP operators manually search and match invoices to Purchase Orders, frequently selecting wrong POs.

**Proposed Solution**: An AI-driven PO Matching Engine uses multi-field fuzzy matching across all open Purchase Orders. The engine considers Vendor, Part Number, Invoice Quantity vs. remaining PO quantity, Unit Rate, Branch, GST, and historical matching patterns to recommend the most likely PO with a confidence score.

**Matching Algorithm Features**:

| Feature | Description |
|---|---|
| Exact Match | Perfect field-by-field match |
| Fuzzy Match | Near-matches within defined tolerances |
| Partial Delivery Intelligence | Accounts for cumulative received quantities |
| Historical Pattern Learning | Learns from previous correct matches |
| Multi-PO Ranking | Returns ranked list of candidate POs with scores |
| Confidence Scoring | Each suggestion has a 0–100% confidence score |
| Auto-Accept Threshold | Matches above 95% confidence are auto-approved |
| Human Review Queue | Matches below threshold require operator approval |

**Business Value**: Elimination of wrong PO selection. Dramatic reduction in matching time. Audit-grade evidence for every PO-invoice match decision.

---

### 17.4 AI Confidence Score

**Current Pain**: No quality signal guides the operator's PO selection.

**Proposed Solution**: Every automated PO match suggestion is presented with a percentage confidence score and a breakdown of the matching factors. Operators see exactly why a PO was suggested and how certain the system is.

**Confidence Score Display**:

> **Suggested PO**: PO10025 | **Confidence**: 94% | **Match Factors**: Vendor ✓ Part No ✓ Quantity ✓ Rate ✓ Branch ✓

**Business Value**: Operator trust in automated suggestions. Auditable match rationale. System learning improves over time.

---

### 17.5 Business Rules Engine

**Current Pain**: Business rules (tolerance thresholds, duplicate detection, GST validation) are applied manually with no consistency.

**Proposed Solution**: A configurable Business Rules Engine enforces all procurement business rules automatically before any SAP posting occurs.

**Implemented Rules**:

- Quantity tolerance rules (e.g., ±2% variance accepted automatically)
- Rate tolerance rules
- GST number format and master data validation
- Duplicate invoice detection (same invoice number + vendor = automatic block)
- Branch number validation against PO
- PO status validation (cannot post against closed PO)
- Over-receipt prevention (cannot receive more than remaining PO quantity without approval)

---

### 17.6 Workflow Engine (Digital Workflow Orchestration)

**Current Pain**: No structured workflow. Documents flow through physical handoffs with no tracking.

**Proposed Solution**: A workflow orchestration engine (e.g., Camunda, Microsoft Power Automate, Apache Airflow) manages the entire invoice processing lifecycle digitally. Each step is a workflow task assigned to a specific role with SLA timers, escalation rules, and notification triggers.

**Workflow Capabilities**:

| Capability | Description |
|---|---|
| Task Assignment | Automatically routes tasks to correct personnel |
| SLA Monitoring | Alerts when tasks exceed defined time limits |
| Escalation | Automatically escalates overdue tasks to supervisors |
| Status Tracking | Real-time status of every invoice in the pipeline |
| Parallel Processing | Multiple invoices processed simultaneously |
| Priority Queue | Urgent invoices can be flagged and fast-tracked |

---

### 17.7 Digital Gate Entry System

**Current Pain**: Gate Entry is paper-based with no digital record.

**Proposed Solution**: Replace the physical Gate Entry register with a digital Gate Entry application. The application:

- Captures all vehicle and material details digitally
- Auto-generates Gate Entry Numbers sequentially
- Prints or displays the Gate Entry Number digitally (QR Code)
- Integrates directly with SAP to register the Gate Entry
- Sends digital notifications to the SAP team immediately upon Gate Entry creation

**Business Value**: Elimination of handwriting errors. Real-time SAP synchronization. No physical document transfer required.

---

### 17.8 Barcode / QR Code Integration

**Current Pain**: Gate Entry Number written by hand; no machine-readable format.

**Proposed Solution**: Each Gate Entry generates a unique QR Code. The QR Code is printed on a label and attached to the physical goods. At the SAP workstation, the operator scans the QR Code to automatically populate the Gate Entry Number — eliminating manual entry and reading errors.

**Extended Use Cases**:

- QR Code on vendor invoice for automatic invoice number capture
- Part Number barcodes for automatic line item matching
- GRN label generation with QR Code for warehouse scanning

---

### 17.9 SAP Integration Layer

**Current Pain**: Gate Entry system and SAP are disconnected.

**Proposed Solution**: Build a real-time integration layer (REST APIs, SAP BAPIs, or SAP Integration Suite) connecting the digital Gate Entry system, the IDP platform, the PO Matching Engine, and SAP. Data flows automatically between systems without re-entry.

---

### 17.10 Human Approval Workflow for Exceptions and Low-Confidence Matches

**Current Pain**: No structured approval process; operators make independent decisions on uncertain matches.

**Proposed Solution**: All low-confidence PO matches (below threshold) and business rule exceptions are automatically routed to a digital Human Approval Queue. Authorized personnel review, approve, or reject suggested matches through a web-based interface with full context provided.

**Approval Workflow Features**:

- Displays invoice data, suggested PO, confidence score, and matching breakdown
- One-click approval or rejection with mandatory comment
- Complete audit trail of every approval decision
- Escalation to senior management if not actioned within SLA

---

### 17.11 Exception Queue Management System

**Current Pain**: Exceptions handled through physical paper notes with no tracking.

**Proposed Solution**: A structured digital Exception Queue captures all exception conditions, assigns them to responsible users, tracks resolution, and measures exception rates by type, vendor, and department.

---

### 17.12 Real-Time Dashboard and Analytics

**Current Pain**: Management has no visibility into process performance.

**Proposed Solution**: A real-time operational dashboard displays:

- Total invoices in processing queue
- Average processing time per invoice
- Exception rate and exception types
- PO matching accuracy rate
- GRN generation time from material receipt
- Open PO aging analysis
- Vendor-wise performance metrics
- Invoice volume trends

---

### 17.13 Automated Notifications

**Current Pain**: No notifications at any process stage.

**Proposed Solution**: Configurable automated notifications (email, SMS, in-app) at key process events:

- Material received at gate → Notify Purchase Department and SAP Team
- GRN generated → Notify Accounts and Vendor
- Exception raised → Notify responsible party and supervisor
- SLA breach → Escalate to management
- PO nearly exhausted → Notify Purchase Department

---

### 17.14 Complete Digital Audit Trail

**Current Pain**: No audit trail exists.

**Proposed Solution**: Every action in the digital system is logged with timestamp, user ID, action performed, before-value, after-value, and business justification. Audit logs are immutable and retained for configurable periods.

---

### 17.15 GST Validation Engine

**Current Pain**: GST validation is manual and unreliable.

**Proposed Solution**: Integrate with the GSTN API for real-time GSTIN validation. Every vendor invoice GSTIN is verified against the government GST portal before SAP posting is allowed.

---

### 17.16 Vendor Master Data Validation

**Current Pain**: Vendor data is manually compared.

**Proposed Solution**: Automated vendor master data validation checks Vendor Name, GSTIN, and Bank Details against the SAP Vendor Master and external government databases before invoice processing proceeds.

---

### 17.17 Duplicate Invoice Detection Engine

**Current Pain**: Duplicate detection is manual and unreliable.

**Proposed Solution**: An automated duplicate detection engine checks every incoming invoice against the historical database for:

- Exact duplicate (same invoice number + same vendor)
- Near-duplicate (same date + same amount + same vendor with different invoice number)

Detected duplicates are automatically blocked and routed to a review queue.

---

### 17.18 Partial Delivery Intelligence Engine

**Current Pain**: Partial delivery tracking is entirely manual.

**Proposed Solution**: The system maintains real-time PO consumption records. When matching a partial delivery invoice, the engine displays:

- Total PO Quantity ordered
- Total already received against this PO
- Remaining open quantity
- Current invoice quantity vs. remaining quantity
- Delivery history for this PO (all previous deliveries)

---

### 17.19 Automatic GRN Generation

**Current Pain**: GRN generation requires manual SAP posting after all manual validations.

**Proposed Solution**: For high-confidence matches (all business rules passed, confidence score above threshold, human approval not required), the system automatically triggers SAP GRN posting without operator intervention. Operators are notified upon completion.

---

### 17.20 Advanced Analytics and AI Recommendation Engine

**Current Pain**: No analytics or predictive intelligence.

**Proposed Solution**: A machine learning analytics layer that:

- Predicts which vendors are likely to deliver partially based on historical patterns
- Identifies vendors with recurring GST discrepancies
- Recommends PO consolidation opportunities
- Predicts GRN processing time based on queue depth and complexity
- Identifies anomalous invoice amounts using statistical models

---

## 18. AI Solution Recommendation

### 18.1 Solution Vision

The AI-powered solution for Prabha Automotives Industries should transform the current manual, paper-based procurement-to-GRN workflow into a **digital-first, AI-augmented, human-supervised intelligent processing platform**. The philosophy is not to replace human judgment but to amplify it — automating all high-volume, repetitive, rule-based tasks while preserving human oversight for exceptions, low-confidence decisions, and policy-sensitive approvals.

---

### 18.2 Layer 1 – Document Intelligence (OCR + IDP)

**Technology**: Azure AI Document Intelligence / Google Document AI / AWS Textract + Custom ML models

**Capability**: The first layer of the AI solution handles all incoming vendor documents. Physical invoices received at the gate are scanned using a document scanner integrated into the digital Gate Entry application. Digital invoices (PDF, email attachments) are directly ingested.

The IDP engine:

1. **Classifies** the document type (Tax Invoice, Delivery Challan, E-Way Bill, Packing List)
2. **Extracts** all relevant fields using pre-trained and fine-tuned document models
3. **Validates** extracted data format (GSTIN format check, date validity, numeric range)
4. **Assigns Confidence Score** to each extracted field
5. **Flags** low-confidence fields for human review rather than proceeding automatically

The output of the IDP layer is a structured JSON data record containing all invoice fields — ready for downstream processing without any manual data entry.

---

### 18.3 Layer 2 – Intelligent PO Matching Engine

**Technology**: Machine Learning (Scikit-learn / XGBoost / Azure ML / custom neural matching model) + Business Rules Engine

**Capability**: The PO Matching Engine receives the structured invoice data from the IDP layer and performs multi-dimensional matching against all open Purchase Orders in SAP.

**Matching Dimensions**:

| Dimension | Weight | Description |
|---|---|---|
| Vendor Code | High | Exact vendor match |
| Part Number | High | Exact or normalized part number match |
| Quantity Match | High | Invoice qty vs. remaining PO qty (within tolerance) |
| Unit Rate | Medium | Rate match within configurable tolerance |
| Branch | Medium | Branch code match |
| GST Amount | Medium | GST amount consistency check |
| Historical Match Pattern | Medium | Prior invoices from this vendor matched to which POs |
| Invoice Date vs. PO Date | Low | Temporal proximity check |

**Output**: A ranked list of candidate Purchase Orders, each with a calculated confidence score and a detailed matching breakdown.

**Decision Logic**:

| Confidence Score | Action |
|---|---|
| ≥ 95% | Automatic match — SAP posting proceeds without human intervention |
| 75% – 94% | Suggested match — presented to SAP operator for one-click confirmation |
| 50% – 74% | Low confidence — multiple suggestions presented; operator selects with mandatory justification |
| < 50% | No reliable match — invoice routed to exception queue for senior review |

---

### 18.4 Layer 3 – Business Rules Engine (BRE)

**Technology**: Drools / Custom Rule Engine / Azure Logic Apps

**Capability**: The Business Rules Engine enforces all defined procurement business rules as hard gates before any SAP posting is allowed. Unlike the AI matching layer (which deals with probability), the BRE enforces binary pass/fail rules.

**Key Rules Enforced**:

- GSTIN format and GSTN portal validation
- Duplicate invoice block
- Over-receipt prevention
- Branch code validation
- PO status validation (active, not closed or cancelled)
- Invoice amount tolerance check
- Mandatory field presence check

**Rule Violation Handling**: Any rule violation creates a structured exception record in the Exception Queue with the specific rule violated, the data that triggered the violation, and the suggested resolution action.

---

### 18.5 Layer 4 – Human-in-the-Loop Approval Workflow

**Technology**: Workflow Orchestration (Camunda / Microsoft Power Automate) + Web/Mobile Approval Interface

**Capability**: This layer ensures that human judgment remains in the loop for all non-obvious decisions. The Human-in-the-Loop model ensures:

- **No automation decision is final** for low-confidence matches without human confirmation
- **Exceptions are never silently dropped** — every exception has an owner, an SLA, and a resolution path
- **Approval decisions are auditable** — every human action is logged with timestamp and justification
- **Escalation is automated** — unactioned approvals escalate to supervisors automatically after defined timeouts

**Approval Interface Design Principles**:

- Present full invoice data alongside the suggested PO match
- Show confidence score and matching breakdown
- Provide one-click Approve / Reject / Escalate actions
- Require a comment for all Reject decisions
- Mobile-accessible for on-the-go approvals by supervisors

---

### 18.6 Layer 5 – SAP Integration

**Technology**: SAP BAPIs / SAP Integration Suite / REST API Gateway

**Capability**: All validated transactions flow directly into SAP through a secure integration layer. The system handles:

- Automatic MIRO posting for high-confidence, rule-compliant transactions
- GRN document generation via SAP MIGO
- Real-time PO balance update in SAP
- Real-time inventory update post-GRN
- Financial document creation in SAP FI module

---

### 18.7 Layer 6 – Generative AI Assistance

**Technology**: Azure OpenAI / LLM integration

**Capability**: A Generative AI assistant supports operators and managers through:

- **Natural Language Query**: "Show me all invoices from ABC Pvt Ltd pending GRN for more than 2 days" — answered immediately
- **Exception Explanation**: AI explains why an exception was triggered in plain language
- **Recommendation Narrative**: "This invoice most likely belongs to PO10025 because the vendor, part number, and partial delivery history all align. The remaining quantity on PO10025 is exactly 60 units, matching this invoice."
- **Anomaly Narration**: AI proactively notifies relevant users when unusual patterns are detected

---

### 18.8 Architecture of the Recommended AI Solution

The recommended solution architecture follows a **five-tier intelligent processing model**:

1. **Ingestion Tier**: Document capture via scanner, email, portal, EDI
2. **Intelligence Tier**: OCR, IDP, PO Matching Engine, Business Rules Engine, Confidence Scoring
3. **Orchestration Tier**: Workflow Engine, Human Approval Queue, Exception Management
4. **Integration Tier**: SAP BAPIs, API Gateway, Vendor Portal Integration
5. **Analytics Tier**: Real-time Dashboard, Audit Logs, AI Recommendation Engine, Reporting

---

### 18.9 Expected Benefits of AI Solution

| Benefit Area | AS-IS | TO-BE (Projected) |
|---|---|---|
| Invoice Processing Time | 2–4 hours per invoice | < 5 minutes (auto) |
| PO Matching Accuracy | ~65% (manual) | > 95% (AI-assisted) |
| Exception Rate | ~25–30% of invoices | < 5% of invoices |
| Wrong PO Selection | Frequent (known issue) | Near zero |
| Duplicate Invoice Risk | Undetected | 100% detected automatically |
| GRN Generation Time from Receipt | Same day to 3 days | Same day (within hours) |
| Audit Trail Coverage | Zero (paper only) | 100% digital |
| Operator Dependency | Critical (single point) | Resilient (system-driven) |
| Visibility | Zero (no dashboard) | Real-time (multi-level) |
| GST Compliance | Manual, error-prone | Automated validation |

---

## 19. Future TO-BE Architecture

```mermaid
graph TB
    subgraph INGESTION["📥 DOCUMENT INGESTION LAYER"]
        SCAN["🖨️ Document Scanner\n(Gate Entry)"]
        EMAIL["📧 Vendor Email\nInvoice Attachment"]
        PORTAL["🌐 Vendor Self-Service\nPortal Upload"]
        EDI["🔗 EDI / API\nElectronic Invoice"]
    end

    subgraph IDP_LAYER["🤖 INTELLIGENCE LAYER — AI / ML"]
        OCR["📄 OCR Engine\nField Extraction"]
        IDP["🧠 IDP Platform\nDocument Classification\n+ Structured Data Output"]
        MATCH["⚡ PO Matching Engine\nMulti-Field AI Matching\n+ Confidence Scoring"]
        BRE["📐 Business Rules Engine\nGST Validation\nDuplicate Detection\nTolerance Checks"]
        GEN_AI["💬 Generative AI Assistant\nExplainability + Queries"]
    end

    subgraph WORKFLOW["🔄 ORCHESTRATION LAYER"]
        WF_ENGINE["🔀 Workflow Engine\nTask Routing + SLA Monitoring"]
        APPROVAL_Q["✅ Human Approval Queue\nLow-Confidence Review"]
        EXCEPTION_Q["⚠️ Exception Queue\nStructured Exception Management"]
        NOTIFY["🔔 Notification Engine\nEmail / SMS / In-App"]
    end

    subgraph DIGITAL_GE["🔒 DIGITAL GATE ENTRY SYSTEM"]
        DGE_APP["💻 Digital Gate Entry App"]
        QR_GEN["📲 QR Code Generator\nfor GE Number + Materials"]
        DGE_DB[("🗄️ Gate Entry Database")]
        DGE_APP --> QR_GEN
        DGE_APP --> DGE_DB
    end

    subgraph SAP_INT["🔗 SAP INTEGRATION LAYER"]
        API_GW["🌐 API Gateway\n(Secure REST)"]
        SAP_BAPI["SAP BAPIs\nMIRO / MIGO / ME"]
        SAP_ERP[("🖥️ SAP ERP\nPO / GRN / FI / Inventory")]
        API_GW --> SAP_BAPI --> SAP_ERP
    end

    subgraph ANALYTICS["📊 ANALYTICS & AUDIT LAYER"]
        DASHBOARD["📊 Real-Time\nOperational Dashboard"]
        AUDIT["🔍 Immutable\nAudit Trail"]
        REPORTS["📈 Management\nReports + Analytics"]
        AI_RECO["🤖 AI Recommendation\nEngine"]
    end

    subgraph USERS["👤 USER LAYER"]
        SAP_OP["💻 SAP Operator\n(Reduced Manual Work)"]
        GE_OP["🔒 Gate Entry Operator\n(Digital System)"]
        MGR["👔 Manager\n(Dashboard + Approvals)"]
        ACC_USR["💰 Accounts Team\n(Automated Alerts)"]
        VND_PORTAL["🏭 Vendor\n(Self-Service Portal)"]
    end

    INGESTION --> OCR
    OCR --> IDP
    IDP --> MATCH
    MATCH --> BRE
    BRE --> WF_ENGINE
    WF_ENGINE -->|High Confidence + Rules Pass| API_GW
    WF_ENGINE -->|Low Confidence| APPROVAL_Q
    WF_ENGINE -->|Rule Violation| EXCEPTION_Q
    APPROVAL_Q --> SAP_OP
    EXCEPTION_Q --> SAP_OP
    EXCEPTION_Q --> GE_OP
    SAP_OP -->|Approved| API_GW
    API_GW --> SAP_ERP
    SAP_ERP --> AUDIT
    SAP_ERP --> DASHBOARD
    SAP_ERP --> NOTIFY
    NOTIFY --> ACC_USR
    NOTIFY --> MGR
    NOTIFY --> VND_PORTAL
    DASHBOARD --> MGR
    AUDIT --> REPORTS
    GEN_AI --> MGR
    GEN_AI --> SAP_OP
    DIGITAL_GE --> WF_ENGINE
    DGE_DB --> MATCH
    AI_RECO --> MGR

    style IDP_LAYER fill:#e3f2fd,stroke:#1565c0
    style WORKFLOW fill:#f3e5f5,stroke:#6a1b9a
    style ANALYTICS fill:#e8f5e9,stroke:#2e7d32
    style INGESTION fill:#fff8e1,stroke:#f57f17
    style SAP_INT fill:#fce4ec,stroke:#880e4f
    style DIGITAL_GE fill:#e0f7fa,stroke:#006064
```

---

## 20. Conclusion

### 20.1 Summary of Findings

The AS-IS business process of Prabha Automotives Industries for Purchase Order, Gate Entry, Invoice Verification, SAP Posting, and GRN Generation represents a fundamentally manual, paper-driven, and human-dependent workflow. The analysis of this process has identified:

- **8 primary process steps**, each performed manually with no digital automation
- **11 major exception conditions** that trigger physical document return cycles lasting hours to days
- **20 specific pain points** ranging from incorrect PO selection to absence of audit trails
- **12 distinct business risk categories** including financial, compliance, inventory, and operational risks
- **19 documented automation opportunities** spanning OCR, AI, workflow, and SAP integration

The most critical finding is the **intentional wrong PO selection practice** — where SAP operators knowingly select incorrect Purchase Orders to resolve processing backlogs. This single practice compromises the integrity of the entire procurement ledger, creates cascading errors in inventory and financial reporting, and exposes the organization to significant audit and compliance risk.

---

### 20.2 Strategic Recommendations

The following phased roadmap translates all identified pain points and automation opportunities into concrete, time-boxed strategic actions. Each action is fully detailed in **Section 21 – Complete Implementation Action Plan & Project Tracker**.

| Phase | Timeframe | Focus Area | No. of Actions | Key Outcome |
|---|---|---|---|---|
| Phase 1 – Foundation | Month 0–3 | Digital Infrastructure Setup | 5 | Eliminate paper dependency at Gate Entry; establish digital baseline |
| Phase 2 – Digitization & Rules | Month 3–6 | OCR, IDP, Business Rules, Audit | 7 | Automated invoice digitization; rule-based validation; audit trail |
| Phase 3 – Intelligence & Integration | Month 6–12 | AI Matching, Workflow, SAP Integration | 9 | AI-driven PO matching; real-time SAP integration; exception workflow |
| Phase 4 – Full Automation & AI | Month 12–18 | Auto GRN, GenAI, Analytics, Vendor Portal | 5 | Full end-to-end automation; Generative AI support; vendor self-service |
| **Total** | **0–18 Months** | **All Domains** | **26 Actions** | **Digital-first, AI-augmented procurement-to-GRN workflow** |

> For the complete action-by-action breakdown with Task IDs, Owners, Priorities, Dependencies, and Status tracking, see **[Section 21](#21-complete-implementation-action-plan--project-tracker)**.

---

### 20.3 Expected Transformation Outcome

Upon full implementation of the proposed AI-driven automation solution, Prabha Automotives Industries can expect:

- **90% reduction** in manual data entry effort
- **95%+ accuracy** in Purchase Order matching
- **80% reduction** in invoice processing time
- **Near-zero** wrong PO selection incidents
- **100% digital audit trail** for every transaction
- **Automated GST compliance** validation
- **Real-time inventory accuracy** through immediate GRN posting
- **Improved vendor relationships** through faster payment cycles
- **Management visibility** through real-time dashboards and alerts
- **Regulatory compliance readiness** through immutable audit logs

This transformation positions Prabha Automotives Industries to scale its procurement operations efficiently, reduce financial risk, improve vendor relationships, and achieve the operational excellence required for competitive growth in the automobile manufacturing sector.

---

*Document prepared by the Enterprise Business Analysis and AI Solution Architecture Team. This document serves as the foundational input for BRD, FRD, Solution Architecture Design, SAP Integration Design, AI Automation Design, and Development Planning for the Prabha Automotives Industries Digital Procurement Transformation Program.*

---

## 21. Complete Implementation Action Plan & Project Tracker

This section captures **every action item** derived from the AS-IS pain point analysis (Section 12), automation opportunities (Section 17), AI solution recommendations (Section 18), and strategic conclusions (Section 20.2). All **26 action items** are organized across four phases — nothing is omitted. Each action carries a unique Task ID, Owner, Priority, Dependencies, Status, and Acceptance Criteria.

---

### 21.1 Implementation Roadmap (Gantt)

```mermaid
gantt
    title Prabha Automotives – Digital Procurement Transformation Roadmap
    dateFormat  YYYY-MM
    axisFormat  %b %Y

    section Phase 1 – Foundation (Month 0–3)
    Digital Gate Entry Application         :p1t1, 2026-07, 3M
    Document Scanning Infrastructure       :p1t2, 2026-07, 2M
    SAP Error and Exception Baseline       :p1t3, 2026-07, 1M
    QR Code and Barcode Infrastructure     :p1t4, 2026-08, 2M
    Vendor Master Data Audit               :p1t5, 2026-08, 2M

    section Phase 2 – Digitization and Rules (Month 3–6)
    OCR Engine Deployment                  :p2t1, 2026-10, 2M
    IDP Platform Deployment                :p2t2, 2026-10, 2M
    Duplicate Invoice Detection Engine     :p2t3, 2026-10, 1M
    GST Validation Engine GSTN API         :p2t4, 2026-11, 2M
    Basic Workflow Tracking System         :p2t5, 2026-10, 3M
    Business Rules Engine                  :p2t6, 2026-11, 2M
    Digital Audit Trail Infrastructure     :p2t7, 2026-11, 2M

    section Phase 3 – Intelligence and Integration (Month 6–12)
    AI PO Matching Engine                  :p3t1, 2027-01, 3M
    AI Confidence Scoring System           :p3t2, 2027-01, 2M
    Human Approval Workflow                :p3t3, 2027-02, 2M
    Exception Queue Management System      :p3t4, 2027-01, 2M
    Real-Time Operational Dashboard        :p3t5, 2027-03, 2M
    Digital Gate Entry SAP Integration     :p3t6, 2027-02, 3M
    Automated Notification Engine          :p3t7, 2027-03, 1M
    Partial Delivery Intelligence Engine   :p3t8, 2027-04, 2M
    SAP Integration Layer API Gateway      :p3t9, 2027-01, 4M

    section Phase 4 – Full Automation and AI (Month 12–18)
    Automatic GRN Generation               :p4t1, 2027-07, 2M
    Generative AI Assistant                :p4t2, 2027-08, 3M
    Predictive Analytics AI Reco Engine    :p4t3, 2027-07, 3M
    Advanced Analytics and Mgmt Reports    :p4t4, 2027-07, 2M
    Vendor Self-Service Portal             :p4t5, 2027-09, 3M
```

---

### 21.2 Master Action Item Register

| Task ID | Phase | Category | Action Item | Priority | Owner | Status | Depends On | Timeline |
|---|---|---|---|---|---|---|---|---|
| ACT-001 | Phase 1 | Infrastructure | Digital Gate Entry Application | P1 – Critical | IT + Gate Entry Lead | Not Started | None | Month 1–3 |
| ACT-002 | Phase 1 | Infrastructure | Document Scanning Infrastructure Setup | P1 – Critical | IT Department | Not Started | None | Month 1–2 |
| ACT-003 | Phase 1 | Process | SAP Error & Exception Baseline Documentation | P1 – Critical | SAP Team Lead | Not Started | None | Month 1 |
| ACT-004 | Phase 1 | Infrastructure | QR Code / Barcode Infrastructure for Gate Entry | P2 – High | IT + Gate Entry Lead | Not Started | ACT-001 | Month 2–3 |
| ACT-005 | Phase 1 | Data | Vendor Master Data Audit & Cleansing in SAP | P2 – High | SAP Team + Accounts | Not Started | None | Month 2–3 |
| ACT-006 | Phase 2 | AI / IDP | OCR Engine Deployment | P1 – Critical | IT + AI Vendor | Not Started | ACT-002 | Month 4–5 |
| ACT-007 | Phase 2 | AI / IDP | Intelligent Document Processing (IDP) Platform | P1 – Critical | IT + AI Vendor | Not Started | ACT-006 | Month 4–5 |
| ACT-008 | Phase 2 | Validation | Duplicate Invoice Detection Engine | P1 – Critical | SAP Team + IT | Not Started | ACT-007 | Month 4 |
| ACT-009 | Phase 2 | Compliance | GST Validation Engine (GSTN API Integration) | P1 – Critical | IT + Accounts | Not Started | ACT-005 | Month 5–6 |
| ACT-010 | Phase 2 | Workflow | Basic Workflow Tracking System | P2 – High | IT + SAP Team | Not Started | ACT-001 | Month 4–6 |
| ACT-011 | Phase 2 | Rules | Business Rules Engine Implementation | P1 – Critical | IT + BA Team | Not Started | ACT-007 | Month 5–6 |
| ACT-012 | Phase 2 | Compliance | Digital Audit Trail Infrastructure | P1 – Critical | IT Department | Not Started | ACT-010 | Month 5–6 |
| ACT-013 | Phase 3 | AI | AI-Powered PO Matching Engine | P1 – Critical | IT + AI Vendor | Not Started | ACT-007, ACT-011 | Month 7–9 |
| ACT-014 | Phase 3 | AI | AI Confidence Scoring System | P1 – Critical | IT + AI Vendor | Not Started | ACT-013 | Month 7–8 |
| ACT-015 | Phase 3 | Workflow | Human Approval Workflow (Low-Confidence Queue) | P1 – Critical | IT + SAP Team | Not Started | ACT-014 | Month 8–9 |
| ACT-016 | Phase 3 | Workflow | Exception Queue Management System | P1 – Critical | IT + SAP Team | Not Started | ACT-010 | Month 7–8 |
| ACT-017 | Phase 3 | Analytics | Real-Time Operational Dashboard | P2 – High | IT + Management | Not Started | ACT-012, ACT-016 | Month 9–10 |
| ACT-018 | Phase 3 | Integration | Digital Gate Entry – SAP Real-Time Integration | P1 – Critical | IT + SAP Team | Not Started | ACT-001, ACT-009 | Month 8–10 |
| ACT-019 | Phase 3 | Workflow | Automated Notification Engine | P2 – High | IT Department | Not Started | ACT-010 | Month 9 |
| ACT-020 | Phase 3 | AI | Partial Delivery Intelligence Engine | P2 – High | IT + AI Vendor | Not Started | ACT-013 | Month 10–11 |
| ACT-021 | Phase 3 | Integration | SAP Integration Layer (API Gateway + BAPIs) | P1 – Critical | IT + SAP Team | Not Started | ACT-018 | Month 7–10 |
| ACT-022 | Phase 4 | Automation | Automatic GRN Generation (High-Confidence) | P1 – Critical | IT + SAP + GRN Team | Not Started | ACT-013, ACT-021 | Month 13–14 |
| ACT-023 | Phase 4 | AI | Generative AI Assistant for Operators & Managers | P2 – High | IT + AI Vendor | Not Started | ACT-013, ACT-017 | Month 14–16 |
| ACT-024 | Phase 4 | Analytics | Predictive Analytics & AI Recommendation Engine | P2 – High | IT + AI Vendor | Not Started | ACT-022, ACT-023 | Month 13–15 |
| ACT-025 | Phase 4 | Analytics | Advanced Analytics & Management Reporting Suite | P2 – High | IT + Management | Not Started | ACT-017, ACT-024 | Month 13–14 |
| ACT-026 | Phase 4 | Integration | Vendor Self-Service Portal | P3 – Medium | IT + Vendor Mgmt | Not Started | ACT-009, ACT-021 | Month 15–18 |

---

### 21.3 Phase 1 – Foundation (Month 0–3)

**Objective**: Eliminate paper dependency at the Gate Entry layer, establish digital document infrastructure, and create a measurable baseline for current-state errors. These five actions are prerequisites for all subsequent phases.

---

#### ACT-001 – Digital Gate Entry Application

| Attribute | Detail |
|---|---|
| Task ID | ACT-001 |
| Phase | 1 – Foundation |
| Priority | P1 – Critical |
| Owner | IT Department + Gate Entry Team Lead |
| Timeline | Month 1 – Month 3 |
| Status | Not Started |
| Dependencies | None |
| Enables | ACT-004, ACT-010, ACT-018 |

**Description**: Replace the physical Gate Entry paper register with a tablet- or desktop-based Digital Gate Entry Application. The application must capture all fields currently recorded in the physical register — Invoice Number, Vendor Name, Vehicle Number, Date, Time, Received Quantity, Number of Packages, Part Number, and GRN Required flag — in a structured digital form. The application must auto-generate sequential Gate Entry Numbers (GE000001 format), store all records in a relational database, and allow real-time search by date, vendor, or invoice number.

**Acceptance Criteria**:
- [ ] Digital form captures all Gate Entry Register fields
- [ ] Gate Entry Numbers auto-generated sequentially with no duplicates
- [ ] All records stored in a relational database
- [ ] Search available by date, vendor, and invoice number
- [ ] System deployed and operational at the facility gate
- [ ] Gate Entry team trained on the new system
- [ ] Zero paper registers in use after go-live

---

#### ACT-002 – Document Scanning Infrastructure Setup

| Attribute | Detail |
|---|---|
| Task ID | ACT-002 |
| Phase | 1 – Foundation |
| Priority | P1 – Critical |
| Owner | IT Department |
| Timeline | Month 1 – Month 2 |
| Status | Not Started |
| Dependencies | None |
| Enables | ACT-006, ACT-007 |

**Description**: Procure and deploy document scanners at the Gate Entry point and the SAP Entry workstation. Establish a centralized digital document repository (cloud or on-premise DMS) for storing scanned invoices and delivery challans. All physical invoices must be scanned on arrival and stored digitally with metadata: Invoice Number, Vendor, Date, and Gate Entry Number link.

**Acceptance Criteria**:
- [ ] Scanners deployed at Gate Entry and SAP workstation
- [ ] Digital document repository configured and accessible
- [ ] Naming convention and folder structure defined
- [ ] All incoming invoices scanned within 15 minutes of arrival
- [ ] Scanned documents linked to corresponding Gate Entry record
- [ ] Document retention policy defined and configured

---

#### ACT-003 – SAP Error & Exception Baseline Documentation

| Attribute | Detail |
|---|---|
| Task ID | ACT-003 |
| Phase | 1 – Foundation |
| Priority | P1 – Critical |
| Owner | SAP Team Lead + Business Analyst |
| Timeline | Month 1 |
| Status | Not Started |
| Dependencies | None |
| Enables | All phases (provides baseline KPIs for measuring transformation impact) |

**Description**: Conduct a structured data collection exercise over a minimum 30-day period to document the current-state baseline of SAP posting errors, exception types, exception frequencies, average processing times, and wrong PO selection incidents. This baseline is the measurement benchmark for all subsequent phases.

**Acceptance Criteria**:
- [ ] All exception types categorized and counted (30-day sample minimum)
- [ ] Average invoice processing time measured (Gate Entry to GRN)
- [ ] Frequency of wrong PO selection incidents documented
- [ ] Exception resolution time (average days) measured
- [ ] Daily/weekly invoice volume documented
- [ ] Baseline report published and approved by management

---

#### ACT-004 – QR Code / Barcode Infrastructure for Gate Entry

| Attribute | Detail |
|---|---|
| Task ID | ACT-004 |
| Phase | 1 – Foundation |
| Priority | P2 – High |
| Owner | IT Department + Gate Entry Lead |
| Timeline | Month 2 – Month 3 |
| Status | Not Started |
| Dependencies | ACT-001 |
| Enables | ACT-018 |

**Description**: Integrate QR Code generation into the Digital Gate Entry Application (ACT-001). Each Gate Entry generates a unique QR Code encoding the Gate Entry Number, Invoice Number, Vendor, and Date. A printed QR label is attached to the physical document envelope. At the SAP workstation, a barcode scanner reads the QR Code to auto-populate Gate Entry Number and Invoice Number fields — eliminating manual typing and transcription errors entirely.

**Acceptance Criteria**:
- [ ] QR Code generated automatically for every Gate Entry record
- [ ] QR Code label printer operational at Gate Entry point
- [ ] Barcode scanner deployed at SAP workstation
- [ ] Scanning the QR Code auto-populates GE Number and Invoice Number
- [ ] Gate Entry Number mismatch errors reduced to zero after go-live

---

#### ACT-005 – Vendor Master Data Audit & Cleansing

| Attribute | Detail |
|---|---|
| Task ID | ACT-005 |
| Phase | 1 – Foundation |
| Priority | P2 – High |
| Owner | SAP Team + Accounts Department |
| Timeline | Month 2 – Month 3 |
| Status | Not Started |
| Dependencies | None |
| Enables | ACT-009, ACT-013 |

**Description**: Conduct a comprehensive audit of all vendor records in the SAP Vendor Master. Verify and correct GSTIN numbers, vendor names, bank details, and branch assignments for every active vendor. Identify and merge duplicate vendor records. This cleansed data becomes the validated reference dataset for all automated validations in Phase 2 and beyond.

**Acceptance Criteria**:
- [ ] 100% of active vendor GSTIN numbers verified against GSTN portal
- [ ] Duplicate vendor records identified and resolved
- [ ] Vendor name standardization completed
- [ ] Branch assignments validated for all vendors
- [ ] Vendor master cleansing report published and signed off
- [ ] SAP vendor master freeze date communicated to all teams

---

### 21.4 Phase 2 – Digitization & Rules (Month 3–6)

**Objective**: Automate document digitization using OCR and IDP, enforce structured business rule validation, establish a complete digital audit trail, and eliminate duplicate invoice risk. Phase 2 transforms raw scanned documents into validated, structured data ready for AI processing.

---

#### ACT-006 – OCR Engine Deployment

| Attribute | Detail |
|---|---|
| Task ID | ACT-006 |
| Phase | 2 – Digitization & Rules |
| Priority | P1 – Critical |
| Owner | IT Department + AI/OCR Vendor |
| Timeline | Month 4 – Month 5 |
| Status | Not Started |
| Dependencies | ACT-002 |
| Enables | ACT-007 |

**Description**: Deploy an enterprise-grade OCR engine (Azure AI Document Intelligence, Google Document AI, or equivalent) configured to extract all structured fields from vendor Tax Invoices. Train the model on Prabha Automotives vendor invoice formats. The OCR must achieve ≥98% field extraction accuracy on trained vendor formats before production go-live. Low-confidence extractions are flagged for human review rather than passed downstream.

**Fields Extracted**: Invoice Number, Date, Vendor GSTIN, Buyer GSTIN, Part Number, Quantity, Unit Rate, CGST, SGST, IGST, Total Invoice Amount, Branch, E-Way Bill Number.

**Acceptance Criteria**:
- [ ] OCR engine deployed and integrated with document repository (ACT-002)
- [ ] Model trained on minimum 200 sample invoices from active vendors
- [ ] Field extraction accuracy ≥98% on validation test set
- [ ] Low-confidence extractions (below 80% per field) flagged for human review
- [ ] Processing time per invoice ≤ 30 seconds

---

#### ACT-007 – Intelligent Document Processing (IDP) Platform

| Attribute | Detail |
|---|---|
| Task ID | ACT-007 |
| Phase | 2 – Digitization & Rules |
| Priority | P1 – Critical |
| Owner | IT Department + AI Vendor |
| Timeline | Month 4 – Month 5 |
| Status | Not Started |
| Dependencies | ACT-006 |
| Enables | ACT-008, ACT-011, ACT-013 |

**Description**: Build on the OCR layer (ACT-006) with a full IDP platform that classifies document types (Tax Invoice, Delivery Challan, E-Way Bill, Packing List), extracts structured JSON output, validates field formats (GSTIN format, date validity, numeric ranges), assigns per-field confidence scores, and routes low-confidence documents to a human review queue. The IDP JSON output is the single authoritative data source for all downstream processing.

**Acceptance Criteria**:
- [ ] Document classification accuracy ≥99% for all supported document types
- [ ] Structured JSON output produced for every processed document
- [ ] Field-level confidence scores available for every extracted field
- [ ] Documents below extraction threshold routed to human review queue
- [ ] Pipeline handles PDF, JPG/PNG, and flatbed-scanned documents
- [ ] IDP platform integrated with Workflow Tracking System (ACT-010)

---

#### ACT-008 – Duplicate Invoice Detection Engine

| Attribute | Detail |
|---|---|
| Task ID | ACT-008 |
| Phase | 2 – Digitization & Rules |
| Priority | P1 – Critical |
| Owner | SAP Team + IT Department |
| Timeline | Month 4 |
| Status | Not Started |
| Dependencies | ACT-007 |
| Enables | ACT-011 |

**Description**: Implement an automated duplicate invoice detection engine that runs immediately after IDP extraction. The engine checks every incoming invoice against the historical invoice database for exact duplicates (same invoice number + same vendor) and near-duplicates (same amount + same vendor + same date range with a different invoice number). Detected duplicates are automatically blocked and routed to an exception queue with detailed reasoning before any SAP posting is attempted.

**Acceptance Criteria**:
- [ ] Exact duplicate detection: 100% detection rate
- [ ] Near-duplicate detection: ≥95% detection rate
- [ ] Duplicate block applied before any SAP posting attempt
- [ ] Exception record created with vendor, invoice number, and original posting reference
- [ ] Duplicate exception routed to Accounts team for review
- [ ] Zero duplicate invoices posted in SAP after go-live

---

#### ACT-009 – GST Validation Engine (GSTN API Integration)

| Attribute | Detail |
|---|---|
| Task ID | ACT-009 |
| Phase | 2 – Digitization & Rules |
| Priority | P1 – Critical |
| Owner | IT Department + Accounts Department |
| Timeline | Month 5 – Month 6 |
| Status | Not Started |
| Dependencies | ACT-005 |
| Enables | ACT-011, ACT-018 |

**Description**: Integrate with the Government GSTN API for real-time GSTIN validation on every vendor invoice processed. The engine validates GSTIN format (15-character alphanumeric), confirms the GSTIN is active and registered, verifies the GSTIN matches the vendor's cleansed record in the SAP Vendor Master (ACT-005), and validates that the buyer GSTIN on the invoice matches Prabha Automotives' registered GSTIN. Any mismatch creates a blocking exception before SAP posting is allowed.

**Acceptance Criteria**:
- [ ] GSTN API integration live and tested
- [ ] GSTIN format validation: 100% automated
- [ ] GSTIN active status check: real-time per invoice
- [ ] GSTIN-to-vendor master match: automated
- [ ] Buyer GSTIN validation: automated
- [ ] GST mismatch creates a blocking exception before SAP posting
- [ ] All GST validation results logged in audit trail

---

#### ACT-010 – Basic Workflow Tracking System

| Attribute | Detail |
|---|---|
| Task ID | ACT-010 |
| Phase | 2 – Digitization & Rules |
| Priority | P2 – High |
| Owner | IT Department + SAP Team |
| Timeline | Month 4 – Month 6 |
| Status | Not Started |
| Dependencies | ACT-001 |
| Enables | ACT-012, ACT-016, ACT-017, ACT-019 |

**Description**: Deploy a workflow orchestration system (Microsoft Power Automate, Camunda, or equivalent) that digitally tracks every invoice through its processing lifecycle from Gate Entry creation to GRN generation. Each invoice has a unique digital tracking ID and a status (Received → Scanning → IDP Processing → Validation → PO Matching → SAP Posting → GRN Generated → Closed / Exception). Every status transition is timestamped and attributed to a specific user or system action.

**Acceptance Criteria**:
- [ ] All invoice processing status stages configured in the workflow system
- [ ] Every invoice receives a unique tracking ID upon Gate Entry creation
- [ ] Every status transition is timestamped and user/system-attributed
- [ ] Invoices that have not moved in more than N hours trigger an alert
- [ ] Gate Entry team, SAP team, and management can view invoice status
- [ ] Physical document transfer between teams eliminated by digital handoff

---

#### ACT-011 – Business Rules Engine Implementation

| Attribute | Detail |
|---|---|
| Task ID | ACT-011 |
| Phase | 2 – Digitization & Rules |
| Priority | P1 – Critical |
| Owner | IT Department + Business Analyst |
| Timeline | Month 5 – Month 6 |
| Status | Not Started |
| Dependencies | ACT-007, ACT-008, ACT-009 |
| Enables | ACT-013, ACT-022 |

**Description**: Implement a configurable Business Rules Engine (BRE) that enforces all 19 procurement business rules documented in Section 8 as automated, system-level validation gates. The BRE executes against every invoice after IDP extraction and before any SAP posting is attempted. All rule violations produce structured exception records routed to the appropriate team.

**Business Rules Configured**:
- [ ] BR-PO-005: Invoice quantity ≤ remaining PO open quantity (within ±2% tolerance)
- [ ] BR-INV-001: GSTIN match against vendor master
- [ ] BR-INV-002: Branch number match against PO
- [ ] BR-INV-003: Duplicate invoice block (from ACT-008)
- [ ] BR-INV-004: Invoice date within PO validity period
- [ ] BR-INV-005: Unit rate within configurable tolerance band
- [ ] BR-GRN-001: All mandatory validations passed before GRN posting
- [ ] BR-GE-001: Gate Entry Number exists and is valid before posting

**Acceptance Criteria**:
- [ ] All 19 business rules from Section 8 implemented and tested
- [ ] Rule violation creates structured exception with rule ID and violation details
- [ ] Rules configurable by authorized administrators without code changes
- [ ] Rule execution results logged in audit trail
- [ ] Zero SAP postings that violate any configured rule

---

#### ACT-012 – Digital Audit Trail Infrastructure

| Attribute | Detail |
|---|---|
| Task ID | ACT-012 |
| Phase | 2 – Digitization & Rules |
| Priority | P1 – Critical |
| Owner | IT Department |
| Timeline | Month 5 – Month 6 |
| Status | Not Started |
| Dependencies | ACT-010 |
| Enables | ACT-017, ACT-025 |

**Description**: Implement an immutable digital audit logging system that records every action performed on every invoice throughout its lifecycle. Each log entry captures: Timestamp (UTC), User ID, Action Performed, Invoice ID, Field Changed, Previous Value, New Value, System Source (IDP / BRE / SAP / Manual), and Business Justification for manual overrides. Logs are write-once, append-only, and retained for a minimum of 7 years for regulatory compliance.

**Acceptance Criteria**:
- [ ] Every system action on every invoice logged automatically
- [ ] Every manual override logged with mandatory justification comment
- [ ] Audit logs are immutable (no delete, no update operations allowed)
- [ ] Audit log searchable by Invoice ID, User, Date Range, Action Type
- [ ] Audit log exportable as PDF and CSV for audit submissions
- [ ] 7-year retention policy configured
- [ ] Access to audit logs restricted to authorized roles only

---

### 21.5 Phase 3 – Intelligence & Integration (Month 6–12)

**Objective**: Deploy the AI-powered PO Matching Engine with confidence scoring, build Human Approval and Exception Management workflows, enable real-time SAP integration, and launch the operational dashboard. This is the core transformation phase — shifting from manual decision-making to AI-augmented, human-supervised processing.

---

#### ACT-013 – AI-Powered PO Matching Engine

| Attribute | Detail |
|---|---|
| Task ID | ACT-013 |
| Phase | 3 – Intelligence & Integration |
| Priority | P1 – Critical |
| Owner | IT Department + AI Vendor |
| Timeline | Month 7 – Month 9 |
| Status | Not Started |
| Dependencies | ACT-007, ACT-011 |
| Enables | ACT-014, ACT-020, ACT-022 |

**Description**: Build and deploy an AI-powered multi-field Purchase Order Matching Engine. The engine receives structured invoice data from the IDP platform and matches it against all open Purchase Orders in SAP using a weighted multi-field matching algorithm. The engine returns a ranked list of candidate POs with per-PO confidence scores. The model is trained on historical correct matches extracted from SAP data.

**Matching Dimensions and Weights**:

| Match Dimension | Weight | Match Type |
|---|---|---|
| Vendor Code | 25% | Exact |
| Part Number | 25% | Exact / Normalized |
| Remaining Quantity vs Invoice Qty | 20% | Fuzzy (within tolerance) |
| Unit Rate | 15% | Fuzzy (within tolerance) |
| Branch Code | 10% | Exact |
| Historical Match Pattern | 5% | ML-learned |

**Acceptance Criteria**:
- [ ] Matching engine trained on minimum 12 months of historical SAP data
- [ ] PO matching accuracy ≥95% on validation dataset
- [ ] Confidence score 0–100% produced for every match suggestion
- [ ] Multiple candidate POs returned ranked when confidence < 95%
- [ ] Engine processes each invoice in ≤ 10 seconds
- [ ] Model retraining scheduled quarterly using confirmed matches
- [ ] Wrong PO selection rate reduced to < 1% post-deployment

---

#### ACT-014 – AI Confidence Scoring System

| Attribute | Detail |
|---|---|
| Task ID | ACT-014 |
| Phase | 3 – Intelligence & Integration |
| Priority | P1 – Critical |
| Owner | IT Department + AI Vendor |
| Timeline | Month 7 – Month 8 |
| Status | Not Started |
| Dependencies | ACT-013 |
| Enables | ACT-015 |

**Description**: Implement a confidence score display and routing system on top of the PO Matching Engine. Each match suggestion is presented with a percentage confidence score, a color-coded visual indicator, and a matching factor breakdown explaining which fields matched and which did not. Confidence thresholds determine automatic processing vs. human review routing.

**Confidence Routing Rules**:

| Confidence Score | Route | Action |
|---|---|---|
| ≥ 95% | Auto-process | SAP posting proceeds without operator intervention |
| 75% – 94% | Operator review | Presented to SAP operator for one-click confirmation |
| 50% – 74% | Low-confidence queue | Multiple suggestions shown; operator selects with mandatory comment |
| < 50% | Exception queue | Routed to senior SAP analyst for manual investigation |

**Acceptance Criteria**:
- [ ] Confidence score displayed on every match suggestion
- [ ] Color-coded indicator: Green ≥95%, Amber 75–94%, Red <75%
- [ ] Matching factor breakdown visible to operator
- [ ] Routing rules applied automatically based on configured thresholds
- [ ] Thresholds configurable by authorized administrators
- [ ] Confidence score included in audit trail for every match decision

---

#### ACT-015 – Human Approval Workflow (Low-Confidence Review Queue)

| Attribute | Detail |
|---|---|
| Task ID | ACT-015 |
| Phase | 3 – Intelligence & Integration |
| Priority | P1 – Critical |
| Owner | IT Department + SAP Team |
| Timeline | Month 8 – Month 9 |
| Status | Not Started |
| Dependencies | ACT-014 |
| Enables | ACT-022 |

**Description**: Build a structured Human Approval Workflow for all invoices that do not meet the auto-processing confidence threshold. The approval interface presents the full invoice data and the AI-suggested PO match side-by-side with confidence score and matching breakdown. Approvers can Approve, Reject, Override (with mandatory justification), or Escalate. Every decision is logged in the audit trail. Unactioned approvals escalate automatically when SLA is breached.

**Acceptance Criteria**:
- [ ] Approval queue accessible via web browser and mobile device
- [ ] Invoice data and PO suggestion displayed side-by-side
- [ ] Approve / Reject / Override / Escalate actions all available
- [ ] Reject and Override require mandatory comment
- [ ] SLA timer visible on each pending approval
- [ ] Auto-escalation to supervisor when SLA is breached
- [ ] All approvals logged in audit trail with user, timestamp, decision, and comment
- [ ] Average human review time per invoice ≤ 3 minutes

---

#### ACT-016 – Exception Queue Management System

| Attribute | Detail |
|---|---|
| Task ID | ACT-016 |
| Phase | 3 – Intelligence & Integration |
| Priority | P1 – Critical |
| Owner | IT Department + SAP Team |
| Timeline | Month 7 – Month 8 |
| Status | Not Started |
| Dependencies | ACT-010 |
| Enables | ACT-017 |

**Description**: Replace paper-remark-based exception handling with a fully digital Exception Queue Management System. Every exception — business rule violation, GST mismatch, duplicate invoice, low-confidence match, Gate Entry error — is captured as a structured record with: Exception ID, Type, Invoice Reference, Raised By, Raised Date, Assigned To, Status, Resolution Date, and Resolution Notes. The system tracks SLAs, sends notifications, and provides management with an exception dashboard.

**Exception Types Configured** (from Section 7.1):
- Incorrect Gate Entry Number
- Quantity Mismatch
- Vendor Mismatch
- GST Number Mismatch
- Branch Mismatch
- Invoice Not Found / Duplicate Invoice
- Purchase Order Not Found
- Rate Discrepancy
- Missing Invoice

**Acceptance Criteria**:
- [ ] All exception types from Section 7.1 configured
- [ ] Every exception has a unique ID, assigned owner, and SLA
- [ ] Notification sent to assigned owner immediately on exception creation
- [ ] SLA breach triggers escalation notification to supervisor
- [ ] Exception resolution rate and average resolution time tracked
- [ ] Zero exceptions handled via physical paper after go-live
- [ ] Exception dashboard available to management

---

#### ACT-017 – Real-Time Operational Dashboard

| Attribute | Detail |
|---|---|
| Task ID | ACT-017 |
| Phase | 3 – Intelligence & Integration |
| Priority | P2 – High |
| Owner | IT Department + Management |
| Timeline | Month 9 – Month 10 |
| Status | Not Started |
| Dependencies | ACT-012, ACT-016 |
| Enables | ACT-025 |

**Description**: Design and deploy a role-based real-time operational dashboard accessible to all stakeholder groups. The dashboard consolidates data from the workflow tracking system, exception queue, SAP, and the AI matching engine to provide a live view of procurement process performance with drill-down capability on every metric.

**Dashboard Views by Role**:

| Role | Key Metrics Displayed |
|---|---|
| SAP Operator | Invoices in queue, pending approvals, exceptions assigned to me |
| Gate Entry Operator | Today's Gate Entries, QR codes generated, pending document transfers |
| SAP Team Lead | Processing backlog, exception count, SLA breach alerts |
| Management | Invoice volume, avg processing time, exception rate, PO matching accuracy |
| Accounts Team | GRNs pending payment, GST validation status, invoices awaiting posting |

**Acceptance Criteria**:
- [ ] Dashboard auto-refreshes every 60 seconds
- [ ] Role-based access — each role sees only their relevant metrics
- [ ] KPI trends visible for current day, week, and month
- [ ] Drill-down available on every metric to see underlying invoice list
- [ ] Dashboard accessible on desktop and mobile browser
- [ ] SLA breach indicators highlighted in red/amber

---

#### ACT-018 – Digital Gate Entry – SAP Real-Time Integration

| Attribute | Detail |
|---|---|
| Task ID | ACT-018 |
| Phase | 3 – Intelligence & Integration |
| Priority | P1 – Critical |
| Owner | IT Department + SAP Team |
| Timeline | Month 8 – Month 10 |
| Status | Not Started |
| Dependencies | ACT-001, ACT-009 |
| Enables | ACT-021 |

**Description**: Integrate the Digital Gate Entry Application (ACT-001) with SAP in real time using SAP BAPIs or SAP Integration Suite. When a Gate Entry record is created digitally, the corresponding entry is automatically created in SAP's Gate Entry module within 30 seconds. Combined with QR Code scanning (ACT-004), the SAP operator no longer manually enters Gate Entry Numbers — eliminating this entire class of posting failures.

**Acceptance Criteria**:
- [ ] Every digital Gate Entry triggers immediate SAP Gate Entry creation
- [ ] Gate Entry Number in digital application matches SAP exactly
- [ ] QR Code scan at SAP workstation auto-populates GE Number field
- [ ] Integration SLA: Gate Entry visible in SAP within 30 seconds of creation
- [ ] Integration error handling: failed postings trigger alert and retry queue
- [ ] Gate Entry number mismatch errors reduced to zero after go-live

---

#### ACT-019 – Automated Notification Engine

| Attribute | Detail |
|---|---|
| Task ID | ACT-019 |
| Phase | 3 – Intelligence & Integration |
| Priority | P2 – High |
| Owner | IT Department |
| Timeline | Month 9 |
| Status | Not Started |
| Dependencies | ACT-010 |
| Enables | ACT-026 |

**Description**: Configure an automated notification engine delivering context-aware alerts to relevant stakeholders at key process events via email, SMS, and in-application notifications.

**Key Notification Events**:

| Event | Recipient | Channel | Priority |
|---|---|---|---|
| Material received at gate | Purchase Dept, SAP Team | Email + In-App | High |
| GRN generated | Accounts Dept, Vendor (if portal enabled) | Email | High |
| Exception raised | Assigned owner + Supervisor | Email + SMS | High |
| SLA breach | Owner + Manager | SMS + In-App | Critical |
| PO balance < 10% remaining | Purchase Department | Email | Medium |
| Duplicate invoice detected | Accounts + SAP Team | Email + In-App | High |
| GST validation failed | Accounts + SAP Team | Email | High |

**Acceptance Criteria**:
- [ ] All notification events listed above configured and tested
- [ ] User notification preferences configurable (channel, frequency)
- [ ] Notification delivery confirmed with logging
- [ ] Consolidated digest option available to prevent notification fatigue

---

#### ACT-020 – Partial Delivery Intelligence Engine

| Attribute | Detail |
|---|---|
| Task ID | ACT-020 |
| Phase | 3 – Intelligence & Integration |
| Priority | P2 – High |
| Owner | IT Department + AI Vendor |
| Timeline | Month 10 – Month 11 |
| Status | Not Started |
| Dependencies | ACT-013 |
| Enables | ACT-024 |

**Description**: Enhance the PO Matching Engine (ACT-013) with a Partial Delivery Intelligence layer. For each invoice being processed, the system displays the complete delivery history for the matched PO: total ordered quantity, all prior deliveries with dates and invoice references, cumulative received quantity, and remaining open quantity. Over-receipt attempts trigger a blocking warning. The engine accurately tracks POs with up to 10 partial deliveries.

**Acceptance Criteria**:
- [ ] PO delivery history displayed for every matched PO during processing
- [ ] Remaining PO quantity calculated accurately accounting for all prior receipts
- [ ] Over-receipt attempt triggers a blocking warning requiring supervisor approval
- [ ] Partial delivery tracking accurate for POs with up to 10 partial deliveries
- [ ] Historical delivery timeline visible in the approval interface

---

#### ACT-021 – SAP Integration Layer (API Gateway + BAPIs)

| Attribute | Detail |
|---|---|
| Task ID | ACT-021 |
| Phase | 3 – Intelligence & Integration |
| Priority | P1 – Critical |
| Owner | IT Department + SAP Team |
| Timeline | Month 7 – Month 10 |
| Status | Not Started |
| Dependencies | ACT-018 |
| Enables | ACT-022 |

**Description**: Build a secure, enterprise-grade SAP Integration Layer using SAP Integration Suite, REST API Gateway, and SAP BAPIs to enable real-time bidirectional communication between the automation platform and SAP ERP. The layer handles PO data retrieval (ME23N), Invoice Verification posting (MIRO), Goods Receipt posting (MIGO), GRN data retrieval, Vendor Master lookups, and real-time PO balance queries. All integration calls are authenticated, logged, and subject to retry logic with dead-letter queue handling.

**Acceptance Criteria**:
- [ ] API Gateway deployed with TLS/SSL encryption and OAuth 2.0 authentication
- [ ] SAP BAPIs mapped and tested for: PO read, MIRO post, MIGO post, GRN read, Vendor Master read
- [ ] All API calls logged with request/response payloads for audit purposes
- [ ] Integration handles SAP downtime with retry queue and dead-letter queue
- [ ] Average API response time ≤ 2 seconds for all operations
- [ ] Integration layer tested in SAP sandbox before production deployment

---

### 21.6 Phase 4 – Full Automation & AI (Month 12–18)

**Objective**: Activate fully automatic GRN generation for high-confidence transactions, deploy Generative AI for operator and management support, launch predictive analytics, and build the vendor self-service portal. Phase 4 completes the transformation to an intelligent, largely automated procurement-to-GRN platform.

---

#### ACT-022 – Automatic GRN Generation (High-Confidence Transactions)

| Attribute | Detail |
|---|---|
| Task ID | ACT-022 |
| Phase | 4 – Full Automation & AI |
| Priority | P1 – Critical |
| Owner | IT + SAP Team + GRN Team |
| Timeline | Month 13 – Month 14 |
| Status | Not Started |
| Dependencies | ACT-013, ACT-021 |
| Enables | ACT-024 |

**Description**: Enable fully automatic GRN generation for invoices that simultaneously meet all of the following conditions: IDP extraction confidence ≥98%, AI PO matching confidence ≥95%, all business rules passed, no exceptions raised, and Gate Entry linked and validated. For qualifying invoices, the system automatically posts the MIRO and MIGO transactions in SAP and generates the GRN number with no human touchpoint. The operator receives a completion notification. Invoices outside these thresholds continue through the human approval workflow.

**Acceptance Criteria**:
- [ ] Automatic GRN trigger conditions clearly defined, configured, and documented
- [ ] Auto-posting integrated with SAP via the ACT-021 integration layer
- [ ] Auto-posting tested in SAP sandbox with minimum 100 test transactions
- [ ] GRN generated within 5 minutes of invoice receipt for qualifying transactions
- [ ] Operator notification sent upon every auto-GRN generation
- [ ] Auto-GRN rate target: ≥70% of invoices within 6 months of go-live
- [ ] Auto-posting failure triggers immediate exception queue creation
- [ ] Full audit trail maintained for every auto-generated GRN

---

#### ACT-023 – Generative AI Assistant for Operators & Managers

| Attribute | Detail |
|---|---|
| Task ID | ACT-023 |
| Phase | 4 – Full Automation & AI |
| Priority | P2 – High |
| Owner | IT Department + AI Vendor |
| Timeline | Month 14 – Month 16 |
| Status | Not Started |
| Dependencies | ACT-013, ACT-017 |
| Enables | ACT-024 |

**Description**: Integrate a Generative AI assistant (Azure OpenAI GPT-4 or equivalent) as a conversational interface within the processing platform. The assistant has access to invoice data, PO data, GRN records, exception history, and audit logs. It answers natural language queries, explains AI matching decisions in plain English, proactively surfaces anomalies, and provides contextual guidance during the approval workflow.

**Key Use Cases**:

| Use Case | Example Query | Expected Response |
|---|---|---|
| Status Query | "Show all invoices from ABC Pvt Ltd not yet GRN-posted" | Filtered invoice list with current status and age |
| Match Explanation | "Why did the system suggest PO10025 for this invoice?" | Full matching factor breakdown and confidence score explanation |
| Exception Summary | "Summarize all open exceptions older than 48 hours" | Exception list with owner, age, and recommended action |
| Anomaly Alert | Proactive push | "Invoice INV-V-009 has a rate 35% above the PO rate — review recommended." |
| PO Balance Query | "What is the remaining balance on PO10025?" | Ordered, received, and pending quantities with delivery history |

**Acceptance Criteria**:
- [ ] GenAI assistant accessible from within the processing platform interface
- [ ] Natural language query response time ≤ 5 seconds
- [ ] All 5 key use cases tested and validated with real data
- [ ] AI responses include data source references traceable to actual records
- [ ] Zero hallucinations on structured data queries (verified against SAP)
- [ ] All queries logged for usage analytics and model improvement

---

#### ACT-024 – Predictive Analytics & AI Recommendation Engine

| Attribute | Detail |
|---|---|
| Task ID | ACT-024 |
| Phase | 4 – Full Automation & AI |
| Priority | P2 – High |
| Owner | IT Department + AI Vendor |
| Timeline | Month 13 – Month 15 |
| Status | Not Started |
| Dependencies | ACT-022, ACT-023 |
| Enables | ACT-025 |

**Description**: Deploy a machine learning Predictive Analytics and Recommendation Engine that analyzes historical procurement data to surface forward-looking operational insights. The engine predicts vendor delivery behavior, identifies vendors with recurring data quality issues, recommends PO consolidation, forecasts GRN processing volumes, and detects statistical anomalies in invoice amounts and quantities.

**Prediction Models**:

| Model | Input Data | Output |
|---|---|---|
| Partial Delivery Predictor | Vendor history, PO size, lead time | Probability of partial delivery per PO |
| GRN Processing Time Predictor | Invoice complexity, queue depth | Estimated GRN completion time |
| GST Discrepancy Risk Model | Vendor history, invoice patterns | Risk score for GST mismatch on incoming invoice |
| Invoice Anomaly Detector | Historical invoice amounts and rates | Anomaly score for statistically unusual invoices |
| PO Consolidation Recommender | Open POs, vendor, part, quantity patterns | Suggested PO consolidation opportunities |

**Acceptance Criteria**:
- [ ] Minimum 12 months of training data loaded
- [ ] Partial delivery predictor accuracy ≥80%
- [ ] GRN processing time prediction within ±30 minutes for 85% of invoices
- [ ] Anomaly detection false positive rate < 5%
- [ ] Recommendations visible in management dashboard (ACT-025)

---

#### ACT-025 – Advanced Analytics & Management Reporting Suite

| Attribute | Detail |
|---|---|
| Task ID | ACT-025 |
| Phase | 4 – Full Automation & AI |
| Priority | P2 – High |
| Owner | IT Department + Management |
| Timeline | Month 13 – Month 14 |
| Status | Not Started |
| Dependencies | ACT-017, ACT-024 |
| Enables | None (terminal deliverable) |

**Description**: Expand the real-time operational dashboard (ACT-017) into a comprehensive Management Reporting Suite with historical trend analysis, vendor performance benchmarking, and executive-level procurement reports. All reports are available on-demand and as scheduled automated deliveries.

**Report Catalogue**:

| Report Name | Frequency | Audience | Key Metrics |
|---|---|---|---|
| Daily Processing Summary | Daily (Auto) | SAP Team Lead | Invoices processed, GRNs generated, exceptions raised |
| Weekly Exception Report | Weekly (Auto) | Management | Exception rate, top exception types, avg resolution time |
| Monthly PO Utilization | Monthly (Auto) | Purchase Dept + Accounts | PO consumption %, partial delivery %, open PO aging |
| Vendor Performance Report | Monthly (Auto) | Purchase Dept + Management | Invoice accuracy %, delivery completeness %, GST compliance % |
| AI Matching Accuracy Report | Monthly (Auto) | IT + Management | AI confidence distribution, auto-process %, manual override % |
| GST Compliance Report | Monthly (Auto) | Accounts + Management | GSTR-2A/2B reconciliation, ITC claimed vs. available |
| Audit Readiness Report | Quarterly (On-Demand) | Management + Auditors | Audit trail completeness, exception resolution coverage |

**Acceptance Criteria**:
- [ ] All 7 reports implemented and tested with real data
- [ ] Scheduled reports delivered automatically on time
- [ ] All reports exportable as PDF and Excel
- [ ] Report data consistent with SAP data (reconciliation tested and confirmed)

---

#### ACT-026 – Vendor Self-Service Portal

| Attribute | Detail |
|---|---|
| Task ID | ACT-026 |
| Phase | 4 – Full Automation & AI |
| Priority | P3 – Medium |
| Owner | IT Department + Vendor Management Team |
| Timeline | Month 15 – Month 18 |
| Status | Not Started |
| Dependencies | ACT-009, ACT-021 |
| Enables | None (terminal deliverable) |

**Description**: Build a secure vendor-facing self-service portal where registered vendors submit invoices electronically (eliminating physical paper entirely), track their invoice status in real time, receive GRN notifications, download GRN copies, view payment status, and raise disputes. Vendor-submitted invoices feed directly into the IDP processing pipeline (ACT-007), bypassing the physical scanning step.

**Portal Features**:

| Feature | Description |
|---|---|
| Invoice Submission | Vendor uploads PDF/structured invoice; system validates format on upload |
| Invoice Status Tracking | Vendor sees: Submitted → IDP Processing → Validation → PO Matching → GRN Generated |
| GRN Download | Vendor downloads GRN PDF immediately upon generation |
| Payment Status | Vendor sees expected payment date based on GRN date and payment terms |
| Dispute Submission | Vendor raises a dispute linked to ACT-016 exception queue |
| PO Status View | Vendor views open PO quantities and pending delivery expectations |

**Acceptance Criteria**:
- [ ] Portal secured with vendor-specific login and multi-factor authentication
- [ ] Invoice upload validates file format, size, and mandatory fields on submission
- [ ] Invoice status updates in real time matching internal system status
- [ ] GRN PDF downloadable within 30 minutes of generation
- [ ] Vendor dispute creates an exception record in ACT-016 queue
- [ ] Portal piloted with minimum 5 vendors before general rollout
- [ ] OWASP Top 10 security review completed before production go-live

---

### 21.7 Ownership & RACI Matrix

| Action Area | IT Dept | SAP Team | Purchase Dept | Gate Entry | Accounts | Management | AI Vendor |
|---|---|---|---|---|---|---|---|
| ACT-001: Digital Gate Entry App | R/A | C | I | C | I | A | – |
| ACT-002: Document Scanning | R/A | I | I | C | I | I | – |
| ACT-003: Baseline Metrics | C | R | C | C | C | A | – |
| ACT-004: QR Code Infrastructure | R | C | I | R | I | I | – |
| ACT-005: Vendor Master Audit | C | R | C | I | R | A | – |
| ACT-006: OCR Engine | R | C | I | I | I | I | R |
| ACT-007: IDP Platform | R | C | I | I | I | I | R |
| ACT-008: Duplicate Detection | R | R | I | I | C | I | C |
| ACT-009: GST Validation | R | C | I | I | R | A | – |
| ACT-010: Workflow Tracking | R | C | I | C | C | A | – |
| ACT-011: Business Rules Engine | R | R | C | I | C | A | C |
| ACT-012: Audit Trail | R/A | I | I | I | I | A | – |
| ACT-013: AI PO Matching | R | C | I | I | I | A | R |
| ACT-014: Confidence Scoring | R | C | I | I | I | A | R |
| ACT-015: Human Approval Workflow | R | R | I | I | C | A | C |
| ACT-016: Exception Queue | R | R | I | R | C | A | – |
| ACT-017: Dashboard | R | C | C | C | C | A | – |
| ACT-018: GE–SAP Integration | R | R | I | C | I | A | – |
| ACT-019: Notification Engine | R | C | C | C | C | A | – |
| ACT-020: Partial Delivery Intelligence | R | C | C | I | I | A | R |
| ACT-021: SAP Integration Layer | R | R | I | I | I | A | – |
| ACT-022: Automatic GRN | R | R | I | I | C | A | C |
| ACT-023: GenAI Assistant | R | C | C | I | C | A | R |
| ACT-024: Predictive Analytics | R | C | C | I | C | A | R |
| ACT-025: Management Reports | R | C | C | I | C | A | C |
| ACT-026: Vendor Portal | R | C | C | I | C | A | – |

**RACI Key**: R = Responsible | A = Accountable | C = Consulted | I = Informed

---

### 21.8 Dependency Map

```mermaid
graph LR
    ACT001[ACT-001\nDigital Gate Entry] --> ACT004[ACT-004\nQR Code Infra]
    ACT001 --> ACT010[ACT-010\nWorkflow Tracking]
    ACT001 --> ACT018[ACT-018\nGE-SAP Integration]
    ACT002[ACT-002\nDoc Scanning] --> ACT006[ACT-006\nOCR Engine]
    ACT003[ACT-003\nBaseline Metrics]
    ACT004 --> ACT018
    ACT005[ACT-005\nVendor Master Audit] --> ACT009[ACT-009\nGST Validation]
    ACT005 --> ACT013[ACT-013\nAI PO Matching]
    ACT006 --> ACT007[ACT-007\nIDP Platform]
    ACT007 --> ACT008[ACT-008\nDuplicate Detection]
    ACT007 --> ACT011[ACT-011\nBusiness Rules Engine]
    ACT007 --> ACT013
    ACT008 --> ACT011
    ACT009 --> ACT011
    ACT009 --> ACT018
    ACT009 --> ACT026[ACT-026\nVendor Portal]
    ACT010 --> ACT012[ACT-012\nAudit Trail]
    ACT010 --> ACT016[ACT-016\nException Queue]
    ACT010 --> ACT017[ACT-017\nDashboard]
    ACT010 --> ACT019[ACT-019\nNotifications]
    ACT011 --> ACT013
    ACT011 --> ACT022[ACT-022\nAuto GRN]
    ACT012 --> ACT017
    ACT012 --> ACT025[ACT-025\nMgmt Reports]
    ACT013 --> ACT014[ACT-014\nConfidence Score]
    ACT013 --> ACT020[ACT-020\nPartial Delivery Intel]
    ACT013 --> ACT022
    ACT014 --> ACT015[ACT-015\nHuman Approval]
    ACT015 --> ACT022
    ACT016 --> ACT017
    ACT017 --> ACT025
    ACT018 --> ACT021[ACT-021\nSAP Integration Layer]
    ACT020 --> ACT024[ACT-024\nPredictive Analytics]
    ACT021 --> ACT022
    ACT021 --> ACT026
    ACT022 --> ACT024
    ACT023[ACT-023\nGenAI Assistant] --> ACT024
    ACT024 --> ACT025

    style ACT001 fill:#e3f2fd,stroke:#1565c0
    style ACT002 fill:#e3f2fd,stroke:#1565c0
    style ACT003 fill:#e3f2fd,stroke:#1565c0
    style ACT004 fill:#e3f2fd,stroke:#1565c0
    style ACT005 fill:#e3f2fd,stroke:#1565c0
    style ACT006 fill:#e8f5e9,stroke:#2e7d32
    style ACT007 fill:#e8f5e9,stroke:#2e7d32
    style ACT008 fill:#e8f5e9,stroke:#2e7d32
    style ACT009 fill:#e8f5e9,stroke:#2e7d32
    style ACT010 fill:#e8f5e9,stroke:#2e7d32
    style ACT011 fill:#e8f5e9,stroke:#2e7d32
    style ACT012 fill:#e8f5e9,stroke:#2e7d32
    style ACT013 fill:#fff3e0,stroke:#e65100
    style ACT014 fill:#fff3e0,stroke:#e65100
    style ACT015 fill:#fff3e0,stroke:#e65100
    style ACT016 fill:#fff3e0,stroke:#e65100
    style ACT017 fill:#fff3e0,stroke:#e65100
    style ACT018 fill:#fff3e0,stroke:#e65100
    style ACT019 fill:#fff3e0,stroke:#e65100
    style ACT020 fill:#fff3e0,stroke:#e65100
    style ACT021 fill:#fff3e0,stroke:#e65100
    style ACT022 fill:#fce4ec,stroke:#880e4f
    style ACT023 fill:#fce4ec,stroke:#880e4f
    style ACT024 fill:#fce4ec,stroke:#880e4f
    style ACT025 fill:#fce4ec,stroke:#880e4f
    style ACT026 fill:#fce4ec,stroke:#880e4f
```

**Color Legend**: Blue = Phase 1 | Green = Phase 2 | Orange = Phase 3 | Pink = Phase 4

---

### 21.9 Action Plan Status Dashboard

Use this table as the living project tracker. Update Status and % Complete as implementation progresses.

| Phase | Task ID | Action Item | Category | Priority | Owner | Status | % Complete |
|---|---|---|---|---|---|---|---|
| Phase 1 | ACT-001 | Digital Gate Entry Application | Infrastructure | P1 – Critical | IT + Gate Entry | Not Started | 0% |
| Phase 1 | ACT-002 | Document Scanning Infrastructure | Infrastructure | P1 – Critical | IT Department | Not Started | 0% |
| Phase 1 | ACT-003 | SAP Error & Exception Baseline | Process | P1 – Critical | SAP Team Lead | Not Started | 0% |
| Phase 1 | ACT-004 | QR Code / Barcode Infrastructure | Infrastructure | P2 – High | IT + Gate Entry | Not Started | 0% |
| Phase 1 | ACT-005 | Vendor Master Data Audit & Cleansing | Data | P2 – High | SAP + Accounts | Not Started | 0% |
| Phase 2 | ACT-006 | OCR Engine Deployment | AI / IDP | P1 – Critical | IT + AI Vendor | Not Started | 0% |
| Phase 2 | ACT-007 | IDP Platform Deployment | AI / IDP | P1 – Critical | IT + AI Vendor | Not Started | 0% |
| Phase 2 | ACT-008 | Duplicate Invoice Detection Engine | Validation | P1 – Critical | SAP + IT | Not Started | 0% |
| Phase 2 | ACT-009 | GST Validation Engine (GSTN API) | Compliance | P1 – Critical | IT + Accounts | Not Started | 0% |
| Phase 2 | ACT-010 | Basic Workflow Tracking System | Workflow | P2 – High | IT + SAP Team | Not Started | 0% |
| Phase 2 | ACT-011 | Business Rules Engine Implementation | Rules | P1 – Critical | IT + BA Team | Not Started | 0% |
| Phase 2 | ACT-012 | Digital Audit Trail Infrastructure | Compliance | P1 – Critical | IT Department | Not Started | 0% |
| Phase 3 | ACT-013 | AI-Powered PO Matching Engine | AI | P1 – Critical | IT + AI Vendor | Not Started | 0% |
| Phase 3 | ACT-014 | AI Confidence Scoring System | AI | P1 – Critical | IT + AI Vendor | Not Started | 0% |
| Phase 3 | ACT-015 | Human Approval Workflow | Workflow | P1 – Critical | IT + SAP Team | Not Started | 0% |
| Phase 3 | ACT-016 | Exception Queue Management System | Workflow | P1 – Critical | IT + SAP Team | Not Started | 0% |
| Phase 3 | ACT-017 | Real-Time Operational Dashboard | Analytics | P2 – High | IT + Management | Not Started | 0% |
| Phase 3 | ACT-018 | Gate Entry – SAP Real-Time Integration | Integration | P1 – Critical | IT + SAP Team | Not Started | 0% |
| Phase 3 | ACT-019 | Automated Notification Engine | Workflow | P2 – High | IT Department | Not Started | 0% |
| Phase 3 | ACT-020 | Partial Delivery Intelligence Engine | AI | P2 – High | IT + AI Vendor | Not Started | 0% |
| Phase 3 | ACT-021 | SAP Integration Layer (API + BAPIs) | Integration | P1 – Critical | IT + SAP Team | Not Started | 0% |
| Phase 4 | ACT-022 | Automatic GRN Generation | Automation | P1 – Critical | IT + SAP + GRN | Not Started | 0% |
| Phase 4 | ACT-023 | Generative AI Assistant | AI | P2 – High | IT + AI Vendor | Not Started | 0% |
| Phase 4 | ACT-024 | Predictive Analytics & AI Reco Engine | Analytics | P2 – High | IT + AI Vendor | Not Started | 0% |
| Phase 4 | ACT-025 | Advanced Analytics & Mgmt Reports | Analytics | P2 – High | IT + Management | Not Started | 0% |
| Phase 4 | ACT-026 | Vendor Self-Service Portal | Integration | P3 – Medium | IT + Vendor Mgmt | Not Started | 0% |

**Priority Legend**: P1 – Critical (blocks subsequent work; must deliver on schedule) | P2 – High (important; minor delay acceptable) | P3 – Medium (valuable; can be deferred if capacity constrained)

**Status Values**: Not Started | In Planning | In Progress | In Testing | Completed | On Hold | Blocked

---

*Document prepared by the Enterprise Business Analysis and AI Solution Architecture Team. This document serves as the foundational input for BRD, FRD, Solution Architecture Design, SAP Integration Design, AI Automation Design, and Development Planning for the Prabha Automotives Industries Digital Procurement Transformation Program.*

---

**END OF DOCUMENT**

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | June 2026 | Enterprise BA Team | Initial AS-IS process documentation |
| 1.1 | June 2026 | Enterprise BA Team | Added Section 21 – Complete Implementation Action Plan: 26 action items across 4 phases with Gantt, RACI Matrix, Dependency Map, and Status Dashboard |

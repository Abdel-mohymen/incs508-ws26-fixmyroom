# Software Requirements Specification

**for**

## FixMyRoom — Maintenance Requests for Student Housing

**Version 2.0**

**Prepared by (Team: Re project MAT):**

* Abdallah Ahmed Mohamed (`16004141` — `abdallaahmadd`) — Team Leader

* Mohamed Abdelmohaymen (`16008868` — `Abdel-mohymen`)

* Takiee-allah Tarek Elghabaty (`16001345` — `TakieeAllah`)

* Ali Wael Hamed (`10003002` — `alihamed64`)

* Mohamed Mahmoud (`16008438` — `mxdo112`)

**Organization:** CampusLiving Berlin (German International University — INCS508 Requirements Engineering, Winter 2026)

**Date Created:** November 30, 2026

**Last Updated:** December 11, 2026

## Table of Contents

* Revision History

* 1. Introduction

  * 1.1 Purpose

  * 1.2 Document Conventions

  * 1.3 Intended Audience and Reading Suggestions

  * 1.4 Product Scope

  * 1.5 References

* 2. Overall Description

  * 2.1 Product Perspective

  * 2.2 Product Functions

  * 2.3 User Classes and Characteristics

  * 2.4 Operating Environment

  * 2.5 Design and Implementation Constraints

  * 2.6 User Documentation

  * 2.7 Assumptions and Dependencies

* 3. External Interface Requirements

  * 3.1 User Interfaces

  * 3.2 Hardware Interfaces

  * 3.3 Software Interfaces

  * 3.4 Communications Interfaces

* 4. System Features

  * 4.1 F1 — Residents can add new maintenance requests

  * 4.2 F2 — Associating request priority to each request in the system

  * 4.3 F3 — Residents can view the current status of their requests

  * 4.4 F4 — Each request is assigned to the relevant maintenance team

  * 4.5 [deleted] F5 — System keeps track of how long requests take from first creation of request until it closes

  * 4.6 [new] F6 — Management can measure how quickly a request gets handled

* 5. Other Nonfunctional Requirements

  * 5.1 Performance Requirements

  * 5.2 Safety Requirements

  * 5.3 Security Requirements

  * 5.4 Software Quality Attributes

  * 5.5 Business Rules

* 6. Other Requirements & Traceability Matrix

* Appendix A: Glossary

* Appendix B: Analysis Models

* Appendix C: To Be Determined List

## Revision History

| Name (GitHub) | Date | Reason For Changes | Version | 
| ----- | ----- | ----- | ----- | 
| Mohamed Mahmoud (`mxdo112`) | 2026-11-30 | Initial SRS structure, Introduction, Overall Description, and F1 requirements (R01–R04) | 1.0 | 
| Ali Wael Hamed (`alihamed64`) | 2026-11-30 | Added F2 priority evaluation & urgency requirements (R05–R09) | 1.0 | 
| Abdallah Ahmed Mohamed (`abdallaahmadd`) | 2026-11-30 | Added F3 status lifecycle requirements (R11, R11.1–R11.3) and External Interfaces | 1.0 | 
| Mohamed Abdelmohaymen (`Abdel-mohymen`) | 2026-11-30 | Added F4 team assignment & notification requirements (R10, R12, R13) and Prototype Traceability | 1.0 | 
| Takiee-allah Tarek Elghabaty (`TakieeAllah`) | 2026-11-30 | Added F5 elapsed-time tracking & overdue alerts (R14, R15), NFRs, Business Rules, and Appendices | 1.0 | 
| Abdallah Ahmed Mohamed (`abdallaahmadd`) | 2026-12-11 | Updated SRS to Version 2.0, standardized auto-grader change tags (`[new]`, `[modified]`, `[deleted]`), and added Management Reports interface (Section 3.1) | 2.0 | 
| Ali Wael Hamed (`alihamed64`) | 2026-12-11 | Modified R09 to remove ambiguity (`within 4 hours`) and aligned Sections 2.5, 5.1, and 5.5 (BR-03) | 2.0 | 
| Mohamed Abdelmohaymen (`Abdel-mohymen`) | 2026-12-11 | Modified R12 (simplified assignment rejection) and R13 (BG2 → BG1); updated Section 6 Traceability Matrix for `M2/prototype/index.html` (R01–R20) | 2.0 | 
| Takiee-allah Tarek Elghabaty (`TakieeAllah`) | 2026-12-11 | Marked F5, R14, and R15 as `[deleted]` preserving original Iteration 1 text; cleaned deprecated overdue/elapsed-time references across Sections 1–5 and Appendices | 2.0 | 
| Mohamed Mahmoud (`mxdo112`) | 2026-12-11 | Added F6 and new managerial reporting requirements (R16–R20), including R18 access control in Section 5.3 | 2.0 | 

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the requirements for **FixMyRoom (Version 2.0)**, a maintenance request reporting, assignment, status-tracking, and managerial reporting system for **CampusLiving Berlin**. This document covers the second-iteration scope consisting of five active system features (**F1–F4, F6**, with **F5** deleted) and twenty tracked requirements (**R01–R20**, including modified **R09, R12, R13**, deleted **R14–R15**, and newly added **R16–R20**) structured in accordance with the IEEE Std 830-1998 template and the Principle-Driven Requirements Engineering (PDRE) methodology.

### 1.2 Document Conventions

* **Feature IDs:** System features are numbered `F1` through `F6` (`F1`–`F4` and `F6` are active; `F5` is deleted in Version 2.0).

* **Requirement IDs:** All requirements are uniquely numbered `R01` through `R20` (with sub-requirements `R02.1`, `R02.2`, `R11.1`, `R11.2`, and `R11.3` refining their parent requirement).

* **Change Tracking Tags (Version 2.0):** Requirements changed since Version 1.0 are prefixed at the start of the line with a lowercase tag in square brackets followed by a single space and the ID:

  * `[new]` — Added in Version 2.0 (`R16`–`R20`, `F6`)

  * `[modified]` — Revised from Version 1.0 (`R09`, `R12`, `R13`)

  * `[deleted]` — Removed in Version 2.0 while preserving the original Version 1.0 text (`R14`, `R15`, `F5`)

  * Unchanged requirements carry no tag.

* **Requirement Classifications:**

  * `FR` — Functional Requirement

  * `NFR` — Non-Functional Requirement

  * `C` — Constraint

* **Traceability Tags:** Each requirement is assigned to exactly one feature (`F1`–`F6`) and traced to the CampusLiving Berlin case study business goals (`BG1`–`BG4`) and the corresponding interactive controls in `M2/prototype/index.html`.

* **Priority Scale (System Requests):** Request priorities run from `1` (Low) to `4` (Very High), where `4` is the highest urgency.

* **PDRE Alignment:** Each requirement targets a single responsibility (S), avoids duplicating rules across sections (DRY) by referencing Section 5.5 Business Rules, avoids vendor lock-in (D), and stays strictly within scope (YAGNI).

### 1.3 Intended Audience and Reading Suggestions

* **Developers & Prototype Builders:** Focus on Sections 2, 3, 4, and 5 to implement all active features (`F1`–`F4`, `F6`), data validation rules, status transitions, managerial reports, and security/timing constraints.

* **Testers / QA:** Focus on Section 4 (Stimulus/Response Sequences and `R01`–`R20`) and Section 6 (Traceability Matrix) to verify every active requirement and edge case against `M2/prototype/index.html`.

* **Project Client & Management (Ms. Sabine Kraus, CampusLiving Management Board):** Focus on Section 1.4 (Product Scope), Section 2.2 (Product Functions), Section 4.6 (F6 Management Reports), and Section 6 (Traceability Matrix) to confirm alignment with business goals.

* **Caretakers, Head Caretaker (Mr. Dariusz Nowak), External Contractors, and Residents' Council (Mr. Kofi Mensah):** Focus on Section 2.3 (User Classes) and Section 4 (System Features) to validate day-to-day workflows.

### 1.4 Product Scope

CampusLiving Berlin is a non-profit student housing provider operating three residence buildings with several hundred furnished rooms, shared kitchens, and laundry rooms for local and international university students. Currently, residents submit maintenance issues by email to the housing office or via paper forms at the caretakers' office, causing lost or duplicated requests, no visibility for residents, no priority overview for caretakers, and no turnaround tracking for management.

**FixMyRoom** replaces this manual workflow with a unified digital system for submitting, prioritizing, assigning, tracking, and reporting on maintenance requests.

**Business Goals (from Case Study):**

* **BG1:** No maintenance request gets lost.

* **BG2:** Urgent problems are fixed faster than today.

* **BG3:** Residents always know the status of their request.

* **BG4:** Management can measure how quickly requests are handled.

**In Scope:**

* Reporting a problem (in private rooms or shared facilities).

* Prioritizing, assigning, and scheduling maintenance work.

* Tracking request status across its lifecycle.

* Closing completed requests.

* Providing managerial reports on turnaround times, 4-hour Priority 4 SLA compliance, fixed request counts, and open request counts per priority level (restricted to managerial users).

**Out of Scope (Version 2.0):**

* Rent payments.

* Room allocation.

* Purchasing of spare parts.

* Contractor invoicing.

### 1.5 References

1. *Requirements Engineering – Case Study: FixMyRoom (Maintenance Requests for Student Housing)*, INCS508, German International University, Winter 2026.

2. *IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications* (Course SRS Template, Week 7).

3. *Lecture 8: Principle-Driven Requirements Engineering (PDRE)*, Dr. John Zaki, INCS508, German International University, Winter 2026.

4. *Requirements Engineering Project – Milestone 1 Specification*, INCS508, German International University, Winter 2026.

5. *Requirements Engineering Project – Milestone 2 Specification*, INCS508, German International University, Winter 2026.

## 2. Overall Description

### 2.1 Product Perspective

FixMyRoom is a new, self-contained software system replacing CampusLiving Berlin's existing email-based and paper-form maintenance reporting process. It serves as the central operational hub connecting residents, the caretaker team (including the Head Caretaker), external contractors, and housing operations management.

### 2.2 Product Functions

FixMyRoom tracks the following system features:

F1 — "Residents can add new maintenance requests."

F2 — "Associating request priority to each request in the system."

F3 — "Residents can view the current status of their requests."

F4 — "Each request is assigned to the relevant maintenance team."

[deleted] F5 — "System keeps track of how long requests take from first creation of request until it closes." (BG4)

[new] F6 — "Management can measure how quickly a request gets handled." (BG4)

### 2.3 User Classes and Characteristics

| User Class / Stakeholder | Role in FixMyRoom | Characteristics & Access Level | 
| ----- | ----- | ----- | 
| **Residents** | Submit maintenance requests for their room or shared areas and view the current status of their own requests. | University students across three residence buildings, many international; varying technical backgrounds; restricted to creating and viewing their own requests. | 
| **Head Caretaker (Mr. Dariusz Nowak)** | Evaluates and assigns request priorities, assigns requests to caretakers or external contractors, and oversees all operational requests. | Operational lead of the maintenance team; full operational visibility over request queues and assignments. | 
| **Caretakers** | Review incoming requests, assist in priority evaluation, assign requests to approved fixing teams, and perform in-house repairs. | Small team working inside residence buildings, including basements and plant rooms; need clear priority ordering and mobile-friendly access. | 
| **External Contractors** | View maintenance requests assigned to them by caretakers and update request statuses as work starts and finishes. | Plumbers, electricians, and other licensed trades registered in FixMyRoom with specific approved repair types; restricted to requests assigned to them. | 
| **Head of Housing Operations (Ms. Sabine Kraus)** | Project client, budget owner, and managerial user; views managerial performance and workload reports (`R16`–`R20`). | Management stakeholder with authorized access to request reports (`R18`) focused on accountability and response-time metrics (`BG4`). | 
| **Housing Office (Ms. Hanna Vogel)** | Handles tenancy contracts, complaints, and costs. | Secondary stakeholder; benefits from fewer lost requests and resident complaints. | 
| **CampusLiving Management Board** | Managerial users who view performance reports (`R16`–`R20`) and approve budgets. | Executive stakeholder with authorized access to request reports (`R18`); relies on measurable handling times (`BG4`). | 
| **Residents' Council Chair (Mr. Kofi Mensah)** | Represents residents' interests, privacy, and room-entry concerns. | Advisory stakeholder validating resident usability and room-entry permission rules. | 

### 2.4 Operating Environment

* **Client Environment:** Web-based application accessible from modern desktop and mobile browsers used by residents, caretakers (working on-site across buildings, basements, and plant rooms), external contractors, and managerial users.

* **Server & Database Environment:** Application backend connected to a database configured with encryption at rest for resident personal data and least-privilege database access (`R04`).

* **Connectivity Note:** Caretakers operate in basements and plant rooms where signal strength may vary; interface flows should remain lightweight.

### 2.5 Design and Implementation Constraints

* **C1 — Very High Priority Turnaround (`R09`):** Requests with very high priority must be fixed within 4 hours (`BG2`, `F2`).

* **C2 — Data Privacy & Security (`R04`, `R18`):** The system stores personal data about residents (names, phone numbers, room numbers, room-entry permissions) and must automatically encrypt stored personal information in the database running with the least possible privilege (`R04`). Access to managerial request reports is restricted strictly to managerial users (`R18`).

* **C3 — Physical Work Environment:** Caretakers work inside residence buildings, including basements and plant rooms.

* **C4 — Budget Constraint:** The project budget is limited and subject to approval by the CampusLiving Management Board.

### 2.6 User Documentation

* Quick-start guide for residents on submitting room vs. shared-facility requests and checking status.

* Operational guide for caretakers and external contractors covering priority evaluation, repair-type assignment validation, and status updates.

* Managerial reporting guide for viewing turnaround metrics, Priority 4 SLA compliance, and open/fixed request counts.

* Prototype run and demonstration walkthrough included in `README.md` and `M2/prototype/README.md`.

### 2.7 Assumptions and Dependencies

* All three residence buildings and their rooms/shared facilities have standardized building numbers, room numbers, and facility numbers.

* External contractors are onboarded into FixMyRoom with verified repair-type approvals (e.g., plumbing, electrical) maintained by housing operations or the Head Caretaker.

* Managerial users (Head of Housing Operations and Management Board representatives) are provisioned with a distinct managerial role in FixMyRoom (`R18`).

* Users have access to a web-capable device (smartphone, tablet, or computer) to access FixMyRoom.

* Open case-study details listed in Appendix C (exact authentication provider, supported languages, and official building numbering scheme) will be finalized in subsequent milestones.

## 3. External Interface Requirements

### 3.1 User Interfaces

* **Resident Portal:** Request submission form distinguishing private-room requests (building, room number, resident name, phone number, room-entry permission, problem overview) from shared-facility requests (building number, shared room, resident name, phone number, broken facility number, problem overview), plus a personal request status list displaying the 3-step lifecycle stepper.

* **Caretaker & Head of Caretaker Dashboard:** Priority-sorted request queue (ordered `4` Very High down to `1` Low) displaying request ID, location, problem overview, priority level, assigned fix team, status, and repair-type approval rejection feedback during assignment (`R12`).

* **Fix Team / External Contractor Workspace:** Assigned-requests queue displaying assigned request details, in-app assignment notifications (request ID, building and room number, priority level, problem description — `R13`), and action controls to approve starting work (`Undergoing Fix`) and confirm completion (`Fixed`).

* **Management Reports Dashboard (`F6`):** Restricted reporting view accessible only to managerial users (`R18`) displaying:

  * Average time from request creation to `"Fixed"` status for each priority level (`R16`).

  * Percentage of Priority `4` (Very High) requests that reached `"Fixed"` status within 4 hours of their creation (`R17`).

  * Total number of requests that have reached `"Fixed"` status (`R19`).

  * Current number of requests not yet in `"Fixed"` status, broken down by each priority level (`R20`).

### 3.2 Hardware Interfaces

No specialized hardware interfaces are required. The system interacts with standard client devices (smartphones, tablets, and desktop/laptop computers) via a web browser.

### 3.3 Software Interfaces

* **Database Management System:** Stores maintenance requests, user accounts and roles, repair-type approvals, status history, and creation/completion timestamps. Resident personal data is encrypted at rest and accessed using a least-privilege database role (`R04`).

* **System Clock / Timestamp Service:** Records accurate creation and `"Fixed"` completion timestamps to compute per-priority average resolution times (`R16`) and the percentage of Priority `4` requests fixed within 4 hours of their creation (`R17`).

### 3.4 Communications Interfaces

* **Client–Server Communication:** Standard HTTPS protocol between client browsers and the FixMyRoom backend to protect personal resident data and managerial reports in transit.

* **In-App Notification Channel:** Internal notification service delivering real-time in-app alerts to assigned fix team members upon assignment (`R13`).

## 4. System Features

### 4.1 F1 — Residents can add new maintenance requests

#### 4.1.1 Description and Priority

**Feature Statement:** `"Residents can add new maintenance requests."`

**Priority:** High (Core MVP feature addressing BG1: *No maintenance request gets lost*).

Allows residents to digitally log maintenance issues for either their private room or a shared area/facility with complete location, contact, and problem details, while ensuring every request receives a unique ID and resident personal data is securely stored.

#### 4.1.2 Stimulus/Response Sequences

1. **Stimulus:** Resident opens the "New Maintenance Request" form and selects request location type (Resident's Room or Shared Facility).

   **Response:** System displays the required fields for the selected type (`R02.1` for resident's room; `R02.2` for shared room/facility) along with the problem overview field (`R03`).

2. **Stimulus:** Resident fills in all required information and submits the request.

   **Response:** System validates required fields, generates a unique request ID (`R01`), encrypts and stores the resident's personal data with least-privilege database access (`R04`), records the creation timestamp, and confirms submission.

3. **Stimulus:** Resident attempts to submit a request with missing required fields.

   **Response:** System blocks submission and highlights the missing required fields.

#### 4.1.3 Functional Requirements (and Associated Feature Requirements)

R01 (FR) [F1 | BG1]: Each maintenance request is associated with a unique ID. (BG1, F1)

R02 (FR) [F1 | BG1]: Residents' request entries must include necessary information to accurately identify and reach the source of the problem. (BG1, F1)

R02.1 (FR) [F1 | BG1]: Requests in a resident's room must include building & room numbers, name of resident, phone number of resident, and permission info about entering the resident's room.

R02.2 (FR) [F1 | BG1]: Requests about a shared room/facility must include building number, shared room, name of resident, phone number of resident and broken facility number.

R03 (FR) [F1 | BG1]: Each resident's request must include a report/overview of the problem that needs to be fixed. (BG1, F1)

*Associated Non-Functional Requirement for F1:* **R04 (NFR)** — specified in Section 5.3 (Security Requirements).

### 4.2 F2 — Associating request priority to each request in the system

#### 4.2.1 Description and Priority

**Feature Statement:** `"Associating request priority to each request in the system."`

**Priority:** High (Core MVP feature addressing BG2: *Urgent problems are fixed faster than today*).

Enables the Head of Caretaker and the caretaker team to evaluate and assign a standardized priority level (1 to 4) to each request so the system automatically surfaces the most urgent and hazardous issues first.

#### 4.2.2 Stimulus/Response Sequences

1. **Stimulus:** Head of Caretaker or a caretaker reviews an incoming request's problem report, checks duplicate reports for the same issue, and assesses whether the issue poses a safety hazard.

   **Response:** System allows the caretaker team to assign a priority from `1` (Low) to `4` (Very High) (`R05`, `R06`, `R08`). If the issue poses a hazard, it is immediately assigned Priority `4` (Very High) without further evaluation (`R08`).

2. **Stimulus:** A priority level is saved or updated on a request.

   **Response:** System automatically re-sorts the request list in descending order from highest (`4`) to lowest (`1`) priority (`R07`).

#### 4.2.3 Functional Requirements (and Associated Constraints)

R05 (FR) [F2 | BG2]: Request priorities are decided by Head of Caretaker and his team of caretakers. (BG2, F2)

R06 (FR) [F2 | BG2]: Request priorities are ordered from 1 (low) to 4 (Very High). (BG2, F2)

R07 (FR) [F2 | BG2]: The system automatically sorts requests by order of highest (4) to lowest (1) priority. (BG2, F2)

R08 (FR) [F2 | BG2]: Request priorities are evaluated by caretaker team according to residents' reports, number of reports for the same issue by different residents, and whether the issue poses a hazard for residents, in which case would get a Very High priority without the need for further evaluation. (BG2, F2)

*Associated Constraint for F2:* **R09 (C)** — specified in Section 5.1 (Performance Requirements) and Section 2.5 (Design and Implementation Constraints).

### 4.3 F3 — Residents can view the current status of their requests

#### 4.3.1 Description and Priority

**Feature Statement:** `"Residents can view the current status of their requests."`

**Priority:** High (Core MVP feature addressing BG3: *Residents always know the status of their request*).

Defines a clear three-state lifecycle for every maintenance request and updates the status automatically as the assigned fix team accepts and completes work, ensuring residents always see accurate progress.
-----------

#### 4.3.2 Stimulus/Response Sequences

1. **Stimulus:** Caretaker assigns a maintenance request to a fix team.

   **Response:** System sets the request status to `"Awaiting Fix Team Response"` (`R11.1`).

2. **Stimulus:** Assigned fix team approves starting the fix while the request status is `"Awaiting Fix Team Response"`.

   **Response:** System transitions the request status to `"Undergoing Fix"` (`R11.2`).

3. **Stimulus:** Assigned fix team confirms completion of the fix while the request status is `"Undergoing Fix"`.

   **Response:** System transitions the request status to `"Fixed"` (`R11.3`).

4. **Stimulus:** Resident opens their "My Maintenance Requests" view.

   **Response:** System displays each of the resident's submitted requests along with its current status state (`"Awaiting Fix Team Response"`, `"Undergoing Fix"`, or `"Fixed"`).

#### 4.3.3 Functional Requirements

R11 (FR) [F3 | BG3]: Maintenance requests' lifecycle includes three status states. (BG3, F3)

R11.1 ("Awaiting Fix Team Response"): When a maintenance request is assigned to a fix team, the system shall set the request status to "Awaiting Fix Team Response"

R11.2 ("Undergoing Fix"): When the assigned fix team approves starting the fix and the request status is "Awaiting Fix Team Response", the system shall set the request status to "Undergoing Fix"

R11.3 ("Fixed"): When the assigned fix team confirms completion of the fix and the request status is "Undergoing Fix", the system shall set the request status to "Fixed". (BG3, F3)

### 4.4 F4 — Each request is assigned to the relevant maintenance team

#### 4.4.1 Description and Priority

**Feature Statement:** `"Each request is assigned to the relevant maintenance team."`

**Priority:** High (Core MVP feature addressing BG1 and BG2).

Allows caretakers to assign requests to either internal caretakers or external contractors within FixMyRoom, rejects assignments to fix team members who are not approved for the request's repair type, and notifies the assigned fix team member immediately with full job details.

#### 4.4.2 Stimulus/Response Sequences

1. **Stimulus:** Caretaker selects a request and chooses a fix team member (caretaker or external contractor) to assign it to.

   **Response:** System verifies whether the selected fix team member is approved for the request's repair type (e.g., plumbing, electrical) (`R12`).

2. **Stimulus (Invalid Assignment):** Selected fix team member is **not** approved for the request's repair type.

   **Response:** System rejects the assignment (`R12`).

3. **Stimulus (Valid Assignment):** Selected fix team member **is** approved for that repair type.

   **Response:** System assigns the request to the fix team member so it appears in their FixMyRoom view (`R10`), sets status to `"Awaiting Fix Team Response"` (`R11.1`), and sends an in-app notification containing the request's ID, building and room number, priority level, and the resident's problem description (`R13`).

#### 4.4.3 Functional Requirements

R10 (FR) [F4 | BG1]: Caretaker team reviewing requests assign each request on the system to the corresponding fixing team, whether other caretakers or external contractors, who are also a part of the FixMyRoom system and can view requests assigned to them by caretakers. (BG1, F4)

[modified] R12 (FR) [F4 | BG2]: When a caretaker assigns a maintenance request to a fix team member who is not approved for the request's repair type, the system shall reject the assignment. (BG2, F4)

[modified] R13 (FR) [F4 | BG1]: When a caretaker assigns a maintenance request to a fix team member, the system shall send that fix team member an in-app notification containing the request's ID, building and room number, priority level, and the resident's problem description. (BG1, F4)

### 4.5 [deleted] F5 — System keeps track of how long requests take from first creation of request until it closes

#### 4.5.1 Status Note

**Status:** Deleted in Version 2.0 (replaced by **F6** and requirements **R16–R20**). The original Version 1.0 requirements are retained below verbatim with the `[deleted]` tag for traceability and change-tracking compliance.

#### 4.5.2 Deleted Functional Requirements (Original Version 1.0 Text)

[deleted] R14 (FR) [F5 | BG2, BG4]: When a maintenance request with priority 4 (Very High) has not reached the status "Fixed" within 4 hours of its creation, the system shall send an in-app notification to the Head of Caretaker and mark the request as "Overdue" in red on the request list. (BG2, BG4, F5)

[deleted] R15 (FR) [F5 | BG4]: For each maintenance request whose status is not "Fixed", the system shall display the time elapsed since the request was created, in hours and minutes, on the caretakers' request list and on the resident's view of their own requests. (BG4, F5)

### 4.6 [new] F6 — Management can measure how quickly a request gets handled

#### 4.6.1 Description and Priority

**Feature Statement:** `"Management can measure how quickly a request gets handled."`

**Priority:** High (Core Iteration 2 feature addressing BG4: *Management can measure how quickly requests are handled*).

Provides managerial users with a dedicated, access-controlled reporting view summarizing average resolution times per priority level, 4-hour SLA compliance for Priority `4` (Very High) requests, total resolved requests, and current open backlog per priority level.

#### 4.6.2 Stimulus/Response Sequences

1. **Stimulus:** An authenticated managerial user opens the Management Reports dashboard.

   **Response:** System verifies managerial authorization (`R18`) and displays the average creation-to-`"Fixed"` time per priority level (`R16`), the percentage of Priority `4` requests fixed within 4 hours of their creation (`R17`), the total count of `"Fixed"` requests (`R19`), and the current count of unfixed requests for each priority level (`R20`).

2. **Stimulus:** A non-managerial user (resident, caretaker, or external contractor) attempts to access request reports.

   **Response:** System denies access and restricts report visibility to managerial users only (`R18`).

#### 4.6.3 Functional Requirements (and Associated Feature Requirements)

[new] R16 (FR) [F6 | BG4]: For managerial users, the system shall show for each priority level the average time from time of requests' creation to requests having a "Fixed" status. (BG4, F6)

[new] R17 (FR) [F6 | BG4]: The system shall show managerial users the percentage of priority 4 (Very High) requests that have reached a "Fixed" status within 4 hours of their creation. (BG4, F6)

[new] R19 (FR) [F6 | BG4]: The system shall show managerial users the number of requests that have reached "Fixed" status. (BG4, F6)

[new] R20 (FR) [F6 | BG4]: The system shall show managerial users the current number of requests that have not yet reached a "Fixed" status for each priority level. (BG4, F6)

*Associated Non-Functional Requirement for F6:* **R18 (NFR)** — specified in Section 5.3 (Security Requirements).

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements

[modified] R09 (C) [F2 | BG2]: Requests with very high priority must be fixed within 4 hours. (BG2, F2)

* Managerial turnaround metrics (`R16`, `R17`) and request status counts (`R19`, `R20`) shall be calculated accurately from recorded request creation and `"Fixed"` completion timestamps without manual recalculation.

### 5.2 Safety Requirements

* Any reported issue that poses a safety hazard to residents must be classified as Priority `4` (Very High) immediately without requiring further evaluation (`R08`) and fixed within 4 hours (`R09`).

* Assignment validation (`R12`) prevents unqualified personnel from being assigned to specialized repair types (e.g., electrical, plumbing).

### 5.3 Security Requirements

R04 (NFR) [F1 | Case Study Constraint]: Since the system stores personal data of the residents, the system should automatically encrypt stored personal information in the database running with least possible privilege. (Security related NFR, F1)

[new] R18 (NFR) [F6 | BG4]: The system shall allow only managerial users to view request reports. (BG4, F6)

* Role-based access control ensures residents only view their own requests, external contractors only view requests assigned to them, priority/assignment controls are restricted to caretakers and the Head of Caretaker, and request reports are accessible exclusively to managerial users (`R18`).

### 5.4 Software Quality Attributes

* **Usability:** Request submission, status views, and managerial reports must be clear and easy to navigate for international students, on-site caretakers, and housing management.

* **Reliability & Integrity:** Every submitted request receives a unique ID (`R01`) and follows strict state transitions (`R11.1` → `R11.2` → `R11.3`) so requests cannot be lost or skipped.

* **Maintainability:** Business rules (Section 5.5) are centralized in one place following PDRE (DRY) so policy adjustments (such as SLA hours or priority thresholds) do not require rewriting multiple requirements.

### 5.5 Business Rules

| Rule ID | Business Rule Description | Related Requirements | 
| ----- | ----- | ----- | 
| **BR-01** | **Priority Scale:** Priorities range from `1` (Low) to `4` (Very High). Only the Head of Caretaker and caretaker team may set priorities. | R05, R06, R07 | 
| **BR-02** | **Hazard Fast-Track:** Any issue posing a hazard to residents automatically receives Priority `4` (Very High) without further evaluation. | R08 | 
| **BR-03** | **Very High Priority SLA:** Priority `4` (Very High) requests must be fixed within 4 hours of their creation; managerial reports track the percentage meeting this 4-hour target. | R09, R17 | 
| **BR-04** | **Qualified Assignment:** A fix team member may only be assigned to a request if they are approved for that request's repair type; otherwise the assignment is rejected. | R10, R12 | 
| **BR-05** | **Strict Lifecycle Order:** Status transitions must follow `"Awaiting Fix Team Response"` → `"Undergoing Fix"` → `"Fixed"`. | R11.1, R11.2, R11.3 | 
| **BR-06** | **Managerial Report Access:** Only managerial users are permitted to view request performance and workload reports. | R16, R17, R18, R19, R20 | 

## 6. Other Requirements & Traceability Matrix

| Req ID | Change Status | Type | Feature | Case Study Traceability (BG / Constraint) | Requirement Summary | Prototype Traceability (`M2/prototype/index.html`) | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **R01** | Unchanged | FR | F1 | BG1 (No request gets lost) | Unique ID per maintenance request | Resident Portal (`#card-submit-request`) — auto-generates unique `FMR-XXXX` ID on submission | 
| **R02** | Unchanged | FR | F1 | BG1 (Room & Shared Area reporting) | Required location, resident contact, entry permission / broken facility # (R02.1, R02.2) | Resident Portal (`#card-submit-request`) — Location Type toggle (`Resident's Room (R02.1)` vs. `Shared Facility (R02.2)`) | 
| **R03** | Unchanged | FR | F1 | BG1 (Reporting a problem) | Required problem report/overview | Resident Portal (`#card-submit-request`) — mandatory Problem Report / Overview (`#req-description`) | 
| **R04** | Unchanged | NFR | F1 | Known Constraint (Personal data) | Automatic DB encryption of resident personal data & least privilege | Security Vault tab (`#view-security`) — simulated AES-256-GCM ciphertext storage & role-based PII masking | 
| **R05** | Unchanged | FR | F2 | BG2 (Urgent problems fixed faster) | Caretaker team & Head of Caretaker decide priority | Caretaker & Head of Caretaker tab (`#card-caretaker-queue`) → **Set Priority (F2)** (`#priority-modal`) | 
| **R06** | Unchanged | FR | F2 | BG2 (Urgency scale) | Priority ordered 1 (Low) to 4 (Very High) | Priority Evaluation Modal (`#priority-modal`) — priority selector `1` (Low) to `4` (Very High) | 
| **R07** | Unchanged | FR | F2 | BG2 (Priority overview) | Automatic sort from highest (4) to lowest (1) | Caretaker Queue (`#card-caretaker-queue`) — automatic descending priority sort (`4 → 1`) | 
| **R08** | Unchanged | FR | F2 | BG2 (Urgency evaluation & hazards) | Evaluate by report, duplicate count, and immediate Priority 4 for hazards | Priority Evaluation Modal (`#priority-modal`) — duplicate count & **Poses a Safety Hazard** instant P4 lock | 
| **R09** | `[modified]` | C | F2 | BG2 (Response time target) | Very High priority requests must be fixed within 4 hours | Priority Evaluation Modal (`#priority-modal`) & Caretaker Queue — `≤ 4h SLA` target indicator on P4 requests | 
| **R10** | Unchanged | FR | F4 | BG1 (Assigning work) | Assign requests to caretakers or external contractors inside FixMyRoom | Assignment Modal (`#assign-modal`) & Fix Team / Contractors tab (`#view-fixteam`) — assigned request queue per team member | 
| **R11** | Unchanged | FR | F3 | BG3 (Residents know status) | 3-state lifecycle: `Awaiting Fix Team Response` → `Undergoing Fix` → `Fixed` (R11.1–R11.3) | Resident Portal (`#card-resident-list`) 3-state stepper & Fix Team tab (`#view-fixteam`) **Approve & Start Fix** / **Confirm Completion** buttons | 
| **R12** | `[modified]` | FR | F4 | BG2 (Qualified assignment) | Reject assignment when fix team member is not approved for the request's repair type | Assignment Modal (`#assign-modal`) — repair-type approval check rejecting unapproved fix team assignments (`#assign-r12-block`) | 
| **R13** | `[modified]` | FR | F4 | BG1 (No request gets lost / handoff) | In-app notification to assigned fix team with ID, building/room, priority, description | Assignment Modal (`#assign-modal`) → Alerts / Notification Drawer (`#notif-modal`) with full request details | 
| **R14** | `[deleted]` | FR | F5 | BG2, BG4 (Deleted in Version 2.0) | Priority 4 not Fixed within 4h → notify Head of Caretaker & mark red `"Overdue"` | *Deleted in Version 2.0 (removed from `M2/prototype/index.html`; replaced by F6 / R16–R20)* | 
| **R15** | `[deleted]` | FR | F5 | BG4 (Deleted in Version 2.0) | Display elapsed time (hours & minutes) for unfixed requests to caretakers & residents | *Deleted in Version 2.0 (removed from `M2/prototype/index.html`; replaced by F6 / R16–R20)* | 
| **R16** | `[new]` | FR | F6 | BG4 (Measure handling speed) | Show managerial users average creation-to-`"Fixed"` time per priority level | Management Reports tab (`#view-management` → `#card-r16-avg`) — Average Time to `"Fixed"` by Priority Level | 
| **R17** | `[new]` | FR | F6 | BG4 (Measure handling speed) | Show managerial users % of Priority 4 requests `"Fixed"` within 4 hours of creation | Management Reports tab (`#view-management` → `#card-r17-p4sla`) — Priority 4 Fixed Within 4 Hours KPI card | 
| **R18** | `[new]` | NFR | F6 | BG4 (Report access control) | Allow only managerial users to view request reports | Management Reports tab (`#view-management` → `#card-mgmt-role-bar`, `#mgmt-role-select`, `#mgmt-access-denied`) — restricted to Managerial roles | 
| **R19** | `[new]` | FR | F6 | BG4 (Measure handling speed) | Show managerial users total count of requests that reached `"Fixed"` status | Management Reports tab (`#view-management` → `#card-r19-fixed`) — Total Requests Reached `"Fixed"` Status counter | 
| **R20** | `[new]` | FR | F6 | BG4 (Measure handling speed) | Show managerial users current count of unfixed requests per priority level | Management Reports tab (`#view-management` → `#card-r20-unfixed`) — Current Unfixed Requests by Priority Level | 

## Appendix A: Glossary

| Term | Definition | 
| ------ | ------ | 
| **BG** | Business Goal defined in the CampusLiving Berlin FixMyRoom case study (`BG1`–`BG4`). | 
| **C** | Constraint — a restriction on the design, schedule, or operational boundaries of the system. | 
| **Fix Team** | Internal caretakers or external contractors registered in FixMyRoom who execute repairs. | 
| **FR** | Functional Requirement — a specific behavior or capability the system must perform. | 
| **Managerial User** | Authorized CampusLiving Berlin management personnel (e.g., Head of Housing Operations, Management Board members) permitted to view request reports (`R18`). | 
| **NFR** | Non-Functional Requirement — a quality attribute such as security, performance, or usability. | 
| **PDRE** | Principle-Driven Requirements Engineering (applying SOLID, KISS, DRY, and YAGNI to requirements). | 
| **Resident** | A student living in one of CampusLiving Berlin's three residence buildings. | 
| **SRS** | Software Requirements Specification. | 

## Appendix B: Analysis Models

### Request Status State Machine (R11)

```
[Request Created & Assigned (R01, R10)]
                 |
                 v  (R11.1)
   "Awaiting Fix Team Response"
                 |
                 v  (R11.2: Fix team approves starting the fix)
          "Undergoing Fix"
                 |
                 v  (R11.3: Fix team confirms completion of the fix)
              "Fixed"

```

### PDRE Compliance Summary

* **Single Responsibility (S):** Each active requirement (`R01`–`R13`, `R16`–`R20`) maps to one specific feature (`F1`–`F4`, `F6`) and addresses a distinct operational or reporting need.

* **Open/Closed (O):** Repair types (`R12`), priority evaluation criteria (`R08`), and managerial report metrics (`R16`–`R20`) can be extended without rewriting core request creation or lifecycle requirements.

* **Interface Segregation (I):** Residents, Caretakers/Head Caretaker, External Contractors, and Managerial Users each have tailored views and permissions (Sections 2.3, 3.1, and 5.3).

* **Dependency Inversion (D):** Notifications (`R13`) and storage security (`R04`) reference abstract interfaces (Sections 3.3 and 3.4) rather than hardcoded vendors or database products.

* **KISS / DRY / YAGNI:** Core policies are centralized in Section 5.5 Business Rules, requirements use clear testable conditions (4-hour SLA, 3 exact states, role-restricted reports), and out-of-scope items (rent, room allocation, spare parts, invoicing) are excluded.

## Appendix C: To Be Determined List

| TBD ID | Section | Description | 
| ----- | ----- | ----- | 
| **TBD-01** | 2.4 / 3.1 | Final list of supported interface languages for international student residents. | 
| **TBD-02** | 2.7 / 5.3 | Exact authentication / login mechanism across resident, caretaker, contractor, and managerial roles (e.g., university SSO vs. CampusLiving credentials). | 
| **TBD-03** | 2.7 | Official building codes, room number format, and shared-facility numbering scheme across the three buildings. | 

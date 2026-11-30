# Software Requirements Specification

**for**

## FixMyRoom — Maintenance Requests for Student Housing

**Version 1.0**

**Prepared by (Team: Re project MAT):**
- Abdallah Ahmed Mohamed (`16004141` — `abdallaahmadd`) — Team Leader
- Mohamed Abdelmohaymen (`16008868` — `Abdel-mohymen`)
- Takiee-allah Tarek Elghabaty (`16001345` — `TakieeAllah`)
- Ali Wael Hamed (`10003002` — `alihamed64`)
- Mohamed Mahmoud (`16008438` — `mxdo112`)

**Organization:** CampusLiving Berlin (German International University — INCS508 Requirements Engineering, Winter 2026)

**Date Created:** November 30, 2026

---

## Table of Contents

- Revision History
- 1. Introduction
  - 1.1 Purpose
  - 1.2 Document Conventions
  - 1.3 Intended Audience and Reading Suggestions
  - 1.4 Product Scope
  - 1.5 References
- 2. Overall Description
  - 2.1 Product Perspective
  - 2.2 Product Functions
  - 2.3 User Classes and Characteristics
  - 2.4 Operating Environment
  - 2.5 Design and Implementation Constraints
  - 2.6 User Documentation
  - 2.7 Assumptions and Dependencies
- 3. External Interface Requirements
  - 3.1 User Interfaces
  - 3.2 Hardware Interfaces
  - 3.3 Software Interfaces
  - 3.4 Communication Interfaces
- 4. System Features
  - 4.1 F1 — Residents can add new maintenance requests
  - 4.2 F2 — Associating request priority to each request in the system
  - 4.3 F3 — Residents can view the current status of their requests
  - 4.4 F4 — Each request is assigned to the relevant maintenance team
  - 4.5 F5 — System keeps track of how long requests take from first creation of request until it closes
- 5. Other Nonfunctional Requirements
  - 5.1 Performance Requirements
  - 5.2 Safety Requirements
  - 5.3 Security Requirements
  - 5.4 Software Quality Attributes
  - 5.5 Business Rules
- 6. Other Requirements & Traceability Matrix
- Appendix A: Glossary
- Appendix B: Analysis Models
- Appendix C: To Be Determined List

---

## Revision History

| Name (GitHub) | Date | Reason For Changes | Version |
| :--- | :--- | :--- | :--- |
| Mohamed Mahmoud (`mxdo112`) | 2026-11-30 | Initial SRS structure, Introduction, Overall Description, and F1 requirements (R01–R04) | 1.0 |
| Ali Wael Hamed (`alihamed64`) | 2026-11-30 | Added F2 priority evaluation & urgency requirements (R05–R09) | 1.0 |
| Abdallah Ahmed Mohamed (`abdallaahmadd`) | 2026-11-30 | Added F3 status lifecycle requirements (R11, R11.1–R11.3) and External Interfaces | 1.0 |
| Mohamed Abdelmohaymen (`Abdel-mohymen`) | 2026-11-30 | Added F4 team assignment & notification requirements (R10, R12, R13) and Prototype Traceability | 1.0 |
| Takiee-allah Tarek Elghabaty (`TakieeAllah`) | 2026-11-30 | Added F5 elapsed-time tracking & overdue alerts (R14, R15), NFRs, Business Rules, and Appendices | 1.0 |

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the requirements for **FixMyRoom (Version 1.0)**, a maintenance request reporting, assignment, and tracking system for **CampusLiving Berlin**. This document covers the first-iteration scope consisting of five system features (**F1–F5**) and fifteen requirements (**R01–R15**) structured in accordance with the IEEE Std 830-1998 template and the Principle-Driven Requirements Engineering (PDRE) methodology.

### 1.2 Document Conventions

- **Feature IDs:** System features are numbered `F1` through `F5`.
- **Requirement IDs:** All requirements are uniquely numbered `R01` through `R15` (with sub-requirements `R02.1`, `R02.2`, `R11.1`, `R11.2`, and `R11.3` refining their parent requirement).
- **Requirement Classifications:**
  - `FR` — Functional Requirement
  - `NFR` — Non-Functional Requirement
  - `C` — Constraint
- **Traceability Tags:** Each requirement is assigned to exactly one feature (`F1`–`F5`) and traced to the CampusLiving Berlin case study business goals (`BG1`–`BG4`) and the corresponding interactive controls in `M1/prototype/index.html`.
- **Priority Scale (System Requests):** Request priorities run from `1` (Low) to `4` (Very High), where `4` is the highest urgency.
- **PDRE Alignment:** Each requirement targets a single responsibility (S), avoids duplicating rules across sections (DRY) by referencing Section 5.5 Business Rules, avoids vendor lock-in (D), and stays strictly within MVP scope (YAGNI).

### 1.3 Intended Audience and Reading Suggestions

- **Developers & Prototype Builders:** Focus on Sections 2, 3, 4, and 5 to implement all five features (F1–F5), data validation rules, status transitions, and security/timing constraints.
- **Testers / QA:** Focus on Section 4 (Stimulus/Response Sequences and R01–R15) and Section 6 (Traceability Matrix) to verify every requirement and edge case against `M1/prototype/index.html`.
- **Project Client & Management (Ms. Sabine Kraus, CampusLiving Management Board):** Focus on Section 1.4 (Product Scope), Section 2.2 (Product Functions), and Section 6 (Traceability Matrix) to confirm alignment with business goals.
- **Caretakers, Head Caretaker (Mr. Dariusz Nowak), External Contractors, and Residents' Council (Mr. Kofi Mensah):** Focus on Section 2.3 (User Classes) and Section 4 (System Features) to validate day-to-day workflows.

### 1.4 Product Scope

CampusLiving Berlin is a non-profit student housing provider operating three residence buildings with several hundred furnished rooms, shared kitchens, and laundry rooms for local and international university students. Currently, residents submit maintenance issues by email to the housing office or via paper forms at the caretakers' office, causing lost or duplicated requests, no visibility for residents, no priority overview for caretakers, and no turnaround tracking for management.

**FixMyRoom** replaces this manual workflow with a unified digital system for submitting, prioritizing, assigning, and tracking maintenance requests.

**Business Goals (from Case Study):**
- **BG1:** No maintenance request gets lost.
- **BG2:** Urgent problems are fixed faster than today.
- **BG3:** Residents always know the status of their request.
- **BG4:** Management can measure how quickly requests are handled.

**In Scope:**
- Reporting a problem (in private rooms or shared facilities).
- Prioritizing, assigning, and scheduling maintenance work.
- Tracking request status across its lifecycle.
- Closing completed requests.
- Tracking elapsed time and overdue alerts to support management oversight.

**Out of Scope (Version 1.0):**
- Rent payments.
- Room allocation.
- Purchasing of spare parts.
- Contractor invoicing.

### 1.5 References

1. *Requirements Engineering – Case Study: FixMyRoom (Maintenance Requests for Student Housing)*, INCS508, German International University, Winter 2026.
2. *IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications* (Course SRS Template, Week 7).
3. *Lecture 8: Principle-Driven Requirements Engineering (PDRE)*, Dr. John Zaki, INCS508, German International University, Winter 2026.
4. *Requirements Engineering Project – Milestone 1 Specification*, INCS508, German International University, Winter 2026.

---

## 2. Overall Description

### 2.1 Product Perspective

FixMyRoom is a new, self-contained software system replacing CampusLiving Berlin's existing email-based and paper-form maintenance reporting process. It serves as the central operational hub connecting residents, the caretaker team (including the Head Caretaker), external contractors, and housing operations management.

### 2.2 Product Functions

FixMyRoom delivers the following five core features:

- **F1:** "Residents can add new maintenance requests."
- **F2:** "Associating request priority to each request in the system."
- **F3:** "Residents can view the current status of their requests."
- **F4:** "Each request is assigned to the relevant maintenance team."
- **F5:** "System keeps track of how long requests take from first creation of request until it closes."

### 2.3 User Classes and Characteristics

| User Class / Stakeholder | Role in FixMyRoom | Characteristics & Access Level |
| :--- | :--- | :--- |
| **Residents** | Submit maintenance requests for their room or shared areas and view the current status and elapsed time of their own requests. | University students across three residence buildings, many international; varying technical backgrounds; restricted to creating and viewing their own requests. |
| **Head Caretaker (Mr. Dariusz Nowak)** | Evaluates and assigns request priorities, assigns requests to caretakers or external contractors, oversees all requests, and receives overdue alerts for Priority 4 requests. | Operational lead of the maintenance team; full operational visibility over request queues, assignments, and overdue escalations. |
| **Caretakers** | Review incoming requests, assist in priority evaluation, assign requests to approved fixing teams, and perform in-house repairs. | Small team working inside residence buildings, including basements and plant rooms; need clear priority ordering and mobile-friendly access. |
| **External Contractors** | View maintenance requests assigned to them by caretakers and update request statuses as work starts and finishes. | Plumbers, electricians, and other licensed trades registered in FixMyRoom with specific approved repair types; restricted to requests assigned to them. |
| **Head of Housing Operations (Ms. Sabine Kraus)** | Project client and budget owner; reviews turnaround performance and system effectiveness. | Management stakeholder focused on accountability and response-time metrics. |
| **Housing Office (Ms. Hanna Vogel)** | Handles tenancy contracts, complaints, and costs. | Secondary stakeholder; benefits from fewer lost requests and resident complaints. |
| **CampusLiving Management Board** | Receives performance reports and approves budgets. | Executive stakeholder; relies on measurable handling times (BG4). |
| **Residents' Council Chair (Mr. Kofi Mensah)** | Represents residents' interests, privacy, and room-entry concerns. | Advisory stakeholder validating resident usability and room-entry permission rules. |

### 2.4 Operating Environment

- **Client Environment:** Web-based application accessible from modern desktop and mobile browsers used by residents, caretakers (working on-site across buildings, basements, and plant rooms), and external contractors.
- **Server & Database Environment:** Application backend connected to a database configured with encryption at rest for resident personal data and least-privilege database access (R04).
- **Connectivity Note:** Caretakers operate in basements and plant rooms where signal strength may vary; interface flows should remain lightweight.

### 2.5 Design and Implementation Constraints

- **C1 — Very High Urgency Turnaround (R09):** Requests with very high urgency must be fixed between 1-4 hours (BG2, F2).
- **C2 — Data Privacy & Security (R04):** The system stores personal data about residents (names, phone numbers, room numbers, room-entry permissions) and must automatically encrypt stored personal information in the database running with the least possible privilege.
- **C3 — Physical Work Environment:** Caretakers work inside residence buildings, including basements and plant rooms.
- **C4 — Budget Constraint:** The project budget is limited and subject to approval by the CampusLiving Management Board.

### 2.6 User Documentation

- Quick-start guide for residents on submitting room vs. shared-facility requests and checking status.
- Operational guide for caretakers and external contractors covering priority evaluation, repair-type assignment checks, and status updates.
- Prototype run and demonstration walkthrough included in `README.md` and `M1/prototype/README.md`.

### 2.7 Assumptions and Dependencies

- All three residence buildings and their rooms/shared facilities have standardized building numbers, room numbers, and facility numbers.
- External contractors are onboarded into FixMyRoom with verified repair-type approvals (e.g., plumbing, electrical) maintained by housing operations or the Head Caretaker.
- Users have access to a web-capable device (smartphone, tablet, or computer) to access FixMyRoom.
- Open case-study details listed in Appendix C (exact authentication provider, supported languages, and official building numbering scheme) will be finalized in subsequent milestones.

---

## 3. External Interface Requirements

### 3.1 User Interfaces

- **Resident Portal:** Request submission form distinguishing private-room requests (building, room number, resident name, phone number, room-entry permission, problem overview) from shared-facility requests (building number, shared room, resident name, phone number, broken facility number, problem overview), plus a personal request status list displaying the 3-step lifecycle stepper and live elapsed time in hours and minutes.
- **Caretaker & Head of Caretaker Dashboard:** Priority-sorted request queue (ordered `4` Very High down to `1` Low) displaying request ID, location, problem overview, priority level, assigned fix team, status, elapsed time (hours and minutes), red `"Overdue"` highlight for Priority 4 requests exceeding 4 hours, repair-type approval validation feedback during assignment, and in-app overdue notifications for the Head of Caretaker.
- **Fix Team / External Contractor Workspace:** Assigned-requests queue displaying assigned request details, in-app assignment notifications (request ID, building and room number, priority level, problem description), and action controls to approve starting work (`Undergoing Fix`) and confirm completion (`Fixed`).

### 3.2 Hardware Interfaces

No specialized hardware interfaces are required. The system interacts with standard client devices (smartphones, tablets, and desktop/laptop computers) via a web browser.

### 3.3 Software Interfaces

- **Database Management System:** Stores maintenance requests, user accounts, repair-type approvals, status history, and timestamps. Resident personal data is encrypted at rest and accessed using a least-privilege database role (R04).
- **System Clock / Timer Service:** Provides accurate creation timestamps to calculate elapsed time in hours and minutes (R15) and trigger the 4-hour overdue threshold for Priority 4 requests (R14).

### 3.4 Communications Interfaces

- **Client–Server Communication:** Standard HTTPS protocol between client browsers and the FixMyRoom backend to protect personal resident data in transit.
- **In-App Notification Channel:** Internal notification service delivering real-time in-app alerts to assigned fix team members upon assignment (R13) and to the Head of Caretaker when a Priority 4 request becomes overdue (R14).

---

## 4. System Features

### 4.1 F1 — Residents can add new maintenance requests

#### 4.1.1 Description and Priority

**Feature Statement:** `"Residents can add new maintenance requests."`  
**Priority:** High (Core MVP feature addressing BG1: *No maintenance request gets lost*).  
Allows residents to digitally log maintenance issues for either their private room or a shared area/facility with complete location, contact, and problem details, while ensuring every request receives a unique ID and resident personal data is securely stored.

#### 4.1.2 Stimulus/Response Sequences

1. **Stimulus:** Resident opens the "New Maintenance Request" form and selects request location type (Resident's Room or Shared Facility).  
   **Response:** System displays the required fields for the selected type (R02.1 for resident's room; R02.2 for shared room/facility) along with the problem overview field (R03).
2. **Stimulus:** Resident fills in all required information and submits the request.  
   **Response:** System validates required fields, generates a unique request ID (R01), encrypts and stores the resident's personal data with least-privilege database access (R04), records the creation timestamp, and confirms submission.
3. **Stimulus:** Resident attempts to submit a request with missing required fields.  
   **Response:** System blocks submission and highlights the missing required fields.

#### 4.1.3 Functional Requirements (and Associated Feature Requirements)

- **R01 (FR) [F1 | BG1]:** Each maintenance request is associated with a unique ID. (BG1, F1)
- **R02 (FR) [F1 | BG1]:** Residents' request entries must include necessary information to accurately identify and reach the source of the problem. (BG1, F1)
  - **R02.1 (FR) [F1 | BG1]:** Requests in a resident's room must include building & room numbers, name of resident, phone number of resident, and permission info about entering the resident's room.
  - **R02.2 (FR) [F1 | BG1]:** Requests about a shared room/facility must include building number, shared room, name of resident, phone number of resident and broken facility number.
- **R03 (FR) [F1 | BG1]:** Each resident's request must include a report/overview of the problem that needs to be fixed. (BG1, F1)
- *Associated Non-Functional Requirement for F1:* **R04 (NFR)** — specified in Section 5.3 (Security Requirements).

---

### 4.2 F2 — Associating request priority to each request in the system

#### 4.2.1 Description and Priority

**Feature Statement:** `"Associating request priority to each request in the system."`  
**Priority:** High (Core MVP feature addressing BG2: *Urgent problems are fixed faster than today*).  
Enables the Head of Caretaker and the caretaker team to evaluate and assign a standardized priority level (1 to 4) to each request so the system automatically surfaces the most urgent and hazardous issues first.

#### 4.2.2 Stimulus/Response Sequences

1. **Stimulus:** Head of Caretaker or a caretaker reviews an incoming request's problem report, checks duplicate reports for the same issue, and assesses whether the issue poses a safety hazard.  
   **Response:** System allows the caretaker team to assign a priority from `1` (Low) to `4` (Very High) (R05, R06, R08). If the issue poses a hazard, it is immediately assigned Priority `4` (Very High) without further evaluation (R08).
2. **Stimulus:** A priority level is saved or updated on a request.  
   **Response:** System automatically re-sorts the request list in descending order from highest (`4`) to lowest (`1`) priority (R07).

#### 4.2.3 Functional Requirements (and Associated Constraints)

- **R05 (FR) [F2 | BG2]:** Request priorities are decided by Head of Caretaker and his team of caretakers. (BG2, F2)
- **R06 (FR) [F2 | BG2]:** Request priorities are ordered from 1 (low) to 4 (Very High). (BG2, F2)
- **R07 (FR) [F2 | BG2]:** The system automatically sorts requests by order of highest (4) to lowest (1) priority. (BG2, F2)
- **R08 (FR) [F2 | BG2]:** Request priorities are evaluated by caretaker team according to residents' reports, number of reports for the same issue by different residents, and whether the issue poses a hazard for residents, in which case would get a Very High priority without the need for further evaluation. (BG2, F2)
- *Associated Constraint for F2:* **R09 (C)** — specified in Section 5.1 (Performance Requirements) and Section 2.5 (Design and Implementation Constraints).

---

### 4.3 F3 — Residents can view the current status of their requests

#### 4.3.1 Description and Priority

**Feature Statement:** `"Residents can view the current status of their requests."`  
**Priority:** High (Core MVP feature addressing BG3: *Residents always know the status of their request*).  
Defines a clear three-state lifecycle for every maintenance request and updates the status automatically as the assigned fix team accepts and completes work, ensuring residents always see accurate progress.

#### 4.3.2 Stimulus/Response Sequences

1. **Stimulus:** Caretaker assigns a maintenance request to a fix team.  
   **Response:** System sets the request status to `"Awaiting Fix Team Response"` (R11.1).
2. **Stimulus:** Assigned fix team approves starting the fix while the request status is `"Awaiting Fix Team Response"`.  
   **Response:** System transitions the request status to `"Undergoing Fix"` (R11.2).
3. **Stimulus:** Assigned fix team confirms completion of the fix while the request status is `"Undergoing Fix"`.  
   **Response:** System transitions the request status to `"Fixed"` (R11.3).
4. **Stimulus:** Resident opens their "My Maintenance Requests" view.  
   **Response:** System displays each of the resident's submitted requests along with its current status state (`"Awaiting Fix Team Response"`, `"Undergoing Fix"`, or `"Fixed"`).

#### 4.3.3 Functional Requirements

- **R11 (FR) [F3 | BG3]:** Maintenance requests' lifecycle includes three status states. (BG3, F3)
  - **R11.1 ("Awaiting Fix Team Response"):** when a maintenance request is assigned to a fix team, the system shall set the request status to "Awaiting Fix Team Response"
  - **R11.2 ("Undergoing Fix"):** When the assigned fix team approves starting the fix and the request status is "Awaiting Fix Team Response", the system shall set the request status to "Undergoing Fix"
  - **R11.3 ("Fixed"):** When the assigned fix team confirms completion of the fix and the request status is "Undergoing Fix", the system shall set the request status to "Fixed". (BG3, F3)

---

### 4.4 F4 — Each request is assigned to the relevant maintenance team

#### 4.4.1 Description and Priority

**Feature Statement:** `"Each request is assigned to the relevant maintenance team."`  
**Priority:** High (Core MVP feature addressing BG1 and BG2).  
Allows caretakers to assign requests to either internal caretakers or external contractors within FixMyRoom, enforces repair-type approval checks before assignment, and notifies the assigned fix team member immediately with full job details.

#### 4.4.2 Stimulus/Response Sequences

1. **Stimulus:** Caretaker selects a request and chooses a fix team member (caretaker or external contractor) to assign it to.  
   **Response:** System checks whether the selected fix team member is approved for the request's repair type (e.g., plumbing, electrical) (R12).
2. **Stimulus (Invalid Assignment):** Selected fix team member is **not** approved for that repair type.  
   **Response:** System blocks the assignment and displays a list of fix team members who are approved for that repair type (R12).
3. **Stimulus (Valid Assignment):** Selected fix team member **is** approved for that repair type.  
   **Response:** System assigns the request to the fix team member so it appears in their FixMyRoom view (R10), sets status to `"Awaiting Fix Team Response"` (R11.1), and sends an in-app notification containing the request's ID, building and room number, priority level, and the resident's problem description (R13).

#### 4.4.3 Functional Requirements

- **R10 (FR) [F4 | BG1]:** Caretaker team reviewing requests assign each request on the system to the corresponding fixing team, whether other caretakers or external contractors, who are also a part of the FixMyRoom system and can view requests assigned to them by caretakers. (BG1, F4)
- **R12 (FR) [F4 | BG2]:** When a caretaker assigns a maintenance request to a fix team member, the system shall check that the fix team member is approved for that request's repair type (e.g. plumbing, electrical). If they are not approved, the system shall block the assignment and show a list of fix team members who are approved for that repair type. (BG2, F4)
- **R13 (FR) [F4 | BG2]:** When a caretaker assigns a maintenance request to a fix team member, the system shall send that fix team member an in-app notification containing the request's ID, building and room number, priority level, and the resident's problem description. (BG2, F4)

----

### 4.5 F5 — System keeps track of how long requests take from first creation of request until it closes

#### 4.5.1 Description and Priority

**Feature Statement:** `"System keeps track of how long requests take from first creation of request until it closes."`  
**Priority:** High (Core MVP feature addressing BG2 and BG4: *Management can measure how quickly requests are handled*).  
Tracks elapsed time from request creation until closure (`"Fixed"`), displays live elapsed duration in hours and minutes to both caretakers and residents, and alerts the Head of Caretaker if a Priority 4 request exceeds the 4-hour target.

#### 4.5.2 Stimulus/Response Sequences

1. **Stimulus:** A maintenance request is created and its status is not `"Fixed"`.  
   **Response:** System continuously calculates and displays the elapsed time since creation, formatted in hours and minutes, on both the caretakers' request list and the resident's view of their own requests (R15).
2. **Stimulus:** A maintenance request with Priority `4` (Very High) remains in a status other than `"Fixed"` for more than 4 hours since creation.  
   **Response:** System sends an in-app notification to the Head of Caretaker and visually marks the request as `"Overdue"` in red on the request list (R14).
3. **Stimulus:** Assigned fix team confirms completion and status changes to `"Fixed"`.  
   **Response:** Elapsed-time tracking stops and final resolution time is recorded.

#### 4.5.3 Functional Requirements

- **R14 (FR) [F5 | BG2, BG4]:** When a maintenance request with priority 4 (Very High) has not reached the status "Fixed" within 4 hours of its creation, the system shall send an in-app notification to the Head of Caretaker and mark the request as "Overdue" in red on the request list. (BG2, BG4, F5)
- **R15 (FR) [F5 | BG4]:** For each maintenance request whose status is not "Fixed", the system shall display the time elapsed since the request was created, in hours and minutes, on the caretakers' request list and on the resident's view of their own requests. (BG4, F5)

---

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements

- **R09 (C) [F2 | BG2]:** Requests with very high urgency must be fixed between 1-4 hours (BG2, F2)
- Elapsed-time indicators (R15) and overdue escalations (R14) shall update accurately relative to the request creation timestamp without manual recalculation.

### 5.2 Safety Requirements

- Any reported issue that poses a safety hazard to residents must be classified as Priority `4` (Very High) immediately without requiring further evaluation (R08) and escalated if unresolved within 4 hours (R14).
- Assignment validation (R12) prevents unqualified personnel from being assigned to specialized repair types (e.g., electrical, plumbing).

### 5.3 Security Requirements

- **R04 (NFR) [F1 | Case Study Constraint]:** Since the system stores personal data of the residents, the system should automatically encrypt stored personal information in the database running with least possible privilege. (Security related NFR, F1)
- Role-based access control ensures residents only view their own requests, external contractors only view requests assigned to them, and priority/assignment controls are restricted to caretakers and the Head of Caretaker.

### 5.4 Software Quality Attributes

- **Usability:** Request submission and status views must be clear and easy to navigate for international students and on-site caretakers.
- **Reliability & Integrity:** Every submitted request receives a unique ID (R01) and follows strict state transitions (R11.1 → R11.2 → R11.3) so requests cannot be lost or skipped.
- **Maintainability:** Business rules (Section 5.5) are centralized in one place following PDRE (DRY) so policy adjustments (such as SLA hours or priority thresholds) do not require rewriting multiple requirements.

### 5.5 Business Rules

| Rule ID | Business Rule Description | Related Requirements |
| :--- | :--- | :--- |
| **BR-01** | **Priority Scale:** Priorities range from `1` (Low) to `4` (Very High). Only the Head of Caretaker and caretaker team may set priorities. | R05, R06, R07 |
| **BR-02** | **Hazard Fast-Track:** Any issue posing a hazard to residents automatically receives Priority `4` (Very High) without further evaluation. | R08 |
| **BR-03** | **Very High Urgency SLA:** Priority `4` (Very High) requests must be resolved within 1–4 hours; exceeding 4 hours triggers an `"Overdue"` flag and Head of Caretaker notification. | R09, R14 |
| **BR-04** | **Qualified Assignment:** A fix team member may only be assigned to a request if they are approved for that request's repair type. | R10, R12 |
| **BR-05** | **Strict Lifecycle Order:** Status transitions must follow `"Awaiting Fix Team Response"` → `"Undergoing Fix"` → `"Fixed"`. | R11.1, R11.2, R11.3 |

---

## 6. Other Requirements & Traceability Matrix

| Req ID | Type | Feature | Case Study Traceability (BG / Constraint) | Requirement Summary | Prototype Traceability (`M1/prototype/index.html`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R01** | FR | F1 | BG1 (No request gets lost) | Unique ID per maintenance request | Resident Portal (`#card-submit-request`) — auto-generates unique `FMR-XXXX` ID on submission |

| **R02** | FR | F1 | BG1 (Room & Shared Area reporting) | Required location, resident contact, entry permission / broken facility # (R02.1, R02.2) | Resident Portal (`#card-submit-request`) — Location Type toggle (`Resident's Room (R02.1)` vs. `Shared Facility (R02.2)`) |
| **R03** | FR | F1 | BG1 (Reporting a problem) | Required problem report/overview | Resident Portal (`#card-submit-request`) — mandatory Problem Report / Overview (`#req-description`) |

| **R04** | NFR | F1 | Known Constraint (Personal data) | Automatic DB encryption of resident personal data & least privilege | Security Vault tab (`#view-security`) — simulated AES-256-GCM ciphertext storage & role-based PII masking |
| **R05** | FR | F2 | BG2 (Urgent problems fixed faster) | Caretaker team & Head of Caretaker decide priority | Caretaker & Head of Caretaker tab (`#card-caretaker-queue`) → **Set Priority (F2)** (`#priority-modal`) |

| **R06** | FR | F2 | BG2 (Urgency scale) | Priority ordered 1 (Low) to 4 (Very High) | Priority Evaluation Modal (`#priority-modal`) — priority selector `1` (Low) to `4` (Very High) |
| **R07** | FR | F2 | BG2 (Priority overview) | Automatic sort from highest (4) to lowest (1) | Caretaker Queue (`#card-caretaker-queue`) — automatic descending priority sort (`4 → 1`) |

| **R08** | FR | F2 | BG2 (Urgency evaluation & hazards) | Evaluate by report, duplicate count, and immediate Priority 4 for hazards | Priority Evaluation Modal (`#priority-modal`) — duplicate count & **Poses a Safety Hazard** instant P4 lock |
| **R09** | C | F2 | BG2 (Response time target) | Very High urgency requests fixed within 1–4 hours | Priority Evaluation Modal (`#priority-modal`) & Caretaker Queue — `1–4h SLA` target indicator on P4 requests |

| **R10** | FR | F4 | BG1 (Assigning work) | Assign requests to caretakers or external contractors inside FixMyRoom | Assignment Modal & Fix Team / Contractors tab (`#view-fixteam`) — assigned request queue per team member |
| **R11** | FR | F3 | BG3 (Residents know status) | 3-state lifecycle: `Awaiting Fix Team Response` → `Undergoing Fix` → `Fixed` (R11.1–R11.3) | Resident Portal (`#card-resident-list`) 3-state stepper & Fix Team tab (`#view-fixteam`) **Approve & Start Fix** / **Confirm Completion** buttons |

| **R12** | FR | F4 | BG2 (Qualified assignment) | Check repair-type approval; block unapproved member & list approved members | Assignment Modal — repair-type approval check blocking unapproved members and displaying approved alternatives |
| **R13** | FR | F4 | BG2 (Contractor handoff) | In-app notification to assigned fix team with ID, building/room, priority, description | Assignment Modal → Notification Drawer (`Fix Team (R13)` filter) with full request details |

| **R14** | FR | F5 | BG2, BG4 (Overdue escalation) | Priority 4 not Fixed within 4h → notify Head of Caretaker & mark red `"Overdue"` | Caretaker Queue (`#card-caretaker-queue`), Clock Simulator (`+4h`), & Notification Drawer (`Head of Caretaker (R14)` filter) |
| **R15** | FR | F5 | BG4 (Measure handling speed) | Display elapsed time (hours & minutes) for unfixed requests to caretakers & residents | Caretaker Queue (`#card-caretaker-queue`) & Resident Portal (`#card-resident-list`) — live `Xh Ym` elapsed-time badge |

---

## Appendix A: Glossary

| Term | Definition |
| :--- | :--- |
| **BG** | Business Goal defined in the CampusLiving Berlin FixMyRoom case study (`BG1`–`BG4`). |
| **C** | Constraint — a restriction on the design, schedule, or operational boundaries of the system. |
| **Fix Team** | Internal caretakers or external contractors registered in FixMyRoom who execute repairs. |
| **FR** | Functional Requirement — a specific behavior or capability the system must perform. |
| **NFR** | Non-Functional Requirement — a quality attribute such as security, performance, or usability. |
| **PDRE** | Principle-Driven Requirements Engineering (applying SOLID, KISS, DRY, and YAGNI to requirements). |
| **Resident** | A student living in one of CampusLiving Berlin's three residence buildings. |
| **SRS** | Software Requirements Specification. |

---

## Appendix B: Analysis Models

### Request Status State Machine (R11)

```text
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

- **Single Responsibility (S):** Each requirement (`R01`–`R15`) maps to one specific feature (`F1`–`F5`) and addresses a distinct operational need.
- **Open/Closed (O):** Repair types (R12) and priority evaluation criteria (R08) can be extended without rewriting core request creation or lifecycle requirements.
- **Interface Segregation (I):** Residents, Caretakers/Head Caretaker, and External Contractors each have tailored views and permissions (Sections 2.3 and 3.1).
- **Dependency Inversion (D):** Notifications (R13, R14) and storage security (R04) reference abstract interfaces (Sections 3.3 and 3.4) rather than hardcoded vendors or database products.
- **KISS / DRY / YAGNI:** Core policies are centralized in Section 5.5 Business Rules, requirements use clear testable conditions (4-hour threshold, 3 exact states), and out-of-scope items (rent, room allocation, spare parts, invoicing) are excluded.

---

## Appendix C: To Be Determined List

| TBD ID | Section | Description |
| :--- | :--- | :--- |
| **TBD-01** | 2.4 / 3.1 | Final list of supported interface languages for international student residents. |
| **TBD-02** | 2.7 / 5.3 | Exact resident authentication / login mechanism (e.g., university SSO vs. CampusLiving credentials). |
| **TBD-03** | 2.7 | Official building codes, room number format, and shared-facility numbering scheme across the three buildings. |

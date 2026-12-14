# Ctrl + Collaborate
### Service / Maintenance Issue Reporting System

**Florida International University (FIU)**  
**CIS 3950 | Capstone I | Fall 2026**  
**Team 51 | Ctrl + Collaborate**

## Project Overview

Ctrl + Collaborate is a proposed centralized Service / Maintenance Issue Reporting System designed to improve how employees report service issues and how IT and maintenance staff manage them.

The project addresses the challenges of disconnected reporting methods, including emails, phone calls, text messages, and informal conversations. Without a central system, requests can be duplicated, delayed, forgotten, or resolved without proper documentation.

Our proposed solution provides a structured ticket-management process that improves organization, communication, and accountability.

**Project Status:** Capstone I design and documentation completed. Functional application development is planned for future work.

## Team Members

| Team Member | Role / Contributions |
|---|---|
| Genesis M. Salazar | Team Leader & Product Owner, user requirements, IT interface design, project coordination |
| Aileen M. Castro | Ticket workflow, wireframes, issue-handling procedures |
| Abigail Haugen | Requirements, ticket storage planning, employee interface design |
| Anthony J. Vila | Technology comparison, user permissions, ticket controls |
| Maxwell Brian Williams | System architecture, data flow, Firestore database design |

## Project Objectives

Our proposed system aims to:

- Provide one central location for reporting service and maintenance issues.
- Generate unique ticket identifiers.
- Allow employees to track their submitted requests.
- Allow authorized staff to review, assign, prioritize, and resolve tickets.
- Maintain ticket status updates and activity history.
- Document resolution details for future reference.
- Protect ticket information through role-based access controls.

## Proposed Ticket Workflow

The system uses four ticket statuses:

1. **Open:** An employee submits an issue and receives a unique ticket ID.
2. **Assigned:** Authorized staff review the issue, set its priority, and assign responsibility.
3. **In Progress:** The assigned staff member works on the reported issue.
4. **Resolved:** The issue is completed, resolution notes are recorded, and the ticket becomes read-only.

## System Architecture and Technology

The proposed system includes four main components:

1. Employee Submission Interface
2. Ticket Management Functions
3. Centralized Data Storage
4. IT Staff Dashboard

**Proposed Database:** Google Cloud Firestore

During Sprint A, our team compared SQLite, MySQL, and Google Cloud Firestore. Firestore was selected as the proposed database solution because of its managed storage, scalability, and support for web applications.

The database design includes ticket records, activity history, and ticket-related messages.

These components have been documented and designed but have not been implemented or integrated.

## Design and Prototype

During Sprint B, our team created 18 high-fidelity interface screens using Canva.

The designs demonstrate:

- Employee login and dashboard
- Issue submission and ticket confirmation
- Employee ticket tracking
- IT staff ticket dashboard
- Ticket assignments and priority management
- Ticket status updates
- Activity history and resolution details
- Ticket-related messaging

### Interactive Prototype

[View the Ctrl + Collaborate Canva Prototype](https://canva.link/bs1sx0qx6xh6a4a)

**How to navigate the prototype:**

1. Open the Canva prototype using the link above.
2. Review the employee-facing screens to see the proposed issue submission and tracking process.
3. Follow the available navigation links to explore the employee workflow.
4. Review the IT staff screens to see ticket assignments, status updates, and resolution management.
5. Use the narrated walkthroughs below for guided demonstrations of both user perspectives.

The Canva prototype uses linked screens to simulate the proposed interface. It is not a functioning web application.

### Narrated Prototype Demonstrations

- [Employee Perspective](https://youtu.be/uzhkWb_rArE)
- [IT Staff Perspective](https://youtu.be/RRZ87tf25mg)

  
## Sprint A: Planning and Initial Design

Sprint A focused on establishing the foundation of the proposed system.

**Completed Deliverables:**

- Problem statement and product goals
- User requirements
- Ticket workflow and required fields
- Database technology comparison
- Ticket storage and retention planning
- User roles and permissions
- System architecture and data-flow design
- Initial employee and IT staff wireframes

**Result:** Eight completed, peer-verified, and accepted cards.

## Sprint B: Detailed Design and Evaluation

Sprint B expanded the initial planning work into detailed technical documentation and high-fidelity interface designs.

**Completed Deliverables:**

- 18 high-fidelity Canva prototype screens
- Employee and IT staff interface designs
- Proposed Firestore data structure
- Ticket-management controls
- Ticket activity history and messaging design
- Issue-handling runbook
- Static ticket walkthroughs
- Internal design evaluations and peer reviews

**Result:** Five completed, peer-verified, and accepted cards.

## Project Evaluation

The team evaluated the designs through peer reviews, Product Owner reviews, and static ticket walkthroughs.

Fictional tickets TKT-1040 and TKT-1008 were used to demonstrate ticket submission, assignment, status updates, and resolution behavior.

Design inconsistencies were identified and corrected during the review process.

Formal representative-user testing and functional system testing remain future work.

## Capstone I Virtual Showcase

Our team presented Ctrl + Collaborate at the FIU Fall 2026
Capstone I Virtual Showcase on December 11, 2026.

The presentation covered our project objectives, proposed
system architecture, high-fidelity prototypes, technical
documentation, evaluation results, limitations, and future
development plans.

### Virtual Showcase Videos

- [Capstone I Showcase Rehearsal](https://www.youtube.com/watch?v=SRPg_UPFpIU)
- [Final Showcase Demonstration](https://www.youtube.com/watch?v=rSkzJbYeZk8)

### Supporting Materials

- [Academic Poster and Presentation Slides](./Showcase)

## Complete Project Documentation

The following consolidated documents provide a detailed
record of the project's planning, design, technical
decisions, team collaboration, reviews, and evaluations
throughout Capstone I.

| Document | Description |
|---|---|
| [Sprint A - Complete Team Output](https://github.com/KigenCreations/Ctrl-Collaborate-Capstone-1/blob/main/Sprint-A/Ctrl%20%2B%20Collaborate%20%E2%80%94%20Sprint%20A_Team%20Output.pdf) | Planning, requirements, architecture, technology selection, and initial wireframes (63 pages). |
| [Sprint B - Complete Team Output](https://github.com/KigenCreations/Ctrl-Collaborate-Capstone-1/blob/main/Sprint-B/Ctrl%20%2B%20Collaborate%20%E2%80%94%20Sprint%20B_Team%20Output.pdf) | High-fidelity designs, technical documentation, SO6 evidence, and design evaluations (110 pages). |


## Future Development

The next phase of the project may include:

- Developing the functional web application
- Integrating Google Cloud Firestore
- Implementing authentication and role-based permissions
- Testing ticket workflows with representative users
- Configuring and testing security controls

Potential future enhancements include file attachments, automated notifications, advanced reporting, and additional IT permission levels.

## Project Documentation

This repository contains the team's Capstone I planning, design, prototype, architecture, and showcase materials.

The project was developed for FIU's CIS 3950 Capstone I course during Fall 2026.

**Instructor:** Professor Masoud Sadjadi

---

**Ctrl + Collaborate | Team 51 | Florida International University**

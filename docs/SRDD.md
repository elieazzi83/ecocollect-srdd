**Software Requirements and Design Document (SRDD)**

- **Course:** CSC455 – Software Engineering
- **Semester:** Fall 2026
- **University:** Holy Spirit University of Kaslik (USEK)
- **Instructor:** Dr. Elie Chicha
- **Project Member:** Elie Azzi
- **Version:** 1.0

---

# 4.1 Introduction

## System Name

EcoCollect – a waste collection management system designed for Lebanese municipalities. It connects residents, truck drivers, dispatchers, environmental inspectors, and municipal managers through one platform.

## Problem Description

In many Lebanese towns, garbage trucks follow fixed routes regardless of whether bins are full or nearly empty. Some bins overflow for days while trucks visit other bins that do not need collection. This wastes fuel and working hours.

Residents also lack an organized way to report overflowing bins or illegal dumping. Municipalities often handle complaints through phone calls and informal messages, making it difficult to track reports and follow up on violations.

EcoCollect aims to make waste collection more responsive by using reports and bin-status information to support collection planning.

## Purpose of the System

EcoCollect aims to:

- Allow residents to report overflowing bins and illegal dumping.
- Support requests for large-item pickups.
- Track the status of waste bins.
- Help dispatchers plan daily truck routes while respecting truck capacity and driver working hours.
- Allow drivers to follow assigned routes and confirm pickups.
- Track complaints and support inspector follow-up and fines.
- Provide municipal managers with information about waste, complaints, and fleet performance.

## Target Users

| User | Description |
|---|---|
| Resident | Reports waste problems, requests large-item pickups, and follows report status. |
| Truck Driver | Follows assigned routes, confirms pickups, and reports problems at stops. |
| Dispatcher | Monitors bins, plans routes, handles urgent reports, and assigns complaints. |
| Environmental Inspector | Investigates reported violations, records findings, and issues fines when appropriate. |
| Municipal Manager | Monitors waste, complaints, and fleet performance through a dashboard. |
| Administrator | Manages user accounts, roles, bins, and trucks. |

## Project Scope

### In Scope

- Resident reports for overflowing bins and illegal dumping, including photos and locations.
- Large-item pickup requests.
- Daily route planning based on bin status, truck capacity, and driver shifts.
- Dispatcher review and approval of routes.
- Driver pickup confirmation.
- Complaint tracking and inspector follow-up.
- Municipal performance dashboard.
- Role-based access and basic administration.

### Out of Scope for the First Version

- Bin sensor integration.
- Reward points and partner shops.
- Recycling-center capacity management.
- Multiple language support.
- Offline driver mode.
- SMS and email alerts.

The first version focuses on in-app and push notifications.

## Definitions and Glossary

| Term | Meaning |
|---|---|
| Bin | A waste container with a location and capacity. |
| Bin Status | The current condition of a bin: Normal, Almost Full, or Overflowing. |
| Stop | A bin or large-item request visited during a route. |
| Route | An ordered list of stops assigned to a truck and driver for one day. |
| Shift | The driver's working period and maximum working hours. |
| Complaint | A resident's report of a waste-related problem. |
| Violation / Fine | A confirmed breach of municipal waste rules and its recorded penalty. |
| Large Item | Bulky waste such as furniture or appliances. |
| Urgent Report | A report requiring a quick response. |
| SLA | Maximum response time; urgent complaints must be assigned within 15 minutes. |
| MoSCoW | A prioritization method: Must, Should, Could, and Won't Have for Now. |

---

# 4.2 Development Process

## Chosen Development Model: Agile / Scrum

The project follows an Agile approach using Scrum.

Scrum was selected because some requirements may change after feedback from dispatchers, drivers, inspectors, and residents. It also allows the system to be developed in smaller stages.

The planned development stages include:

1. User registration and resident reporting.
2. Dispatcher route planning.
3. Driver route execution and pickup confirmation.
4. Complaint follow-up and municipal dashboard.

A written SRDD, an architecture baseline, and formal requirements reviews are also included to keep the project organized.

## Scrum Roles

| Role | Responsibility | Assignment |
|---|---|---|
| Product Owner | Defines and prioritizes the product backlog. | Elie Azzi |
| Scrum Master | Facilitates Scrum activities and supports the workflow. | To be assigned if applicable |
| Development Team | Analyzes, designs, documents, and implements project features. | Individual project work |

## Sprint Length and Events

The planned sprint length is two weeks.

Scrum activities include:

- Sprint Planning: approximately 2 hours.
- Daily Stand-up: approximately 15 minutes.
- Sprint Review: approximately 1 hour.
- Sprint Retrospective: approximately 45 minutes.

The planned Definition of Done includes meeting acceptance criteria, reviewing code through pull requests where applicable, passing tests, and updating diagrams and documentation.

## Planned First Two Sprints

| Sprint | Goal | Selected User Stories |
|---|---|---|
| Sprint 1 | Role-based sign-in, resident reports, and dispatcher bin map. | US-01, US-02, US-03, US-07 |
| Sprint 2 | Route proposals, driver route execution, pickup confirmation, and complaint triage. | US-08, US-12, US-13, US-15 |

These are development plans and do not mean that the application has already been implemented.

---

# 4.3 Stakeholder Identification

| Stakeholder | Role and Interaction |
|---|---|
| Resident | Reports overflowing bins and illegal dumping, requests large-item pickups, and follows report status. |
| Truck Driver | Views assigned routes, confirms pickups, and reports problems at collection stops. |
| Dispatcher | Monitors bins, reviews and approves routes, inserts urgent stops, and assigns complaints. |
| Environmental Inspector | Investigates assigned complaints, records findings, and issues fines when violations are confirmed. |
| Municipal Manager / Council | Monitors dashboards and establishes municipal policies and fine schedules. |
| Administrator | Manages users, roles, bins, and trucks. |
| Routing and Map Service | Provides map information and distance data for route planning. |
| Notification Service | Delivers in-app and push notifications. |
| Data Protection Legislation | Lebanese personal-data rules, including Law 81/2018, constrain the collection and handling of personal information. |
| Development Team and Instructor | Support project development, evaluation, and documentation. |
# 4.4 Requirements Elicitation

## Techniques Used

The following techniques are planned for gathering and understanding system requirements:

- **Questionnaire:** A resident questionnaire about overflowing bins, reporting problems, and expected system features.
- **Interviews:** Interviews with a municipal dispatcher and a truck driver about current collection routes and complaint handling.
- **Observation:** Observation of a collection round to understand bin conditions, stops, and delays.
- **Brainstorming and Document Analysis:** Reviewing existing municipal complaint procedures and discussing possible improvements.

## Resident Questionnaire

The questionnaire includes the following questions:

1. How often do you see overflowing bins near your home?
2. Have you ever reported a bin or illegal dumping? If yes, how?
3. What prevents you from reporting waste problems?
4. Would you use a mobile application that allows you to submit a photo and location?
5. Would you like to know what happened after submitting a report?
6. How would you prefer to receive notifications?
7. Are you concerned about sharing your location?

## Interview Questions

Questions prepared for dispatchers and drivers include:

- How are collection routes decided today?
- How many stops can a truck complete during one shift?
- What happens when a truck becomes full before completing its route?
- How do drivers receive urgent collection requests?
- How are complaints followed until they are resolved?
- What information would be useful on a municipal dashboard?

## Expected Findings and Validation Status

The questionnaire and interview questions define the requirements elicitation plan. Actual questionnaire responses and interview findings must be added only after they have been collected.

No real interview results or survey statistics are claimed in this document.

## Requirements Derived from the Elicitation Plan

The planned elicitation activities help identify the need for:

- Structured resident reports with photos and locations.
- Visible complaint status and history.
- Bin status monitoring and route planning.
- Truck capacity and driver shift restrictions.
- Driver problem reporting.
- Complaint tracking, prioritization, and escalation.
- Municipal performance dashboards.
- Protection of personal and location data.

---

# 4.5 User and System Requirements

## User Requirements

- **UR-1:** Residents want to report overflowing bins, illegal dumping, and large-item pickups using photos and locations.
- **UR-2:** Dispatchers want to monitor bin statuses and receive route proposals that respect truck capacity and driver working hours.
- **UR-3:** Dispatchers want to handle urgent reports quickly and assign complaints.
- **UR-4:** Drivers want to view their routes, confirm pickups, and report problems.
- **UR-5:** Inspectors want to receive assigned complaints, record findings, and issue fines when appropriate.
- **UR-6:** Municipal managers want dashboards showing waste collection, complaints, and fleet performance.
- **UR-7:** Administrators want to manage users and control system permissions.

## Functional Requirements

| ID | System Requirement |
|---|---|
| FR-01 | Allow users to register and sign in using verified email or phone information. |
| FR-02 | Allow residents to report overflowing bins by selecting a bin or map location, with an optional photo. |
| FR-03 | Allow residents to report illegal dumping with a mandatory photo and location. |
| FR-04 | Allow residents to request large-item pickups with a description, photo, and preferred date. |
| FR-05 | Allow residents to view the status and history of their reports. |
| FR-06 | Notify residents when their report status changes. |
| FR-07 | Allow administrators to create, edit, and deactivate bins, trucks, and collection areas. |
| FR-08 | Update bin statuses based on resident reports and driver pickups. |
| FR-09 | Display bins on a dispatcher map using status colors. |
| FR-10 | Propose daily routes using bin status, truck capacity, and driver shifts. |
| FR-11 | Prevent proposed routes from exceeding truck capacity or driver shift limits. |
| FR-12 | Allow dispatchers to review, edit, and approve routes. |
| FR-13 | Allow dispatchers to insert urgent stops into published routes and notify drivers within two minutes. |
| FR-14 | Display assigned routes and ordered stops to drivers on a map. |
| FR-15 | Allow drivers to confirm pickups, optionally recording weight, and update bin status to Normal. |
| FR-16 | Allow drivers to report blocked roads, damaged bins, and full trucks. |
| FR-17 | Allow drivers to close completed daily routes. |
| FR-18 | Track complaints through Submitted, Triaged, Assigned, In Progress, Resolved, Fine Issued, Closed, or Rejected. |
| FR-19 | Classify complaints as urgent or normal according to their type and bin status. |
| FR-20 | Allow dispatchers to reject invalid or duplicate complaints with a reason, or assign them to a route or inspector. |
| FR-21 | Escalate urgent complaints that remain unassigned for 15 minutes to the administrator and municipal manager. |
| FR-22 | Allow inspectors to record findings and photos. |
| FR-23 | Allow inspectors to issue fines using the municipal fine schedule or close unfounded complaints with a reason. |
| FR-24 | Maintain a complete history of complaint actions. |
| FR-25 | Provide a municipal dashboard showing pickups, waste weight per area, complaint statistics, and fleet performance. |
| FR-26 | Allow managers to filter dashboard information and export it as CSV. |
| FR-27 | Allow administrators to manage users and their roles. |
| FR-28 | Enforce role-based access to system functions and data. |
| FR-29 | Maintain an audit log of important security-related actions. |

## Non-Functional Requirements

### Product Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-P1 | Performance | Display a map of up to 2,000 bins within 3 seconds for 95% of requests. |
| NFR-P2 | Performance | Propose routes for 20 trucks and 1,500 bins within 2 minutes. |
| NFR-P3 | Performance | Show urgent complaints to dispatchers within 30 seconds for 95% of cases. |
| NFR-R1 | Reliability | Maintain at least 99% monthly availability, excluding planned maintenance. |
| NFR-R2 | Reliability | Restore the system within 4 hours from a daily backup. |
| NFR-U1 | Usability | Allow 9 out of 10 first-time residents to submit a report in under 90 seconds without assistance. |
| NFR-U2 | Usability | Allow drivers to confirm pickups in no more than 3 taps. |
| NFR-S1 | Security | Encrypt network traffic using TLS 1.2 or higher and protect personal and location data at rest. |
| NFR-S2 | Security | Check user roles on all API endpoints. |
| NFR-S3 | Security | Keep precise resident location linked only to its report and anonymize it 12 months after closure. |
| NFR-S4 | Security | Hash passwords and lock accounts for 15 minutes after 5 failed sign-in attempts. |

### Organizational Requirements

- **NFR-O1:** Follow two-week Scrum sprints and use reviewed pull requests for changes.
- **NFR-O2:** Aim for at least 70% unit-test coverage in the domain and service layers.
- **NFR-O3:** Support deployment on a municipal server or cloud virtual machine with a maximum of 4 vCPU and 8 GB RAM.

### External Requirements

- **NFR-E1:** Obtain user consent at first sign-in and delete or anonymize personal data from closed cases within 12 months, in line with Lebanese Law 81/2018.
- **NFR-E2:** Keep fine categories and amounts configurable according to municipal regulations.
- **NFR-E3:** Support Android 9 and later, iOS 15 and later, and the latest two versions of major web browsers.

---

# 4.6 Requirements Prioritization (MoSCoW)

Requirements are prioritized using the MoSCoW method.

| Priority | Requirements |
|---|---|
| Must Have | FR-01, FR-02, FR-03, FR-05, FR-08, FR-09, FR-10, FR-11, FR-12, FR-14, FR-15, FR-18, FR-19, FR-20, FR-28, NFR-S1, NFR-S2, NFR-E1 |
| Should Have | FR-04, FR-06, FR-07, FR-13, FR-16, FR-17, FR-21, FR-22, FR-23, FR-24, FR-25, FR-27, FR-29, NFR-P3, NFR-U1, NFR-S3 |
| Could Have | FR-26, NFR-U2, NFR-S4, NFR-P1, NFR-P2 |
| Won't Have for Now | Bin sensors, reward points, partner shops, recycling-center management, multiple languages, offline driver mode, SMS and email alerts. |

## Prioritization Reasoning

The Must Have requirements represent the essential system workflow: reporting problems, planning routes, collecting waste, and following complaints.

Truck capacity, driver working hours, and protection of personal information are important constraints and therefore receive high priority.

Features such as advanced dashboard filtering and additional usability improvements can be introduced after the core system is established.

Features outside the first version are reserved for future development.
## 4.7 User Stories and Product Backlog

### 4.7.1 Product Backlog Overview

The EcoCollect product backlog organizes the system requirements into user stories. Each story describes a feature from the perspective of the person who will use it.

The backlog is divided into five main epics:

- **E1 – Resident Reporting:** Allows residents to report overflowing bins, illegal dumping, and other waste-related problems.
- **E2 – Collection Planning:** Allows dispatchers to review reports, organize collection tasks, and plan truck routes.
- **E3 – Driver Pickup:** Allows drivers to view assigned routes and confirm completed pickups.
- **E4 – Complaint Lifecycle:** Allows inspectors and municipal staff to review complaints and manage violations.
- **E5 – Dashboard and Administration:** Allows managers and administrators to monitor system activity and manage users.

### 4.7.2 User Stories

| ID | User Story | Epic | Priority |
|---|---|---|---|
| US-01 | As an administrator, I want to manage user accounts so that access to the system is controlled. | E5 | Must |
| US-02 | As a resident, I want to create an account so that I can use the system. | E1 | Must |
| US-03 | As a resident, I want to report an overflowing bin so that the municipality can arrange collection. | E1 | Must |
| US-04 | As a resident, I want to report illegal dumping so that the municipality can investigate it. | E1 | Should |
| US-05 | As a resident, I want to attach photos to a report so that I can provide evidence. | E1 | Must |
| US-06 | As a resident, I want to track my report status so that I know whether it has been handled. | E1 | Should |
| US-07 | As a dispatcher, I want to view submitted reports so that I can organize collection work. | E2 | Must |
| US-08 | As a dispatcher, I want to create daily collection routes so that trucks can follow organized schedules. | E2 | Must |
| US-09 | As a dispatcher, I want to assign routes to drivers so that collection tasks have responsible personnel. | E2 | Must |
| US-10 | As a dispatcher, I want to view collection locations on a map so that I can understand their geographical distribution. | E2 | Must |
| US-11 | As a dispatcher, I want to update route assignments so that changes can be handled. | E2 | Should |
| US-12 | As a driver, I want to view my assigned route so that I know where to go. | E3 | Must |
| US-13 | As a driver, I want to confirm a completed pickup so that the system records the collection. | E3 | Must |
| US-14 | As a driver, I want to report a problem during collection so that the dispatcher can respond. | E3 | Should |
| US-15 | As an inspector, I want to review illegal dumping reports so that I can investigate violations. | E4 | Should |
| US-16 | As an inspector, I want to record inspection findings so that investigation results are documented. | E4 | Should |
| US-17 | As an inspector, I want to issue and record fines when appropriate so that violations can be handled. | E4 | Should |
| US-18 | As a municipal manager, I want to view system statistics so that I can monitor waste collection performance. | E5 | Must |
| US-19 | As an administrator, I want to configure system settings so that the platform can be maintained. | E5 | Should |

### 4.7.3 Story Point Estimation

Story points are used to estimate the relative effort and complexity of each user story. The estimates below are planning estimates, not measurements of completed development work.

| Story ID | Estimated Story Points |
|---|---:|
| US-01 | 3 |
| US-02 | 3 |
| US-03 | 5 |
| US-04 | 5 |
| US-05 | 3 |
| US-06 | 3 |
| US-07 | 5 |
| US-08 | 8 |
| US-09 | 5 |
| US-10 | 5 |
| US-11 | 3 |
| US-12 | 3 |
| US-13 | 3 |
| US-14 | 3 |
| US-15 | 5 |
| US-16 | 3 |
| US-17 | 5 |
| US-18 | 5 |
| US-19 | 3 |

### 4.7.4 Acceptance Criteria

The following examples define conditions that should be satisfied for selected user stories to be considered complete.

**US-03 – Report an Overflowing Bin**
- The resident can submit a report describing an overflowing bin.
- The report includes a location.
- The resident can attach supporting photos.
- The system stores the report and assigns it a reference.
- The report becomes visible to authorized municipal staff.

**US-08 – Create Daily Collection Routes**
- The dispatcher can select collection locations.
- The dispatcher can organize selected locations into a route.
- The route can be assigned to a driver.
- The route details can be saved and reviewed.

**US-13 – Confirm a Completed Pickup**
- The driver can open an assigned route.
- The driver can select a collection location.
- The driver can mark the pickup as completed.
- The system records the completion status.

**US-16 – Record Inspection Findings**
- The inspector can open an assigned complaint.
- The inspector can enter inspection notes.
- The inspector can record the inspection outcome.
- The findings are saved and available to authorized users.

### 4.7.5 Backlog Management

The product backlog is intended to be reviewed and updated as project requirements become clearer. Items with higher priority should be considered first during development.

The backlog provides a structured plan for future implementation. The listed user stories and estimates represent the proposed system scope and do not imply that all features have already been implemented.
## 4.8 Scenarios and Use Case Descriptions

### 4.8.1 Scenario Overview

This section describes how different users interact with EcoCollect through realistic scenarios.

The main scenario takes place in the municipality of Ghazir, where residents report waste-related problems and municipal employees organize collection activities.

The scenario includes the following actors:

- **Rami:** A resident who reports an overflowing waste bin.
- **Hassan:** A dispatcher responsible for organizing collection routes.
- **Layla:** A truck driver responsible for completing assigned pickups.
- **Nada:** An environmental inspector who investigates illegal dumping reports.

### 4.8.2 Scenario: Reporting an Overflowing Bin

Rami notices that a public waste bin near his neighborhood is overflowing. He opens EcoCollect, signs into his account, and creates a new report.

He selects the overflowing-bin category, enters the location, adds a description, and attaches a photograph. The system saves the report and makes it available to the municipal dispatcher.

Hassan reviews the new report and includes the location in a planned collection route. He assigns the route to Layla.

Layla opens her assigned route, visits the reported location, collects the waste, and confirms the pickup through the system. The report status is updated to indicate that the issue has been resolved.

### 4.8.3 Scenario: Reporting Illegal Dumping

Rami notices that a sofa has been illegally dumped near a public road. He creates an illegal-dumping report and attaches photographs showing the situation.

Hassan reviews the report and forwards it for inspection. Nada opens the complaint, visits the location, and records her inspection findings.

If a violation is confirmed, Nada records the relevant violation information and any applicable fine. The system stores the inspection details for authorized municipal users.

### 4.8.4 Use Case UC-01: Report Illegal Dumping

**Primary Actor:** Resident

**Supporting Actor:** EcoCollect System

**Preconditions:**
- The resident has access to the system.
- The resident can provide the location of the incident.

**Main Flow:**
1. The resident opens the reporting interface.
2. The resident selects the illegal-dumping category.
3. The resident enters a description of the incident.
4. The resident provides the incident location.
5. The resident attaches photographs when available.
6. The resident submits the report.
7. The system validates and stores the information.
8. The system confirms that the report has been submitted.

**Alternative Flow:**
- If required information is missing, the system asks the resident to complete the missing fields.
- If the submission fails, the system displays an error message.

**Postconditions:**
- The report is stored in the system.
- Authorized municipal staff can review the report.

### 4.8.5 Use Case UC-02: Plan Daily Routes

**Primary Actor:** Dispatcher

**Supporting Actors:** EcoCollect System, Truck Drivers

**Preconditions:**
- The dispatcher is authenticated.
- Collection reports and locations are available.

**Main Flow:**
1. The dispatcher opens the collection management interface.
2. The system displays pending collection reports.
3. The dispatcher reviews the locations and priorities.
4. The dispatcher selects the locations to include in a route.
5. The dispatcher organizes the collection stops.
6. The dispatcher assigns the route to an available driver.
7. The system saves the route and its assignment.

**Alternative Flow:**
- If no driver is available, the dispatcher keeps the route unassigned until a driver becomes available.
- If a location is unavailable, the dispatcher can modify the route.

**Postconditions:**
- The route is saved.
- The assigned driver can access the route.

### 4.8.6 Use Case UC-03: Execute Route and Confirm Pickups

**Primary Actor:** Truck Driver

**Supporting Actor:** EcoCollect System

**Preconditions:**
- The driver is authenticated.
- A route has been assigned to the driver.

**Main Flow:**
1. The driver opens the assigned route.
2. The system displays the collection stops.
3. The driver travels to the first location.
4. The driver performs the collection.
5. The driver confirms the completed pickup.
6. The system updates the collection status.
7. The driver continues to the remaining stops.
8. The route progress is recorded.

**Alternative Flow:**
- If a collection cannot be completed, the driver records the problem.
- The dispatcher can review the issue and update the collection plan.

**Postconditions:**
- Completed pickups are recorded.
- The route progress is updated.

### 4.8.7 Use Case UC-04: Inspect Violation and Issue Fine

**Primary Actor:** Environmental Inspector

**Supporting Actor:** EcoCollect System

**Preconditions:**
- An illegal-dumping complaint has been submitted.
- The inspector has permission to access the complaint.

**Main Flow:**
1. The inspector opens the complaint.
2. The inspector reviews its description, location, and photographs.
3. The inspector visits the reported location when required.
4. The inspector records the inspection findings.
5. The inspector determines whether a violation has occurred.
6. If applicable, the inspector records the violation and fine information.
7. The system saves the inspection record.

**Alternative Flow:**
- If the reported violation cannot be confirmed, the inspector records the findings without issuing a fine.
- If additional information is required, the complaint remains under review.

**Postconditions:**
- The inspection findings are stored.
- The complaint status is updated according to the inspection outcome.
- Authorized municipal users can review the recorded information.

### 4.8.8 Use Case Summary

The four use cases demonstrate the main operational workflow of EcoCollect:

1. Residents submit waste-related reports.
2. Dispatchers review reports and organize collection routes.
3. Drivers execute assigned routes and confirm pickups.
4. Environmental inspectors investigate violations and record findings.

Together, these use cases describe how the proposed system supports communication and coordination between residents and municipal employees.
4.9 UML System Modeling

### 4.9.1 Introduction

Unified Modeling Language (UML) is used to represent the structure and behavior of the proposed EcoCollect system.

The diagrams in this section help explain how users interact with the system, how information moves between its components, and how the main system entities are related.

The editable diagram source files are organized in the `diagrams/` folder of the GitHub repository.

### 4.9.2 Use Case Diagram

The use case diagram presents the main actors and their interactions with EcoCollect.

The main actors are:

- Resident
- Dispatcher
- Truck Driver
- Environmental Inspector
- Municipal Manager
- Administrator

The diagram covers resident reporting, collection route planning, pickup confirmation, complaint inspection, violation management, and administrative activities.

### 4.9.3 Activity Diagrams

Activity diagrams describe the sequence of activities performed during important system processes.

The proposed EcoCollect activity diagrams cover:

- **Complaint Management:** Report submission, validation, review, assignment, investigation, and resolution.
- **Route Planning:** Reviewing collection requests, selecting locations, organizing stops, assigning drivers, and saving routes.

These diagrams help identify decisions and alternative paths in the system workflow.

### 4.9.4 Sequence Diagrams

Sequence diagrams describe the communication between actors and system components over time.

The planned sequence diagrams include:

- **Report Illegal Dumping:** Shows how a resident submits a report and how the system validates and stores it.
- **Execute Collection Route:** Shows how a driver accesses an assigned route, confirms pickups, and updates collection progress.

### 4.9.5 State Diagram

The complaint state diagram describes the possible states of a complaint throughout its lifecycle.

The proposed states include:

1. Submitted
2. Under Review
3. Assigned
4. In Progress
5. Resolved
6. Rejected

Transitions occur when authorized users perform actions such as reviewing, assigning, investigating, or resolving a complaint.

### 4.9.6 Class Diagrams

Class diagrams describe the main entities and their relationships.

The proposed domain model includes classes such as:

- User
- Resident
- Dispatcher
- Driver
- Inspector
- Complaint
- CollectionRoute
- CollectionStop
- Pickup
- Inspection
- Fine
- Notification

A separate design-patterns class diagram can illustrate how selected design patterns may be applied to the system.

### 4.9.7 Architecture Diagram

The architecture diagram presents the proposed high-level organization of EcoCollect.

It identifies the user interface, application services, data storage, and external services such as mapping and notifications.

### 4.9.8 Diagram Files

The `diagrams/` folder is intended to contain the editable source files for the UML diagrams.

Diagram source files should be maintained in the repository so that they can be reviewed and updated as the system design evolves.

**Note:** These descriptions document the intended models. A diagram should only be considered completed once its actual source file has been created and added to the repository.
## 4.10 Design Properties and Principles

### 4.10.1 Introduction

The EcoCollect system should follow software design principles that improve code quality, maintainability, flexibility, and reliability.

These principles provide guidance for organizing system components and managing future changes.

### 4.10.2 Modularity

The system should be divided into separate modules, with each module responsible for a specific function.

The proposed modules include:

- User Management
- Complaint Management
- Collection Management
- Route Planning
- Inspection and Violation Management
- Notifications
- Reporting and Dashboard

This organization makes the system easier to understand, test, and maintain.

### 4.10.3 High Cohesion

Each module should focus on a clearly defined responsibility.

For example, the Complaint Management module should handle complaint creation, validation, assignment, and status updates rather than managing unrelated functions.

High cohesion makes individual components easier to maintain and test.

### 4.10.4 Low Coupling

System modules should depend on each other as little as possible.

For example, the Notification module should receive requests through a clearly defined interface instead of depending directly on the internal implementation of the Complaint Management module.

Low coupling allows individual modules to change without requiring major modifications throughout the system.

### 4.10.5 Separation of Concerns

The system should separate its user interface, business logic, and data management responsibilities.

- **Presentation Layer:** Handles the interfaces used by residents and municipal employees.
- **Business Logic Layer:** Handles system rules, complaint processing, route planning, and other operations.
- **Data Layer:** Handles storing and retrieving system information.

This separation improves organization and makes testing easier.

### 4.10.6 Encapsulation

Each component should control access to its internal data and expose only the operations required by other components.

For example, complaint information should be updated through authorized system operations rather than being modified directly by unrelated components.

### 4.10.7 Maintainability and Reusability

The system should use clear naming conventions, organized modules, and reusable components.

Common operations such as user authentication, input validation, and notification handling should be designed to avoid unnecessary code duplication.

### 4.10.8 Scalability

The architecture should allow future improvements, such as adding more municipalities, users, collection vehicles, and reporting features.

The system should be designed so that additional functionality can be introduced without requiring a complete redesign.

### 4.10.9 Security

Security should be considered throughout the design process.

The proposed system should include:

- Authentication for system users.
- Role-based access control.
- Validation of submitted information.
- Protection of sensitive user data.
- Secure communication between system components.

### 4.10.10 Summary

Applying these principles helps establish a structured and maintainable design for EcoCollect. They guide future implementation decisions and support the long-term evolution of the system.
## 4.11 Design Patterns

### 4.11.1 Introduction

Design patterns are reusable solutions to common software design problems. They help organize system components and improve maintainability.

The proposed EcoCollect system may use the following design patterns.

### 4.11.2 Model-View-Controller (MVC)

The MVC pattern separates an application into three main components:

- **Model:** Manages system data and business rules, such as complaints and collection routes.
- **View:** Displays information and interfaces to users.
- **Controller:** Receives user actions and coordinates communication between the Model and View.

In EcoCollect, MVC can help organize the resident reporting interface and municipal management dashboard.

### 4.11.3 Observer Pattern

The Observer pattern allows one component to notify other components when an event occurs.

For example, when a complaint changes status, the system could notify the resident and relevant municipal staff.

This pattern helps organize event-based notifications without tightly connecting the complaint module to every notification recipient.

### 4.11.4 Strategy Pattern

The Strategy pattern allows different algorithms or methods to be selected without changing the component that uses them.

In EcoCollect, different route-planning strategies could be introduced to organize collection stops according to distance, priority, or available vehicles.

### 4.11.5 Singleton Pattern

The Singleton pattern ensures that a class has only one shared instance.

It may be useful for managing a centralized application configuration or a shared service, provided that this approach does not create unnecessary global dependencies.

### 4.11.6 Benefits of Design Patterns

Using suitable design patterns can provide several benefits:

- Improve code organization.
- Reduce unnecessary dependencies.
- Encourage reusable solutions.
- Make future modifications easier.
- Improve communication between developers.

### 4.11.7 Summary

The MVC, Observer, Strategy, and Singleton patterns are potential design approaches for EcoCollect. Their actual use should be determined during implementation based on the system's technical requirements.
## 4.12 System Architecture

### 4.12.1 Introduction

The EcoCollect system is designed using a layered architecture. This structure separates the user interface, application logic, and data management.

It helps organize the system and makes future maintenance and development easier.

### 4.12.2 Presentation Layer

The Presentation Layer provides interfaces for the different system users.

It includes:
- Resident reporting interface.
- Dispatcher management dashboard.
- Driver collection interface.
- Environmental inspector interface.
- Municipal manager dashboard.
- Administrator interface.

Each user should only access the functions permitted by their assigned role.

### 4.12.3 Application Layer

The Application Layer handles the main system operations and business rules.

Its proposed components include:
- Authentication and User Management.
- Complaint Management.
- Collection and Route Management.
- Pickup Tracking.
- Inspection and Violation Management.
- Notification Management.
- Reporting and Statistics.

### 4.12.4 Data Layer

The Data Layer stores and manages the information required by EcoCollect.

The proposed data includes:
- User accounts and roles.
- Complaints and attached photographs.
- Collection routes and stops.
- Driver assignments and pickup records.
- Inspection reports and violation records.
- Notifications and system activity.

### 4.12.5 External Services

EcoCollect may communicate with external services to provide additional functionality.

These include:
- **Mapping Service:** Displays collection locations and supports geographical route planning.
- **Notification Service:** Sends updates to residents and municipal employees.
- **File Storage Service:** Stores photographs and other uploaded documents.

### 4.12.6 Architecture Benefits

The proposed architecture provides several benefits:

- Separates responsibilities between system layers.
- Makes individual components easier to maintain.
- Supports future system expansion.
- Improves organization and testing.
- Allows external services to be integrated when required.

### 4.12.7 Summary

The layered architecture provides a structured foundation for EcoCollect. It describes how users interact with the presentation layer, how application components process requests, and how information is stored and managed.
## 4.12 System Architecture

### Architectural Overview

EcoCollect is designed as a layered application. Each layer has a specific responsibility, helping the system remain organized, maintainable, and easier to expand.

The main layers are:

1. Presentation Layer
2. Application and Domain Layer
3. Data and Infrastructure Layer

External services are connected through defined interfaces.

### Presentation Layer

This layer provides the interfaces used by the different system users:

- **Resident Interface:** Allows residents to report overflowing bins, illegal dumping, and large-item pickup requests.
- **Dispatcher Interface:** Allows dispatchers to view bin statuses, manage complaints, and plan collection routes.
- **Driver Interface:** Allows drivers to view assigned routes, confirm pickups, and report problems.
- **Inspector Interface:** Allows environmental inspectors to review complaints and record inspection results.
- **Manager Dashboard:** Provides municipal managers with collection statistics and performance information.
- **Administrator Interface:** Allows administrators to manage users, roles, trucks, and bins.

Each user can only access the functions permitted by their assigned role.

### Application and Domain Layer

This layer handles the main system operations and business rules.

Its main services include:

- Authentication and User Management.
- Complaint Management.
- Bin Status Management.
- Route Planning and Collection Management.
- Pickup Tracking.
- Inspection and Violation Management.
- Notification Management.
- Analytics and Reporting.

This layer also enforces important business rules, such as truck capacity limits, driver shift limits, complaint priority, and permitted complaint status transitions.

### Data and Infrastructure Layer

This layer stores and retrieves the information required by the system.

The main data includes:

- User accounts and roles.
- Bins and collection areas.
- Complaints and uploaded photographs.
- Trucks and driver shifts.
- Collection routes and route stops.
- Pickup records and optional waste weights.
- Inspection reports and fine records.
- Notifications and audit records.

The infrastructure layer also provides access to the database, file storage, mapping services, and notification providers.

### External Services

EcoCollect may communicate with the following external services:

- **Routing and Map Service:** Provides maps, location information, and distance estimates used during route planning.
- **Notification Service:** Delivers in-app and push notifications to residents and municipal employees.
- **File Storage Service:** Stores photographs and other uploaded files.

### Architecture Benefits

The proposed architecture provides several benefits:

- Separation of responsibilities between system layers.
- Easier maintenance and future development.
- Better organization of business rules.
- Ability to replace external services without redesigning the entire application.
- Improved testing and security management.

This architecture represents the proposed system design. It does not claim that all layers or external integrations have already been implemented.

## 4.13 Requirements Validation

### Validation Objectives

Requirements validation ensures that the proposed requirements correctly describe the needs of the system users.

The main objectives are to confirm that requirements are:

- Clear and understandable.
- Complete and consistent.
- Feasible to implement.
- Necessary for the system.
- Testable and measurable where possible.
- Connected to the appropriate user needs.

### Validation Techniques

Several techniques are proposed for validating EcoCollect requirements.

**1. Requirements Review**

Each requirement should be reviewed to identify unclear descriptions, missing information, contradictions, and unnecessary requirements.

**2. Traceability**

Requirements should be connected to user requirements, user stories, use cases, and planned test cases. This helps ensure that important system needs are not forgotten.

**3. Scenario Walkthrough**

The Ghazir scenario and the four main use cases are used to examine how the system should behave during normal operations and exceptional situations.

**4. Acceptance Criteria**

Acceptance criteria define the expected behavior of selected user stories. They provide a basis for future implementation and testing.

**5. Feasibility Review**

The proposed requirements should be reviewed to determine whether they are technically and operationally realistic. Important areas include route planning, truck capacity, driver shifts, location services, notifications, and data protection.

**6. Stakeholder Confirmation**

When access to actual residents and municipal employees is available, the requirements should be reviewed with them to confirm that the proposed system addresses their needs.

### Example Validation Checks

| Requirement | Validation Question |
|---|---|
| FR-03 – Illegal Dumping Report | Can a resident submit an illegal-dumping report with a mandatory photograph and location? |
| FR-11 – Route Constraints | Does every proposed route respect truck capacity and driver shift limits? |
| FR-13 – Urgent Stop | Does an inserted urgent stop appear in the assigned driver's application within the specified two-minute target? |
| FR-21 – Complaint Escalation | Is an urgent complaint escalated when it remains unassigned for 15 minutes? |
| FR-28 – Role-Based Access | Are users prevented from accessing functions that are not permitted for their roles? |
| Security Requirements | Are authentication, authorization, personal-data protection, and audit requirements reviewed and tested? |

### Validation Status and Limitations

This document defines proposed validation techniques and example acceptance checks. It does not claim that stakeholder approval, user testing, performance testing, or security testing has already been completed.

Actual validation evidence should be added after reviews and tests are performed.

Similarly, questionnaire responses and interview findings should only be reported after real data has been collected. No fictional participant numbers, interview results, or survey percentages are presented as actual research findings in this project.

## 4.14 Version Control

### Repository

The EcoCollect project is maintained in the following GitHub repository:

https://github.com/elieazzi83/ecocollect-srdd

GitHub is used to organize project documentation, diagrams, and future implementation files.

### Branching Strategy

Since EcoCollect is an individual academic project, the student is responsible for maintaining the repository and reviewing all changes.

Feature branches are used to separate different development tasks from the main branch.

The recommended workflow is:

1. Start from the latest version of the main branch.
2. Create a feature branch for a specific task.
3. Make the required changes.
4. Commit the changes with a clear commit message.
5. Review the modified files.
6. Create a pull request targeting the main branch.
7. Review the pull request and confirm that the correct files are included.
8. Merge the changes after review.

### Commit Message Conventions

Commit messages should clearly explain the purpose of each change.

Examples include:

- `docs: add SRDD markdown source`
- `docs: update requirements and backlog`
- `docs: add UML diagram sources`
- `docs: improve repository documentation`

### Repository Organization

The intended repository structure is:

\`\`\`text
ecocollect-srdd/
├── README.md
├── docs/
│   ├── README.md
│   ├── SRDD.pdf
│   └── SRDD.md
├── diagrams/
├── elicitation/
└── backlog/
\`\`\`

The `docs` directory contains the main project documentation. The `diagrams` directory is intended for UML diagram source files. The `elicitation` directory may contain the questionnaire and interview guide, while the `backlog` directory may contain planning and user-story documents.

This structure represents the intended organization. Individual files should only be considered completed once they have actually been created and committed to GitHub.

### Repository Maintenance

The root README file should introduce EcoCollect and provide links to the main documentation.

Changes should be committed regularly, and important project versions may be identified using Git tags.

Version control helps maintain a history of project changes, makes it easier to review previous work, and reduces the risk of losing important documentation.

## 4.15 Future Evolution

EcoCollect is designed with the possibility of adding new features in future versions.

The following features are outside the scope of the first proposed version but may be considered later.

### 1. Smart Bin Sensors

Future versions could connect smart sensors to waste bins. These sensors could automatically measure the fill level of each bin and send updates to the system.

This would reduce dependence on manual reports and help dispatchers plan collections using more accurate information.

### 2. Recycling Rewards

A future version could introduce a points-based reward system.

Residents who participate in recycling activities could receive points that may be exchanged for discounts or rewards through partnerships with local shops.

### 3. Recycling-Center Management

The system could be expanded to include recycling centers and their available capacity.

Municipalities could monitor incoming recyclable materials, available storage capacity, and the distribution of collected waste.

### 4. Multilingual Support

Although the first version is planned in English, future versions could support Arabic and French to make the application more accessible to residents and municipal employees in Lebanon.

### 5. Offline Driver Mode

A future driver application could allow drivers to access their assigned routes and record completed pickups without an internet connection.

The application could synchronize the stored information once the device reconnects to the network.

### 6. Additional Notification Channels

Future versions could introduce SMS and email notifications alongside the planned in-app and push notifications.

This would provide additional ways for residents and municipal employees to receive important updates.

### 7. Advanced Route Optimization

The route-planning functionality could be improved by considering additional factors such as traffic conditions, fuel consumption, vehicle types, waste volume, and changing collection priorities.

This could help municipalities reduce operating costs and improve collection efficiency.

### 8. Advanced Analytics

Additional dashboard features could provide historical comparisons, collection trends, and more detailed reports for different municipal areas.

These reports could help municipal managers identify areas that require additional resources or changes to collection schedules.

### Future Development Considerations

Future features should be prioritized according to municipal needs, technical feasibility, available resources, privacy requirements, and feedback from actual system users.

The proposed evolution of EcoCollect aims to make the system more flexible and useful as municipal waste-management requirements change.

---

## Document Status

This document describes the proposed EcoCollect system, including its requirements, use cases, design principles, architecture, validation approach, version-control strategy, and possible future improvements.

It is a Software Requirements and Design Document. It does not, by itself, prove that the software, external

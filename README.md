# ecocollect-srdd
# EcoCollect – Waste Collection Management System

## Project Overview

EcoCollect is a proposed waste collection management system designed for Lebanese municipalities.

The system aims to improve waste collection by connecting residents, truck drivers, dispatchers, environmental inspectors, municipal managers and administrators through one platform.

Instead of relying only on fixed collection routes, EcoCollect supports demand-based collection using bin status and resident reports.

## Main Objectives

- Allow residents to report overflowing bins and illegal dumping.
- Allow residents to request large-item pickups.
- Help dispatchers monitor bin status and plan daily truck routes.
- Allow drivers to follow assigned routes and confirm pickups.
- Track complaints from submission to resolution.
- Allow environmental inspectors to record findings and issue fines when appropriate.
- Provide municipal managers with dashboards about waste collection, complaints and fleet performance.

## Main Stakeholders

- Residents
- Truck Drivers
- Dispatchers
- Environmental Inspectors
- Municipal Managers
- Administrators

## Development Methodology

The project follows an Agile approach using the Scrum framework.

The planned sprint duration is two weeks. The team uses sprint planning, daily stand-ups, sprint reviews and retrospectives.

## Repository Structure

```text
ecocollect-srdd/
│
├── README.md
│
├── docs/
│   ├── SRDD.pdf
│   └── SRDD.md
│
├── diagrams/
│   ├── usecase.drawio
│   ├── activity-complaint.drawio
│   ├── activity-route-planning.drawio
│   ├── sequence-report-dumping.drawio
│   ├── sequence-execute-route.drawio
│   ├── state-complaint.drawio
│   ├── class-domain.drawio
│   ├── class-patterns.drawio
│   └── architecture.drawio
│
├── elicitation/
│   ├── questionnaire/
│   └── interview-notes/
│
└── backlog/
    ├── product-backlog
    └── sprint-plans/
```

## Group Members

| Member | Main Contribution |
|---|---|
| Elie Azzi | Sections 4.1–4.4, Product Backlog (4.7), README and repository management |
| [Member 2 – Full Name] | Sections 4.5–4.6, Use Cases (4.8), Validation (4.13), interviews and questionnaire |
| [Member 3 – Full Name, if applicable] | UML Diagrams (4.9), Design Principles and Patterns (4.10–4.11), Architecture (4.12) |

## Course Information

- Course: CSC455 – Software Engineering
- University: Holy Spirit University of Kaslik (USEK)
- Semester: Fall 2026
- Instructor: Dr. Elie Chicha

## Version Control Workflow

The project is managed using Git and GitHub.

- The `main` branch contains the latest reviewed version of the project.
- Team members use separate feature branches to work on their assigned tasks.
- Changes are submitted through pull requests and reviewed before being merged into `main`.
- Commit messages describe the changes made.
- Project milestones are recorded using Git tags.

## Project Status

This repository contains the project's requirements and design documentation. It is intended to support the future implementation of EcoCollect.



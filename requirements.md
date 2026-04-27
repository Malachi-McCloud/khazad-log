# Khazad-Log - Requirements

## Overview
Khazad-Log is a -going to be- a secure, user-authenticated project planning tool built using **FastAPI** with a **HTMX-driven frontend** and future REACT integration. The system will allow users to create accounts, log in, and manage structured project data including Projects, Requirements, User Stories, Tasks and Documentation.

This document outlines the functional, non-fuctional and security requirements for the initial version of Khazad-log

---

## 1. Objectives
- Provide a secure login based project planning tool.
- Allow users to create and manage hierarchial project structures.
- Track progress at multiple levels (Tasks -> User Stories -> Requirements -> Projects)
- Display progress visually through a dashboard with drilldown capability.
- Use TDD (Test-Driven Development) throughout the project lifecycle. OTTG
- Maintain clear documentation for architecture, decisions, design and testing.

---

## 2. Functional Requirements

### 2.1 User Authentication
- Users must be able to create accounts
- User credentials must be stored securely in a database compatible with both FastAPI and Azure.
- Passwords must be hashed using industry-standard algorithms(bycrpt etc.)
- Authentication must use secure session or token-based mechanisms.
- Login is required to access any project-related features.

## 2.2 Project Hierarchy Management

Users must be able to create and manage the following entities:

#### **Projects**
- Each user can create multiple projects.
- Each project belongs to exactly one user.
- Projects contain Requirements, User Stories, Tasks, and Documentation.

#### **Requirements**
- Requirements belong to a Project.
- Requirements contain User Stories.

#### **User Stories**
- User Stories belong to a Requirement.
- User Stories contain Tasks.

#### **Tasks**
- Tasks belong to a User Story.
- Tasks have:
  - Title
  - Description
  - Status (Not Started, In Progress, Blocked, Complete)
  - Percent complete (0–100%)

#### **Documentation**
- Each Project may contain documentation entries.
- Documentation may be plain text or markdown.

### 2.3 Progress Tracking
- Each Task has a completion percentage.
- A User Story’s progress is calculated from its Tasks.
- A Requirement’s progress is calculated from its User Stories.
- A Project’s progress is calculated from its Requirements.
- Progress must update automatically when lower-level items change.

### 2.4 Dashboard
- Users must have access to a dashboard after login.
- Dashboard displays:
  - All Projects
  - Progress bars for each Project
  - Drilldown capability (Project → Requirement → User Story → Task)
- Dashboard should be HTMX-driven initially.
- Future React integration should be possible without major backend changes.

---

## 3. Non-Functional Requirements

### 3.1 Security
- All sensitive data must be encrypted in transit (HTTPS).
- Passwords must be hashed using a secure algorithm (bcrypt or Argon2).
- JWT or session tokens must be securely stored and validated.
- Database access must use parameterized queries or ORM protections.
- Clear documentation must explain:
  - How user data is protected
  - How authentication works
  - How encryption is implemented

### 3.2 Performance
- API responses should be fast (<200ms for standard operations).
- HTMX partial updates should minimize page reloads.
- System should scale to support future React SPA usage.

### 3.3 Maintainability
- Codebase must follow clean architecture principles.
- TDD must be used for all core features.
- Documentation must be maintained in the `/docs` directory.
- Architecture Decision Records (ADRs) must be created for major decisions.

### 3.4 Extensibility
- Backend must expose clean API endpoints for future React integration.
- Database schema must support future additions (e.g., tags, attachments).
- UI must be modular (HTMX components → React components later).

---

## 4. Technical Requirements

### 4.1 Backend
- **FastAPI** for API and server-side rendering.
- **Pydantic** for data validation.
- **SQLAlchemy** or **Tortoise ORM** for database access.
- **SQLite** for local development.
- **Azure SQL** or **PostgreSQL** for deployment.

### 4.2 Frontend
- **HTMX** for initial interactive UI.
- **HTML + CSS** for layout and styling.
- **React** planned for future SPA version.

### 4.3 Testing
- **pytest** as the testing framework.
- Tests must cover:
  - Authentication
  - CRUD operations
  - Progress calculations
  - API responses
  - HTMX endpoints

---

## 5. Out of Scope (for initial version)
- Real-time collaboration
- Notifications or email integration
- File uploads
- Multi-user project sharing
- Mobile app version

---

## 6. Summary
Khazad-Log will be a secure, structured, and extensible project planning tool built with FastAPI and HTMX, using TDD and clean architecture. It will support hierarchical project management, progress tracking, and a dashboard with drilldown capabilities. The system will be designed to evolve into a React-based SPA without major backend changes.
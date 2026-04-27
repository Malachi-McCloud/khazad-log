# Khazad-Log - Epics

This document defines the major Epics for Khazad-Log. Each Epic represents a large body of work to be broken into multiple user stories/tasks.

## EPIC-001 - Authentication and Account Management
Khazad-Log must provide user registration, login and account handling

**Includes:**
- Account creation
- Secure Login
- Password hasing and storage
- Session or token-based authentication
- User specifc data isolation

**Completed When:** 
- Users can create accounts and login securely
- All project data is scoped to the authenticated user.
- Authentication is fully tested and documented.


---

## EPIC 002 - Project Hierarchy Management
Users must be able to create and manage a structured hierarchy of Projects -> Requirements -> User Stories -> Tasks -> Documentation

**Includes:**
- CRUD operations for all hierarchy levels
- Linking child items to parent items
- User-specific ownership
- Basic UI for navigating the hierarchy

**Completed When:**
- Users can create and view all hierarchy levels.
- Each item is correctly associated with its parent.
- The hierarchy is accessible through the UI.

---

## EPIC-003 — Progress Tracking And Roll-Up Logic
Khazad-Log must calculate progress at every level based on the items beneath it.

**Includes:**
- Task-level percentage tracking
- Automatic roll-up to User Stories
- Automatic roll-up to Requirements
- Automatic roll-up to Projects
- Visual indicators of progress

**Completed When:**
- Updating a Task updates all parent levels.
- Progress is displayed consistently across the UI.
- Calculations are tested and documented.

---

## EPIC-004 — Dashboard & Drilldown Views
Users need a high-level dashboard that summarizes their work and allows drilldown into details.

**Includes:**
- Project overview dashboard
- Progress bars
- Drilldown navigation (Project → Requirement → User Story → Task)
- HTMX-driven partial updates
- Future React compatibility

**Completed When:**
- Dashboard displays all projects with progress.
- Users can drill down into any level.
- Dashboard updates dynamically without full page reloads.

---

## EPIC-005 — Documentation System
Users must be able to store notes, decisions, and supporting information within each project.

**Includes:**
- Project-level documentation entries
- Markdown or plain-text support
- Linking documentation to project hierarchy
- Basic editor UI

**Done When:**
- Users can create, edit, and view documentation.
- Documentation is tied to the correct project.
- Entries are stored securely and rendered cleanly.

---

## EPIC-006 — Security, Encryption & Data Protection
Khazad-Log must protect user data in transit and at rest, with clear documentation explaining how.

**Includes:**
- HTTPS enforcement
- Password hashing (bcrypt/Argon2)
- Secure session/token handling
- Database encryption where applicable
- Documentation of security measures

**Completed When:**
- All sensitive data is encrypted or hashed.
- Security practices are documented.
- Authentication and data protection pass tests.

---

## EPIC-007 — Future React Frontend Integration (Phase 2)
Khazad-Log will evolve into a React-based SPA without requiring backend rewrites.

**Includes:**
- API-first backend design
- Versioned API endpoints
- CORS configuration
- Component mapping from HTMX → React

**Completed When:**
- React can consume the API cleanly.
- HTMX and React can coexist during transition.
- Documentation outlines the migration path.

---

## EPIC-008 — Developer Tooling, TDD & Documentation Framework
Khazad-Log must be built with deliberate engineering discipline.

**Includes:**
- TDD workflow
- pytest configuration
- tdd_log.md maintenance
- Architecture documentation
- ADRs (decisions.md)

**Completed When:**
- Tests exist for all core features.
- Documentation is complete and maintained.
- ADRs exist for major architectural decisions.
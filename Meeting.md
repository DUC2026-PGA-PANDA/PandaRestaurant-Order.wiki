# Meeting Minutes Log

## Week 5: February 20, 2026 - Project Kickoff & Realignment
Attending: Mengly, Roth, Net, Phros, Chanrey
Status: Phase 0 – Planning & Requirements
Decisions Made:
Selected Telegram Restaurant Ordering Bot as the final scenario.
Target users: Restaurant customers + kitchen staff + admin.
Core features: Menu browsing, cart, order placement, staff notifications.
No payment integration in MVP (deferred to v2).
Action Items:
Mengly to create project timeline (6 sprints) and share with team.
Roth to register new Telegram Bot via BotFather and get API token.
Net to design database schema ([draw.io](https://draw.io/) or text).
Phros to research similar Telegram restaurant bots for reference.
Chanrey to create user personas (customer, cashier, kitchen, admin).
*(Add new entries at the top of this page every week)*

## Week 6: May 16th, 2026 - Project Realignment & Security

* **Attending:** Mengly, Roth, Net, Phors, Rey
* **Status:** Phase 2 Audit & Security Review
* **Decisions Made:**
    1. Reset the repository to remove leaked API keys.
    2. Finalized Node.js as the backend language.
    3. Decided to use environment variables for all secrets.
    4. Selected the "Modern Dark" mockup for Kitchen Display.
* **Action Items:**
    * Mengly to revoke and regenerate all compromised API keys.
    * Roth to update .gitignore to exclude .env files.
    * Net to set up GitHub Secrets for CI/CD.
    * Phors to audit all previous commits for sensitive data.
    * Rey to document security checklist in Wiki.

## Week 7: May 23rd, 2026 - Feature Review & Priority Setting
* **Attending:** Mengly, Roth, Net, Phors, Rey
* **Status:** Phase 2 - Feature Prioritization
* **Decisions Made:**
    1. Prioritized P0 features (QR scan, KDS, POS integration, Web Panel).
    2. Selected the "Panda Order" mockup design for customer UI.
    3. Finalized PostgreSQL as the database.
    4. Decided to separate Admin Panel as a Web App (React) and Bot as Telegram API.
* **Action Items:**
    * Mengly to finish the Wiki setup with Interview Data.
    * Roth to link the first 3 Issues to the Project Board.
    * Net to create database schema draft.
    * Phors to research Telegram Bot API rate limits.
    * Rey to prepare UI mockup for Kitchen Display.


# Meeting Minutes Log

## Week 8: May 30, 2026 - Project Realignment

**Attending:** Mengly, Roth, Net, Phors, Rey

**Status:** Phase 2 Audit

### Discussion Summary

The team reviewed the current progress of the Telegram Restaurant Ordering Bot project, evaluated the system architecture, and identified areas requiring adjustment before moving into the implementation phase.

### Decisions Made

1. Selected the Restaurant Ordering Bot mockup as the final system design.
2. Reset the Git repository and removed exposed API keys and sensitive configuration files.
3. Confirmed Node.js and Express.js as the backend technology stack.
4. Approved the Enterprise Database Schema and ERD design.
5. Agreed to use MySQL as the primary database management system.
6. Established GitHub Wiki as the central project documentation platform.

### Action Items

| Team Member | Task                                       | Due Date     |
| ----------- | ------------------------------------------ | ------------ |
| Mengly      | Complete GitHub Wiki documentation         | Next Meeting |
| Roth        | Create and organize GitHub Issues          | Next Meeting |
| Net         | Design database tables and relationships   | Next Meeting |
| Phors       | Prepare Telegram Bot integration structure | Next Meeting |
| Rey         | Set up Project Board and link Issues       | Next Meeting |

### Risks Identified

* Delay in Telegram Bot API integration.
* Potential database design changes after user testing.
* Limited time available for integration and testing phases.

### Next Meeting Objectives

1. Review database implementation progress.
2. Demonstrate Telegram Bot prototype.
3. Validate API integration workflow.
4. Review linked GitHub Issues and Project Board status.
5. Assign development tasks for Phase 3.

### Meeting Outcome

The team agreed on the final project direction and development stack. Documentation, database design, and project management tasks were assigned to ensure readiness for implementation in the next sprint.

# Meeting Minutes Log

## Week 9: [Date] - Project Realignment

- **Attending:** LY, ROTH, NET, PHROS, REY
- **Status:** Phase 2 Audit

### Decisions Made:

1. Selected the [Scenario Name] mockup.
2. Reset the repository to remove leaked API keys.
3. Finalized Node.js as the backend language.

### Action Items:

- **LY** to lead service layer implementation (`/services/paymentService.js`)
- **ROTH** to implement async API call with 5000ms timeout
- **NET** to add try/catch error handlers for graceful failure
- **PHROS** to test exception scenarios and verify no crash
- **REY** to finish the Wiki setup and link Issues to Project Board

### Next Meeting:

- **Date:** [Insert next meeting date]
- **Agenda:** Review API integration progress and exception handling tests

# Meeting Minutes Log

## Week 10: [Date] - Project Realignment
* **Attending:** [Mengly], [Roth], [Net],[Phors],[Rey]
* **Status:** Phase 2 Audit
* **Decisions Made:**
    1. Selected the [Scenario Name] mockup.
    2. Reset the repository to remove leaked API keys.
    3. Finalized Node.js as the backend language.
* **Action Items:**
    * [Name] to finish the Wiki setup.
    * [Name] to link the first 3 Issues to the Project Board.

---
*(Add new entries at the top of this page every week)*

# Meeting Minutes Log

## Week 11: [Date] - Project Realignment
* **Attending:** [Mengly], [Roth], [Net],[Phors],[Rey]
* **Status:** Phase 2 Audit
* **Decisions Made:**
    1. Selected the [Scenario Name] mockup.
    2. Reset the repository to remove leaked API keys.
    3. Finalized Node.js as the backend language.
* **Action Items:**
    * [Name] to finish the Wiki setup.
    * [Name] to link the first 3 Issues to the Project Board.

---
*(Add new entries at the top of this page every week)*
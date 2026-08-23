# Supplier Evidence Access Sustainability Assurance Platform
## The Problem
Sustainability assurance depends on evidence that remains discoverable, controlled, and credible across supplier relationships. Teams need a governed process that validates criteria, records approval, confirms custody, and supports a final assurance decision.
## The Solution
This service manages sustainability evidence assurance cases. The owner submits evidence, a reviewer validates the relevant criterion, an authority approves the outcome, the custodian acknowledges custody, and the reviewer assures the completed case.
## Live Demo and Tech Stack
Run `http://localhost:61100/health`. The stack uses Node.js 22, Express 5, atomic JSON persistence, Vitest, and GitHub Actions. The service binds to `0.0.0.0` for LAN operation.
## Local Setup and Run Instructions
```bash
npm install
npm test
env -u PORT node server.mjs
```
## System Documentation
### System Architecture Diagram
```mermaid
flowchart LR
  Owner-->API[Express API]
  Reviewer-->API
  Authority-->API
  Custodian-->API
  API-->Domain[Sustainability service]-->Store[Atomic JSON]
```
### Entity Relationship Diagram
```mermaid
erDiagram
  SUSTAINABILITY_CASE ||--o{ SUSTAINABILITY_EVENT : records
```
### Data Flow Diagram
```mermaid
flowchart TD
  Submit-->ValidateCriteria-->ApproveOutcome-->Acknowledge-->Assure
```
### Use Case Diagram
```mermaid
flowchart LR
  Owner-->Submit[Submit sustainability evidence]
  Reviewer-->Validate[Validate criterion]
  Authority-->Approve[Approve outcome]
  Custodian-->Acknowledge[Acknowledge custody]
  Reviewer-->Assure[Assure case]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant R as Reviewer
  participant A as API
  participant S as Sustainability service
  R->>A: Validate evidence criterion
  A->>S: Validate reviewer and state
  S-->>A: Criteria audit event
```
## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.


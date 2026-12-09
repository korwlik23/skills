# Blueprint Document Templates

Shared contract: `../../../../RULES.md`. Workflow and consistency check: `../SKILL.md`.

Replace everything in `<angle brackets>`, translate headings into the user's language, and
delete sections that do not apply. The rows are examples of the level of detail expected.

## 01 — Product Requirements (`01-prd.md`)

```markdown
# <Product>: Product Requirements

## Problem and Goal
<Who has what problem today, and what improves once this exists.>
Success means: <one to three results that can be measured>

## Users and Roles
| Role | Who they are | What they come to do |
|------|--------------|----------------------|
| Visitor | Not signed in | <…> |
| Customer | <…> | <…> |
| Admin | <…> | <…> |

## Features
### F-01 <Name> (must have / later)
- **Who:** <role>
- **What:** <what they can do, in one or two sentences>
- **Rules:** <limits, prices, conditions>
- **Done when:**
  - <e.g. Given a fully booked slot, a customer cannot select it>

## Out of Scope
- <What this version deliberately does not do>

## Assumptions and Open Questions
- Assumed: <…> (if wrong: <what changes>)
- Open: <…>
```

## 02 — Technical Requirements (`02-trd.md`)

```markdown
# <Product>: Technical Requirements

## Chosen Approach
<One paragraph in plain language, and why it suits this business.>
Alternatives considered: <option and why it was not chosen>

## Stack
| Part | Choice and version | Why | Cost |
|------|--------------------|-----|------|
| Frontend | | | |
| Backend | | | |
| Database | | | |
| Sign-in | | | |
| Hosting | | | |

## External Services
| Service | Used by | Cost and limits | If it is unavailable |
|---------|---------|-----------------|----------------------|
| <payment provider> | F-03 | | <order stays pending; customer can retry> |

## Requirements Beyond Features
- Expected usage: <users, orders, or files per day>
- Devices, browsers, languages: <…>
- Speed, backup, and recovery: <targets that matter here>
- Security and personal data: <…>

## File/Module Layout
| Path | Single responsibility | Features |
|------|-----------------------|----------|

## Environments and Configuration
<Local, staging, production. Names of required environment variables, never values.>
```

## 03 — App Flow (`03-app-flow.md`)

````markdown
# <Product>: App Flow

## Screens
| ID | Screen | Path | Who can open it | Features |
|----|--------|------|-----------------|----------|
| S-01 | Home | `/` | Everyone | F-01 |

## Overview
```mermaid
flowchart LR
  S01[S-01 Home] -->|Book now| S02[S-02 Choose a time]
  S02 -->|Confirm| S03[S-03 Payment]
  S03 -->|Paid| S04[S-04 Booking confirmed]
  S03 -->|Payment failed| S03
```

## Flow: <name> (F-01, F-03)
Starts from: <screen or link>. Ends when: <result>.

| Step | On screen | User does | Success goes to | Otherwise |
|------|-----------|-----------|-----------------|-----------|
| 1 | S-02 | Picks a time | S-03 | Slot just taken: stay, show message, refresh times |

## Cases Every Flow Must Answer
- Not signed in, or not allowed: <where they go, and whether they return afterwards>
- Nothing to show yet: <…>
- Back button, refresh, or double click during a submission: <…>
- Connection lost or session expired: <…>

## Messages Sent Outside the App
| Trigger | Channel | To | Links to |
|---------|---------|----|----------|
````

## 04 — Design Brief (`04-design-brief.md`)

When `ui-ux-pro-max` has saved `design-system/<project-slug>/MASTER.md`, that file owns
exact values. Link to it and summarize here; do not maintain two copies of the tokens.
If it cannot run (it needs Python 3), record the values here and say so.

```markdown
# <Product>: Design Brief

## Direction
- Feeling: <three words> — because <audience and business reason>
- References: <sites or brand assets the user likes, and what to take from each>
- Avoid: <…>
- Source of exact values: <path to MASTER.md, or "this document">

## Foundations
| Item | Value | Used for |
|------|-------|----------|
| Primary color | | Main actions |
| Background / text | | <contrast ratio checked> |
| Success / warning / error | | |
| Heading font | | <supports the product's languages, e.g. Thai> |
| Body font and size | | |
| Spacing, corners, shadows | | |

## Shared Components
<Buttons, forms, cards, navigation, and their hover, focus, disabled, and error states.>

## Screens
### S-01 <Name>
- **Purpose:** <the one thing the user should do here>
- **Content, in order:** <…>
- **Main action:** <button label and destination screen>
- **Phone vs desktop:** <what changes>
- **States:** loading, empty, error, success

## Content and Assets
<Tone of voice. Which photos, logo, and text exist, and who provides the rest.>
```

## 05 — Backend Schema (`05-backend-schema.md`)

````markdown
# <Product>: Backend Schema

## Where Data Lives
| Data | Stored in | Region | Kept for |
|------|-----------|--------|----------|
| <customer details> | | | |
| <uploaded files> | | | |
| <card numbers> | Payment provider only; never in our database | | |

## Entities
```mermaid
erDiagram
  CUSTOMER ||--o{ BOOKING : makes
```

### D-01 <entity> (F-01, F-03)
| Field | Type | Required | Rules | Personal data |
|-------|------|----------|-------|---------------|
| id | uuid | yes | Primary key | no |
| phone | text | yes | Validated format | yes |

- **Relationships and on delete:** <…>
- **Unique rules and indexes:** <and the lookup each index serves>
- **Status values and allowed changes:** <e.g. pending → paid → completed>

## Who Can Do What
R = read, C = create, U = update, D = delete. "own" = only their own records.

| Entity | Visitor | Customer | Admin | Enforced by |
|--------|---------|----------|-------|-------------|
| D-01 | — | R, U own | R, U | <row-level policy or server check> |

- Anything not listed is denied.
- Hiding a button is not access control; the server or database must refuse the request.
- Fields hidden from a role that can read the record: <…>
- How a role is granted, and by whom: <…>

## Server Operations
| Operation | Who | Reads / writes | Must succeed or fail together |
|-----------|-----|----------------|-------------------------------|

## Privacy and Recovery
- Consent, export, and deletion requests: <…>
- Audit log: <which actions are recorded>
- Backups: <frequency and how a restore is tested>
````

## 06 — Implementation Plan (`06-implementation-plan.md`)

Milestones only. `writing-plans` breaks each one into small tasks when it is about to start.
Order by dependency and risk, and make each milestone something the user can try.

```markdown
# <Product>: Implementation Plan

## Order at a Glance
| Milestone | User can try | Features | Depends on |
|-----------|--------------|----------|------------|
| M-1 | <…> | F-01 | — |

## M-1 <Name>
- **Builds:** F-01, screens S-01 and S-02, data D-01
- **Files/modules:** <from the TRD layout>
- **Needed from the user first:** <accounts, content, decisions>
- **Done when:** <acceptance criteria from the PRD, plus access rules tested per role>
- **Main risk:** <and how it is checked early>

## Before Launch
- <Backups, monitoring, domain, legal pages, real payment test, rollback>

## Coverage
| Feature | Screens | Data | Milestone |
|---------|---------|------|-----------|
| F-01 | S-01, S-02 | D-01 | M-1 |

## Later
- <Features marked "later" in the PRD>
```

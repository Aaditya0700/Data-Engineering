# MarketPulse — Architecture and Implementation Plan

> **Project type:** Full-stack B2B SaaS application  
> **Category:** Sales and Marketing Intelligence  
> **Inspired by:** Demandbase (educational implementation; not a commercial-product replica)  
> **Primary stack:** MongoDB, Express.js, React.js, Node.js (MERN)

MarketPulse helps a business organize potential customer companies, manage contacts and sales leads, record engagement on a demonstration website, calculate buying-intent scores, target accounts through marketing campaigns, and monitor sales and marketing performance.

This document contains the detailed architecture, domain model, API outline, security and reliability considerations, and phased implementation roadmap for MarketPulse. It is a proposed design blueprint; the modules described here are not claimed to be implemented yet.

For a concise project overview, see the [MarketPulse README](./README.md). This file is the single source of truth for the complete proposed architecture, including system design, components, data model, UML diagrams, workflows, deployment, security, and implementation planning.

---

## 1. Problem and objectives

A B2B company may have many prospective customers but little visibility into which companies are actively researching its products. MarketPulse provides a shared workspace to:

- Maintain company/account records and their contacts.
- Manage sales leads, ownership, stages, notes, and follow-ups.
- Record activity on a separate demonstration business website.
- Calculate and classify account buying intent from recorded activity.
- Build marketing campaigns around account attributes and intent.
- Report on pipeline, conversions, campaign results, and team activity.
- Notify relevant users about important events and assigned work.

**Core business loop:**

`Capture activity → Store events → Calculate intent → Prioritize accounts → Follow up → Measure outcomes`

## 2. System architecture

MarketPulse is organized as a React client, an Express/Node API, a MongoDB database, and a separate demonstration website that sends tracking events to the API.

```mermaid
flowchart TB
    subgraph Clients
      MP[MarketPulse React Dashboard]
      DEMO[Demo ERP Website]
    end
    subgraph Server[Node.js + Express Backend]
      API[REST API]
      AUTH[Authentication and RBAC]
      SERVICES[Business Services]
      INTENT[Intent Scoring Service]
      ANALYTICS[Analytics Service]
      SOCKET[Socket.IO]
    end
    DB[(MongoDB)]
    MP -->|HTTPS JSON requests| API
    DEMO -->|Tracking events| API
    API --> AUTH
    AUTH --> SERVICES
    SERVICES --> INTENT
    SERVICES --> ANALYTICS
    SERVICES <--> DB
    SERVICES --> SOCKET
    SOCKET -->|Authorized real-time events| MP
```

### Request lifecycle

1. A user performs an action in the React dashboard.
2. Axios sends an HTTP request to an Express route.
3. Authentication middleware validates the session/token.
4. Authorization and validation middleware check permissions and input.
5. The controller coordinates the request with a service.
6. The service applies business rules and uses Mongoose models.
7. MongoDB persists or retrieves the data.
8. Express returns a consistent JSON response and HTTP status.
9. React updates the interface.

Routes should define endpoints, controllers should handle HTTP concerns, and services should contain reusable business logic.

## 3. Applications and responsibilities

The repository/project should contain three separately runnable applications:

| Application | Responsibility |
|---|---|
| `frontend/` | Internal MarketPulse dashboard used by Admin, Sales, and Marketing users |
| `backend/` | Authentication, APIs, data access, scoring, analytics, and notifications |
| `demo-website/` | Fictional ERP product website used to generate visitor activity |

The demonstration site is intentionally separate from the internal dashboard. It contains Home, Product, Pricing, About, Contact, and Brochure pages. For this educational project, visitors can be associated with a company through a test identity or demonstration form. Anonymous company identification, IP-based enrichment, and commercial-grade visitor deanonymization are out of scope.

## 4. User roles and access control

| Role | Main permissions |
|---|---|
| Admin | Manage users and roles; access system-wide records, settings, and analytics |
| Sales Manager | View team accounts and leads, assign work, and monitor sales performance |
| Sales Representative | Access assigned accounts/leads, update lead progress, record notes, and manage follow-ups |
| Marketing Manager | Create campaigns, define target audiences, and view marketing performance |

### Authorization flow

```mermaid
sequenceDiagram
  participant U as User
  participant C as React Client
  participant A as Express API
  participant M as Middleware
  participant D as MongoDB
  U->>C: Sign in
  C->>A: POST /api/auth/login
  A->>D: Find user
  D-->>A: User record
  A-->>C: Session/token response
  C->>A: Request protected resource
  A->>M: Verify identity and role
  M-->>A: Allow or reject
  A-->>C: Resource or 401/403
```

Password hashes are stored using bcrypt; plain-text passwords must never be stored. JWT/session handling must be implemented securely, with expiration and logout/revocation strategy documented. Prefer secure, HTTP-only cookies for browser sessions where appropriate. Frontend route guards improve navigation but do not replace backend authorization. Every sensitive API must enforce role permissions and record-level ownership/scope.

## 5. Data model

The initial design uses nine MongoDB collections. References use Mongoose ObjectIds; timestamps and schema validation should be enabled.

### Collections

| Collection | Purpose | Important fields |
|---|---|---|
| `Users` | Internal users and roles | name, email, passwordHash, role, isActive |
| `Companies` | Target business accounts | name, website, industry, location, employeeCount, annualRevenue, companySize, status, intentScore, intentLevel |
| `Contacts` | People at companies | companyId, firstName, lastName, email, phone, designation |
| `Leads` | Sales opportunities | companyId, contactId, assignedTo, status, estimatedValue, notes |
| `Activities` | Website and engagement events | eventId, companyId, visitorId, sessionId, eventType, page, metadata, occurredAt |
| `Campaigns` | Marketing campaigns and audience rules | name, description, targetIndustry, targetLocation, minimumIntentScore, companySizes, startDate, endDate, status, createdBy |
| `CampaignAccounts` | Campaign-to-company association | campaignId, companyId, addedAt, engagementSummary |
| `Tasks` | Follow-up work | title, assignedTo, companyId, leadId, dueDate, status |
| `Notifications` | Persistent user alerts | userId, type, message, relatedEntity, isRead, createdAt |

### Relationship diagram

```mermaid
erDiagram
  USERS ||--o{ LEADS : assigned_to
  USERS ||--o{ TASKS : assigned_to
  USERS ||--o{ CAMPAIGNS : creates
  USERS ||--o{ NOTIFICATIONS : receives
  COMPANIES ||--o{ CONTACTS : has
  COMPANIES ||--o{ LEADS : generates
  COMPANIES ||--o{ ACTIVITIES : records
  COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : targeted_in
  CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : includes
  CONTACTS ||--o{ LEADS : associated_with
  LEADS ||--o{ TASKS : followed_up_by
  COMPANIES ||--o{ TASKS : associated_with
```

### UML class diagram

The following class diagram represents the planned domain model. It is a design artifact, not a claim that these classes or collections have already been implemented.

```mermaid
classDiagram
    direction LR

    class User {
        +ObjectId _id
        +String name
        +String email
        +String passwordHash
        +Role role
        +Boolean isActive
    }
    class Company {
        +ObjectId _id
        +String name
        +String website
        +String industry
        +String location
        +Number employeeCount
        +String companySize
        +Number intentScore
        +String intentLevel
    }
    class Contact {
        +ObjectId _id
        +ObjectId companyId
        +String firstName
        +String lastName
        +String email
        +String phone
        +String designation
    }
    class Lead {
        +ObjectId _id
        +ObjectId companyId
        +ObjectId contactId
        +ObjectId assignedTo
        +String status
        +Number estimatedValue
        +String notes
    }
    class Activity {
        +ObjectId _id
        +String eventId
        +ObjectId companyId
        +String visitorId
        +String sessionId
        +String eventType
        +String page
        +Date occurredAt
    }
    class Campaign {
        +ObjectId _id
        +String name
        +String targetIndustry
        +String targetLocation
        +Number minimumIntentScore
        +Date startDate
        +Date endDate
        +String status
        +ObjectId createdBy
    }
    class CampaignAccount {
        +ObjectId _id
        +ObjectId campaignId
        +ObjectId companyId
        +Date addedAt
        +String engagementSummary
    }
    class Task {
        +ObjectId _id
        +String title
        +ObjectId assignedTo
        +ObjectId companyId
        +ObjectId leadId
        +Date dueDate
        +String status
    }
    class Notification {
        +ObjectId _id
        +ObjectId userId
        +String type
        +String message
        +String relatedEntity
        +Boolean isRead
        +Date createdAt
    }
    class Role {
        <<enumeration>>
        Admin
        SalesManager
        SalesRepresentative
        MarketingManager
    }

    User --> Role : has
    User "1" --> "0..*" Lead : assigned leads
    User "1" --> "0..*" Task : assigned tasks
    User "1" --> "0..*" Campaign : creates
    User "1" --> "0..*" Notification : receives
    Company "1" --> "0..*" Contact : has
    Company "1" --> "0..*" Lead : generates
    Company "1" --> "0..*" Activity : records
    Company "1" --> "0..*" Task : associated tasks
    Contact "0..1" --> "0..*" Lead : associated with
    Lead "0..1" --> "0..*" Task : follow-up tasks
    Campaign "1" --> "0..*" CampaignAccount : includes
    Company "1" --> "0..*" CampaignAccount : targeted in
```

The attributes shown are core planned fields. Mongoose schemas may add timestamps, validation fields, metadata, and indexes as implementation proceeds.

### Relationship notes

- One company can have many contacts, leads, activities, and tasks.
- A lead references a company, optionally a contact, and an assigned user.
- Campaigns and companies have a many-to-many relationship through `CampaignAccounts`.
- Tasks can be associated with a company and/or lead and assigned to a user.
- Notifications belong to a recipient user and may reference a related record.

### Indexing and data integrity

Add indexes based on actual query patterns, including:

- Unique normalized user email.
- Company name and common company filters (industry, location, companySize, status, intentScore).
- Contact companyId and normalized email where appropriate.
- Lead assignedTo, companyId, status, and createdAt.
- Unique Activity `eventId` to make event ingestion idempotent.
- Activity companyId + occurredAt for account timelines.
- Unique CampaignAccounts pair (campaignId, companyId).
- Task assignedTo + status + dueDate.
- Notification userId + isRead + createdAt.

Validate ObjectIds and referenced-record ownership before writes. Define deletion/archive behaviour explicitly so removing a company does not leave confusing orphan records.

## 6. Website activity tracking

The demonstration website uses a small tracking client to send events to the backend. A sample event:

```json
{
  "eventId": "evt-unique-123",
  "visitorId": "visitor-101",
  "sessionId": "session-501",
  "companyId": "company-object-id",
  "eventType": "PRICING_PAGE_VISIT",
  "page": "/pricing",
  "occurredAt": "2026-12-08T10:00:00.000Z",
  "metadata": {}
}
```

Endpoint:

```http
POST /api/activities
```

The backend validates allowed event types, validates the demonstration identity/company association, stores the event, and invokes the intent-scoring service. The client must not be trusted to submit an arbitrary company identity or score. Use a controlled demo identity/token or server-validated form association.

### Tracked events and initial points

| Event | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

A repeated visit must have a precise definition (for example, a qualifying new session within a defined window). Apply the repeat-visit bonus according to that rule, not on every page event.

## 7. Buying-intent scoring engine

Scoring is deterministic backend business logic, not an AI-generated prediction.

1. Validate the event and check its unique `eventId`.
2. Reject or safely acknowledge an event already processed.
3. Persist the activity.
4. Determine the event's eligible points.
5. Apply the repeated-visit rule, if applicable.
6. Recalculate the account score using the defined scoring window/rules.
7. Cap the score at 100.
8. Set the intent classification.
9. Persist the updated company score and any score-change metadata.
10. If the account newly enters High Intent, create a notification and emit it to authorized users.

```javascript
const score = Math.min(totalPoints, 100);

const intentLevel =
  score >= 70 ? "High" :
  score >= 40 ? "Medium" :
  "Low";
```

| Score | Classification |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

The implementation must decide whether scores are lifetime totals or use a rolling time window. Document that choice and use the same rule in company detail views and analytics. Unique event IDs prevent duplicate delivery from awarding points twice.

## 8. Campaign workflow

A Marketing Manager creates a campaign with audience conditions, such as:

```json
{
  "name": "Jewellery ERP Campaign",
  "targetIndustry": "Jewellery",
  "targetLocation": "India",
  "minimumIntentScore": 60,
  "companySizes": ["Medium", "Large"],
  "status": "Active"
}
```

The campaign service validates the criteria, queries matching companies, and stores campaign membership in `CampaignAccounts`. Audience membership should be refreshable as company data changes. Campaign analytics can record targeted companies, targeted contacts, enquiries, converted leads, and conversion rate. Email delivery and advertising integrations are not required; engagement can be simulated or captured on the demo website.

## 9. Analytics dashboard

Dashboard metrics must come from backend queries, not hardcoded frontend values.

Endpoint:

```http
GET /api/analytics/dashboard
```

Required metrics:

- Total companies, contacts, and leads.
- High-intent accounts.
- Active campaigns.
- Converted leads and conversion rate.
- Revenue pipeline from open opportunities with an `estimatedValue`.

Required charts:

1. Leads by status.
2. Companies by industry.
3. Monthly lead generation.
4. Campaign performance.
5. High-intent companies.
6. Sales representative performance.

Use MongoDB aggregation pipelines for grouped counts, trends, and totals. Define date ranges and denominators consistently. Scope results according to the requesting user's role and team permissions. The React dashboard can render results with Recharts.

## 10. Tasks and real-time notifications

Tasks support Pending, In Progress, Completed, and Overdue states. Overdue should be derived from an incomplete task's due date (or updated by a scheduled process), rather than being treated as an arbitrary user-selected state.

Persist notifications in MongoDB. Socket.IO delivers newly created notifications to authenticated users in authorized rooms. On reconnect, the client fetches notification history from the API; Socket.IO is delivery, not permanent storage.

Notification triggers include:

- A company newly reaches High Intent.
- A lead is assigned.
- A lead changes stage.
- A task approaches its due date or becomes overdue.
- A campaign reaches a configured target.

Authenticate Socket.IO connections and enforce recipient/room authorization. Do not broadcast private account or lead information to every connected client.

## 11. REST API outline

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register/administratively provision a user |
| POST | `/api/auth/login` | Authenticate |
| POST | `/api/auth/logout` | End session |
| GET | `/api/auth/me` | Current user |
| GET/POST | `/api/users` | List/create users (role restricted) |
| GET/POST | `/api/companies` | List/create companies |
| GET/PUT/DELETE | `/api/companies/:id` | Read/update/archive company |
| GET/POST | `/api/contacts` | List/create contacts |
| PUT/DELETE | `/api/contacts/:id` | Update/delete contact |
| GET/POST | `/api/leads` | List/create leads |
| GET/PUT | `/api/leads/:id` | Read/update lead |
| POST | `/api/activities` | Record tracking event |
| GET | `/api/activities` | Query activity history |
| GET/POST | `/api/campaigns` | List/create campaigns |
| GET/PUT | `/api/campaigns/:id` | Read/update campaign |
| POST | `/api/campaigns/:id/accounts/refresh` | Recalculate target accounts |
| GET/POST | `/api/tasks` | List/create tasks |
| PUT | `/api/tasks/:id` | Update task |
| GET | `/api/notifications` | List current user's notifications |
| PATCH | `/api/notifications/:id/read` | Mark notification read |
| GET | `/api/analytics/dashboard` | Dashboard metrics |

Use server-side filtering, sorting, and pagination. Example:

```http
GET /api/companies?page=1&limit=10&industry=Jewellery&sort=intentScore
```

Return consistent response shapes and appropriate status codes (400 validation error, 401 unauthenticated, 403 forbidden, 404 missing resource, 409 conflict, 500 unexpected server error).

## 12. Backend folder structure

```text
backend/
├── config/          # Database and Socket.IO setup
├── models/          # Mongoose schemas
├── routes/          # API route definitions
├── controllers/     # HTTP request/response handlers
├── services/        # Business logic
├── middleware/      # Auth, RBAC, validation, errors
├── validators/      # Request schemas
├── utils/           # Shared helpers
├── app.js
├── server.js
└── .env
```

Suggested services include `activityService`, `intentScoringService`, `campaignService`, `analyticsService`, `notificationService`, and `taskService`.

## 13. Frontend folder structure

```text
frontend/
└── src/
    ├── assets/
    ├── components/
    │   ├── common/
    │   ├── dashboard/
    │   ├── companies/
    │   ├── contacts/
    │   ├── leads/
    │   ├── campaigns/
    │   └── notifications/
    ├── pages/
    ├── context/       # AuthContext
    ├── hooks/
    ├── services/      # Axios API clients
    ├── routes/        # AppRoutes and ProtectedRoute
    ├── layouts/
    ├── App.jsx
    └── main.jsx
```

Use reusable components, React Router, Axios, Tailwind CSS, Recharts, and Socket.IO Client. Forms need validation, loading states, useful error messages, and success feedback.

## 14. Technology stack

| Layer | Technology |
|---|---|
| Frontend | React.js + Vite |
| Language | JavaScript |
| Styling | Tailwind CSS |
| Routing | React Router |
| API client | Axios |
| Backend | Node.js + Express.js |
| Database/ODM | MongoDB + Mongoose |
| Authentication | JWT/session strategy + bcrypt |
| Charts | Recharts |
| Real-time | Socket.IO |
| File uploads | Multer, if required |
| API testing | Postman |
| Version control | Git + GitHub |
| Deployment | Vercel for frontend; Render or equivalent for API |

Gemini or another LLM may be integrated later for optional company summaries, sales assistance, natural-language search, and campaign copy. AI is not required for the initial deterministic intent score.

## 15. Security, reliability, and performance

- Hash passwords with bcrypt; never return password hashes from APIs.
- Keep secrets in environment variables and commit only an `.env.example`.
- Enforce authentication, role permissions, and record-level access on the server.
- Validate and sanitize request data; validate ObjectIds and referenced records.
- Configure CORS narrowly, use HTTPS in deployment, and add rate limiting.
- Use secure cookie settings or a carefully designed token-storage strategy.
- Implement centralized error handling and avoid leaking stack traces/secrets.
- Use database indexes, server-side pagination, and bounded analytics queries.
- Make event ingestion idempotent using unique event IDs.
- Handle missing records, duplicate requests, and disconnected Socket.IO clients.
- Add audit-friendly timestamps and consider tracking important lead-stage changes.

## 16. Development and implementation roadmap

Build in dependency order. Each phase should be tested before moving on.

| Phase | Work | Completion criteria |
|---|---|---|
| 1. Planning | Confirm workflows, wireframes, schemas, indexes, permissions | Architecture and database design reviewed |
| 2. Foundation | Set up frontend/backend, MongoDB connection, environment config | Both apps run and API health check succeeds |
| 3. Authentication | Registration/provisioning, login, logout, protected APIs, RBAC | Role and unauthorized-access tests pass |
| 4. Companies and contacts | Schemas, CRUD, relationships, search, filters, pagination | UI and APIs work with persisted data |
| 5. Leads | Pipeline stages, assignment, notes, estimated value | Sales workflow works by role |
| 6. Tracking | Demo ERP site, visitor/session IDs, tracking events | Events appear in company activity timeline |
| 7. Intent engine | Scoring, repeat-visit rule, idempotency, classification | Known event scenarios produce expected scores |
| 8. Campaigns | Campaign CRUD, audience rules, account membership | Matching companies and campaign metrics are correct |
| 9. Analytics | Aggregations, KPI cards, charts, role scoping | Dashboard reflects database changes |
| 10. Tasks and notifications | Task workflow, persistent alerts, Socket.IO | Assigned users receive and retain notifications |
| 11. QA and deployment | Integration tests, security checks, deployment, docs | End-to-end demo works in deployed environment |

### Suggested build order in more detail

**Milestone 1 — Planning**
- Finalize user journeys and role-permission matrix.
- Create wireframes for dashboard, company detail, lead pipeline, campaign detail, and task pages.
- Finalize Mongoose schema fields, relationships, validation, and indexes.

**Milestone 2 — Foundation and authentication**
- Initialize Vite React app and Express server.
- Connect local MongoDB or MongoDB Atlas.
- Add centralized error handling and health endpoint.
- Implement password hashing, authentication, and backend RBAC.

**Milestone 3 — Core CRM**
- Build company and contact CRUD.
- Add lead creation, assignment, stages, notes, and follow-ups.
- Add server-side search, filters, sorting, and pagination.

**Milestone 4 — Activity and intent**
- Build the demo ERP website.
- Add event tracking and a controlled test-company association.
- Store activity events and implement idempotent scoring.
- Show score breakdown and activity timeline on company details.

**Milestone 5 — Marketing and reporting**
- Build campaign creation and audience filters.
- Persist campaign-account associations.
- Implement aggregation-backed analytics and charts.

**Milestone 6 — Operations**
- Build tasks and persistent notifications.
- Add authenticated Socket.IO delivery.
- Add scheduled reminders for upcoming/overdue tasks.

**Milestone 7 — Quality and release**
- Test APIs in Postman and add automated tests for critical services.
- Test all role boundaries and event deduplication.
- Deploy frontend, API, and database.
- Document setup, environment variables, APIs, and demo steps.

## 17. Testing checklist

- [ ] Registration/login validation and password hashing.
- [ ] Missing, invalid, expired, and unauthorized sessions.
- [ ] Each role's allowed and forbidden operations.
- [ ] Company/contact/lead CRUD and reference validation.
- [ ] Search, filtering, sorting, and pagination.
- [ ] Activity event validation and company association.
- [ ] Duplicate event delivery does not award points twice.
- [ ] Intent score cap and all classification boundaries.
- [ ] Repeated-visit rule behaves as documented.
- [ ] Campaign audience filters and membership refresh.
- [ ] Analytics totals, date ranges, and role scoping.
- [ ] Task assignment, completion, and overdue behaviour.
- [ ] Notification persistence, read state, and Socket.IO authorization.
- [ ] Frontend loading, empty, success, and error states.

## 18. Final deliverables

- Source code for frontend, backend, and demonstration website.
- README with installation and run instructions.
- Database schema/relationship diagram.
- API documentation and Postman collection.
- `.env.example` with placeholders only.
- Screenshots and deployed application URL.
- Project walkthrough/demo video.
- Tests for authentication, scoring, authorization, and core workflows.

## 19. End-to-end demonstration scenario

1. Admin creates users and adds a jewellery company.
2. A contact and sales lead are associated with that company.
3. A visitor uses the ERP demo website with a test company identity.
4. The tracking client sends page-view, pricing, brochure, or enquiry events.
5. The backend stores events and recalculates buying intent.
6. A high-intent transition creates a persistent notification.
7. A sales representative receives the notification, creates a follow-up task, and updates the lead.
8. Marketing creates a campaign targeting companies that match industry, location, size, and intent conditions.
9. Managers review lead, campaign, and conversion analytics.

**Build. Analyze. Prioritize. Convert.**


---

## 20. Component-level architecture

The backend is a modular monolith: each business capability has a clear responsibility and communicates through service interfaces inside one Node.js/Express application. These are logical modules, not separately deployed microservices.

### Component interaction diagram

```mermaid
flowchart TB
    DASH[React Dashboard]
    DEMO[Demo ERP Website]
    subgraph API["Express API application"]
      ROUTES[Routes]
      MW[Authentication / RBAC / Validation]
      CTRL[Controllers]
      subgraph DOMAIN["Business modules"]
        AUTH[Authentication and User Module]
        CRM[CRM Module\nCompanies / Contacts / Leads]
        TRACK[Activity Tracking Module]
        SCORE[Intent Scoring Module]
        CAMP[Campaign Module]
        TASKS[Tasks Module]
        NOTIFY[Notification Module]
        ANALYTICS[Analytics Module]
      end
      SOCKET[Socket.IO Gateway]
    end
    DB[(MongoDB)]
    DASH -->|REST requests| ROUTES
    DEMO -->|Tracking event| ROUTES
    ROUTES --> MW --> CTRL
    CTRL --> AUTH
    CTRL --> CRM
    CTRL --> TRACK
    CTRL --> CAMP
    CTRL --> TASKS
    CTRL --> NOTIFY
    CTRL --> ANALYTICS
    TRACK --> SCORE
    SCORE --> NOTIFY
    TASKS --> NOTIFY
    NOTIFY --> SOCKET
    AUTH <--> DB
    CRM <--> DB
    TRACK <--> DB
    SCORE <--> DB
    CAMP <--> DB
    TASKS <--> DB
    NOTIFY <--> DB
    ANALYTICS --> DB
    SOCKET -->|Authorized live events| DASH
```

### Module responsibilities and boundaries

| Module | Main responsibility | Data owned or accessed |
|---|---|---|
| Authentication and User | Login, logout, current-user identity, user administration, role checks | Users |
| CRM | Company, contact, lead CRUD; ownership, assignment, pipeline stages | Companies, Contacts, Leads |
| Activity Tracking | Validate demo events, verify demo identity, deduplicate and persist events | Activities, Companies |
| Intent Scoring | Apply event points, repeat-visit policy, score cap and intent classification | Activities, Companies |
| Campaign | Campaign CRUD, audience criteria, target-account membership and refresh | Campaigns, CampaignAccounts, Companies |
| Analytics | Aggregate KPIs, trends, pipeline and campaign metrics with role scoping | Read access across relevant collections |
| Tasks | Create, assign, update and calculate overdue follow-ups | Tasks, Users, Companies, Leads |
| Notifications | Persist alerts, mark read, select authorized recipients | Notifications, Users |
| Socket.IO Gateway | Authenticate live connections and emit events to authorized user rooms | Uses authenticated identity; no separate persistent store |

### Backend request layering

```mermaid
flowchart LR
    CLIENT[React Client] --> ROUTE[Route]
    ROUTE --> MIDDLEWARE[Auth / RBAC / Validation]
    MIDDLEWARE --> CONTROLLER[Controller]
    CONTROLLER --> SERVICE[Service]
    SERVICE --> MODEL[Mongoose Model]
    MODEL --> DATABASE[(MongoDB)]
    SERVICE --> CONTROLLER
    CONTROLLER --> RESPONSE[JSON Response]
```

- **Routes** map HTTP methods and paths to controller functions.
- **Middleware** authenticates the caller, checks role and record scope, validates inputs, and handles cross-cutting concerns.
- **Controllers** translate HTTP requests into service calls and format responses; they should not contain complex business rules.
- **Services** implement business rules and coordinate related data operations.
- **Models** define Mongoose schemas, validation, references, and indexes.
- **Socket.IO** is an outbound real-time delivery mechanism; MongoDB remains the source of truth for notifications.

### Suggested backend module structure

This is a logical organization for the planned backend. It can be adapted to the implementation without changing the architecture:

```text
backend/src/
├── config/
├── models/
├── routes/
├── controllers/
├── services/
│   ├── authService.js
│   ├── companyService.js
│   ├── contactService.js
│   ├── leadService.js
│   ├── activityService.js
│   ├── intentScoringService.js
│   ├── campaignService.js
│   ├── analyticsService.js
│   ├── taskService.js
│   └── notificationService.js
├── middleware/
├── validators/
├── sockets/
├── utils/
├── app.js
└── server.js
```

## 21. Detailed interaction sequences

### Dashboard API request

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as React Dashboard
    participant API as Express API
    participant MW as Auth / RBAC / Validation
    participant S as Business Service
    participant DB as MongoDB
    User->>UI: Perform action
    UI->>API: HTTP request with credentials
    API->>MW: Verify identity, role, input and scope
    MW-->>API: Authorized request
    API->>S: Invoke service method
    S->>DB: Read or write documents
    DB-->>S: Query result
    S-->>API: Business result
    API-->>UI: JSON response and HTTP status
    UI-->>User: Updated screen
```

### Website activity, scoring and notification

```mermaid
sequenceDiagram
    autonumber
    actor Visitor
    participant Site as Demo ERP Website
    participant API as Express API
    participant Activity as Activity Service
    participant DB as MongoDB
    participant Score as Intent Scoring Service
    participant Notify as Notification Service
    participant Socket as Socket.IO
    participant Dash as Dashboard
    Visitor->>Site: View product or pricing page
    Site->>API: POST /api/activities
    API->>Activity: Validate event and demo identity
    Activity->>DB: Check unique eventId
    alt Event already processed
        DB-->>Activity: Existing event
        Activity-->>API: Duplicate acknowledged
        API-->>Site: Success response
    else New event
        Activity->>DB: Insert activity
        Activity->>Score: Recalculate company intent
        Score->>DB: Read eligible events and update company
        DB-->>Score: Updated company
        opt Account newly reaches High Intent
            Score->>Notify: Create alert
            Notify->>DB: Persist notification
            Notify->>Socket: Emit to authorized user room
            Socket-->>Dash: Real-time alert
        end
        Activity-->>API: Event accepted
        API-->>Site: Success response
    end
```

### Campaign audience selection

```mermaid
sequenceDiagram
    autonumber
    actor Marketer
    participant UI as Dashboard
    participant API as Express API
    participant Auth as Auth and RBAC
    participant Campaign as Campaign Service
    participant DB as MongoDB
    Marketer->>UI: Create campaign and targeting rules
    UI->>API: POST /api/campaigns
    API->>Auth: Verify role and request
    Auth-->>API: Authorized
    API->>Campaign: Validate and create campaign
    Campaign->>DB: Save campaign
    Campaign->>DB: Find matching companies
    Campaign->>DB: Upsert CampaignAccounts membership
    DB-->>Campaign: Audience results
    Campaign-->>API: Campaign and audience summary
    API-->>UI: JSON response
    UI-->>Marketer: Display target accounts
```

## 22. Deployment architecture

The initial deployment keeps the dashboard, demo website, API, and database as separate logical services. The API and Socket.IO gateway can run in the same Node.js deployment.

```mermaid
flowchart TB
    BROWSER[User Browser]
    subgraph WEB["Web hosting"]
      FRONTEND[MarketPulse Dashboard]
      DEMO[Demo ERP Website]
    end
    subgraph APP["Application hosting"]
      API[Node.js + Express API]
      IO[Socket.IO Gateway]
    end
    DB[(MongoDB Atlas or managed MongoDB)]
    BROWSER --> FRONTEND
    BROWSER --> DEMO
    FRONTEND -->|HTTPS REST and Socket.IO| API
    DEMO -->|HTTPS tracking API| API
    API <--> DB
    API --- IO
```

### Environment and deployment responsibilities

- The dashboard and demo website receive the API base URL through environment configuration.
- The backend receives database connection details, authentication secrets, allowed client origins, and runtime configuration through environment variables.
- Production secrets belong in the hosting provider's secret manager or environment settings, never in Git.
- Development and production should use separate database credentials and environments.
- The proposed hosting options are Vercel for client applications and Render or an equivalent platform for the API; provider selection is deferred until deployment.

## 23. Observability and operational requirements

The initial implementation should provide:

- A health endpoint that reports API status and database connectivity.
- Structured server logs for request failures and important business events.
- Request correlation information for troubleshooting.
- Logs that exclude passwords, tokens, and sensitive request payloads.
- Monitoring for API availability, response times, and database connectivity.
- Audit-friendly timestamps for entities and important lead-stage changes.

## 24. Key architecture decisions

| Decision | Reason |
|---|---|
| Modular monolith backend | Simple initial deployment while retaining clear module boundaries |
| Separate dashboard and demo website | Separates internal business workflows from visitor-facing tracking |
| MongoDB with Mongoose | Consistent with the MERN stack and planned document relationships |
| REST for standard operations | Simple request/response contract for CRUD and reporting |
| Socket.IO for live notifications | Immediate delivery while MongoDB retains notification history |
| Deterministic intent scoring | Transparent, testable and explainable initial business logic |
| CampaignAccounts junction collection | Models many-to-many campaign/company membership |
| Controlled demo identity | Demonstrates activity tracking without claiming anonymous visitor deanonymization |

## 25. Architecture review checklist

- [ ] The three application boundaries and their responsibilities are clear.
- [ ] Dashboard request layering and backend module boundaries are defined.
- [ ] Activity ingestion, duplicate-event handling and scoring are defined.
- [ ] Intent classification and high-intent notification flow are defined.
- [ ] Collections, class model and relationships are documented.
- [ ] Authentication, RBAC and record-level authorization are enforced server-side.
- [ ] REST and Socket.IO responsibilities are separated.
- [ ] Deployment configuration and secret handling are defined.
- [ ] Performance improvements are prioritized based on measured need.


---

*Implementation note: This is a proposed architecture and plan. Update this document as design decisions are finalized and features are implemented; do not mark a milestone complete until it has been tested.*

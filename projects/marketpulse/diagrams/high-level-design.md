# MarketPulse — High-Level Design (HLD)

> **Status:** Proposed design  
> **System:** MarketPulse — B2B Sales & Marketing Intelligence platform  
> **Architecture style:** Modular monolith with separately deployed client applications  
> **Primary stack:** React, Node.js, Express.js, MongoDB, Mongoose, Socket.IO

This document explains the major building blocks of MarketPulse, their responsibilities, communication paths, and key design decisions. It complements the [overall architecture and implementation plan](../README.md) and the [UML class diagram](./class-diagram.md).

The HLD describes the intended system. It does not imply that the application has already been implemented or deployed.

---

## 1. Purpose and scope

MarketPulse gives internal sales and marketing teams one place to manage business accounts, contacts, leads, campaigns, website engagement, buying intent, tasks, and analytics.

The initial system has three applications:

| Application | Main responsibility |
|---|---|
| MarketPulse Dashboard | Internal user interface for Admin, Sales Manager, Sales Representative, and Marketing Manager |
| MarketPulse API | Authentication, authorization, business workflows, persistence, scoring, analytics, and notifications |
| Demo ERP Website | Public-facing fictional product website that produces controlled visitor activity for demonstration |

### In scope

- Role-based internal access.
- Company, contact, and lead management.
- Website activity collection from a controlled demo website.
- Deterministic account intent scoring.
- Campaign creation and target-account selection.
- Dashboard analytics.
- Tasks and persistent notifications with real-time delivery.

### Out of scope for the initial version

- Commercial-grade anonymous visitor identification or IP-based company deanonymization.
- External advertising and email-delivery integrations.
- Distributed microservices, event streaming infrastructure, and complex data warehouse pipelines.
- AI-generated intent scores. The initial scoring rules are deterministic and transparent.

## 2. Architecture overview

MarketPulse uses a **modular monolith** for its backend. Business capabilities are separated into modules/services inside one Node.js application and deployed as one API service initially. This keeps development and deployment manageable while maintaining clear module boundaries.

The dashboard and demo website are separate React applications. Both communicate with the backend over HTTPS. The dashboard additionally uses Socket.IO for authenticated real-time notifications.

~~~mermaid
flowchart TB
    subgraph Users
      ADMIN[Admin]
      SALES[Sales Manager / Representative]
      MARKETING[Marketing Manager]
      VISITOR[Demo Website Visitor]
    end

    subgraph Client_Applications["Client applications"]
      DASH[MarketPulse Dashboard\nReact + Vite]
      DEMO[Demo ERP Website\nReact or web client]
    end

    subgraph Backend["MarketPulse Backend — Node.js + Express"]
      direction TB
      API[REST API / Route Layer]
      MW[Authentication, RBAC\nValidation and Error Middleware]
      subgraph Modules["Business modules"]
        USER[User and Access Module]
        CRM[Companies, Contacts\nand Leads Module]
        TRACK[Activity Tracking Module]
        INTENT[Intent Scoring Module]
        CAMPAIGN[Campaign Module]
        TASK[Tasks and Notifications Module]
        ANALYTICS[Analytics Module]
      end
      REALTIME[Socket.IO Gateway]
    end

    DB[(MongoDB)]
    ADMIN --> DASH
    SALES --> DASH
    MARKETING --> DASH
    VISITOR --> DEMO
    DASH -->|HTTPS REST| API
    DEMO -->|HTTPS event submission| API
    API --> MW
    MW --> USER
    MW --> CRM
    MW --> TRACK
    MW --> CAMPAIGN
    MW --> TASK
    MW --> ANALYTICS
    TRACK --> INTENT
    INTENT --> TASK
    CRM --> DB
    USER --> DB
    TRACK --> DB
    INTENT --> DB
    CAMPAIGN --> DB
    TASK --> DB
    ANALYTICS --> DB
    TASK --> REALTIME
    REALTIME -->|Authorized live alerts| DASH
~~~

## 3. Major component responsibilities

| Component | Responsibility |
|---|---|
| React Dashboard | Displays role-specific pages, forms, tables, charts, account timelines, tasks, and notifications |
| Demo ERP Website | Presents fictional product pages and sends tracking events using a controlled demo identity |
| REST API Layer | Exposes HTTP endpoints and maps requests to backend modules |
| Authentication Middleware | Validates the user's session or token and attaches trusted identity to the request |
| RBAC Middleware | Checks role permissions and record/team scope before protected operations |
| Validation Layer | Validates request bodies, query parameters, identifiers, and allowed event types |
| CRM Module | Manages companies, contacts, leads, assignments, and lead stages |
| Activity Tracking Module | Validates and stores demo website activity; prevents duplicate event processing |
| Intent Scoring Module | Applies point rules, calculates account scores, and classifies intent |
| Campaign Module | Creates campaigns, evaluates audience criteria, and maintains campaign-account membership |
| Analytics Module | Runs aggregation queries for dashboard KPIs and charts |
| Tasks and Notifications Module | Manages follow-up tasks, persists notifications, and requests real-time delivery |
| Socket.IO Gateway | Sends authenticated notifications to the correct connected user(s) |
| MongoDB | Persists application entities, activity history, tasks, and notifications |

## 4. Core request flows

### 4.1 Dashboard request flow

1. A user signs in through the dashboard.
2. The API verifies credentials and returns the configured session/token response.
3. The dashboard sends API requests with the authenticated credentials.
4. Middleware verifies identity, role, request validity, and data scope.
5. The route invokes a controller; the controller calls the relevant service.
6. The service reads or writes MongoDB through Mongoose models.
7. The API returns a consistent JSON response.
8. The dashboard renders the returned data.

~~~mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as React Dashboard
    participant API as Express API
    participant MW as Auth / RBAC / Validation
    participant S as Business Service
    participant DB as MongoDB

    User->>UI: Perform action
    UI->>API: HTTP request
    API->>MW: Verify identity, role, input
    MW-->>API: Authorized request
    API->>S: Invoke service method
    S->>DB: Read or write documents
    DB-->>S: Query result
    S-->>API: Business result
    API-->>UI: JSON response + status
    UI-->>User: Updated screen
~~~

### 4.2 Website activity and intent-scoring flow

1. A visitor opens a page on the demo ERP website.
2. The tracking client creates an event with a unique event ID, visitor/session identifiers, event type, page, timestamp, and controlled demo-company association.
3. The backend validates the event and verifies the company association.
4. The activity module checks the unique event ID. A previously processed event must not award points again.
5. The event is stored in the Activities collection.
6. The intent service applies the configured point rule and repeat-visit policy.
7. The company score is capped at 100 and classified as Low, Medium, or High.
8. If the account newly reaches High Intent, a notification is persisted and delivered to authorized connected users.

~~~mermaid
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

    Visitor->>Site: View product / pricing / contact page
    Site->>API: POST /api/activities
    API->>Activity: Validate event and demo identity
    Activity->>DB: Check eventId
    alt Event already processed
        DB-->>Activity: Existing event
        Activity-->>API: Duplicate acknowledged
        API-->>Site: Success response
    else New event
        Activity->>DB: Insert activity
        Activity->>Score: Recalculate company intent
        Score->>DB: Read eligible activity and update company
        DB-->>Score: Updated company
        opt Newly reaches High Intent
            Score->>Notify: Create high-intent alert
            Notify->>DB: Persist notification
            Notify->>Socket: Emit to authorized user room
            Socket-->>Dash: Real-time notification
        end
        Activity-->>API: Event accepted
        API-->>Site: Success response
    end
~~~

### 4.3 Campaign audience flow

1. A Marketing Manager creates a campaign and supplies targeting rules.
2. The API validates the user's role and campaign input.
3. The campaign service queries companies matching industry, location, size, and minimum intent score.
4. Matching company IDs are stored as CampaignAccount records.
5. The dashboard displays the audience and campaign performance.
6. The audience can be refreshed when company attributes or campaign criteria change.

## 5. Data architecture

MongoDB is the primary operational database. Mongoose models provide schema validation, references, and access patterns.

The initial design has these collections:

| Collection | Stores |
|---|---|
| Users | Internal accounts, password hashes, roles, active state |
| Companies | Business account details and current intent score/classification |
| Contacts | People associated with companies |
| Leads | Sales opportunities, status, value, ownership |
| Activities | Website engagement event records |
| Campaigns | Campaign details and targeting criteria |
| CampaignAccounts | Campaign-to-company membership |
| Tasks | Assigned follow-up work and due dates |
| Notifications | Persistent user alerts and read state |

### Key relationships

- Company → Contacts, Leads, Activities, and Tasks: one-to-many.
- User → assigned Leads and Tasks: one-to-many.
- User → created Campaigns and received Notifications: one-to-many.
- Campaign ↔ Company: many-to-many through CampaignAccounts.
- Lead → Tasks: a lead may have multiple follow-up tasks.
- Lead → Contact: optional contact association.

### Important data rules

- Use a unique normalized email for users.
- Use a unique event ID for activity idempotency.
- Use a unique (campaignId, companyId) pair for campaign membership.
- Index common filters, ownership fields, timestamps, and activity timelines.
- Validate referenced IDs and access scope before updating records.
- Keep activity timestamps so account timelines and scoring windows can be calculated consistently.

## 6. API and communication design

The initial communication model is synchronous REST over HTTPS, with Socket.IO for real-time notifications.

| API area | Example endpoints | Purpose |
|---|---|---|
| Authentication | /api/auth/login, /api/auth/logout, /api/auth/me | Sign-in and current-user session |
| Users | /api/users | User administration |
| Companies | /api/companies | Account management |
| Contacts | /api/contacts | Contact management |
| Leads | /api/leads | Sales pipeline |
| Activities | POST /api/activities, GET /api/activities | Event ingestion and activity history |
| Campaigns | /api/campaigns | Campaign management and audience refresh |
| Tasks | /api/tasks | Follow-up work |
| Notifications | /api/notifications | Persistent notification history |
| Analytics | /api/analytics/dashboard | KPI and chart data |

### API conventions

- JSON request and response bodies.
- Server-side pagination, filtering, and sorting for collection endpoints.
- Consistent error response structure.
- Appropriate HTTP status codes: 400, 401, 403, 404, 409, and 500.
- Authentication and authorization enforced on the server.
- The demo tracking endpoint accepts only supported event types and a server-verifiable demo identity.

## 7. Security design

- Passwords are hashed using bcrypt; plain-text passwords are never stored.
- Authentication credentials have expiration and a defined logout/revocation approach.
- For browser sessions, prefer secure, HTTP-only cookies where appropriate.
- RBAC and record-level authorization are enforced by backend middleware/services.
- Frontend route protection is only a user-experience measure, not a security boundary.
- Validate and sanitize user input and validate MongoDB ObjectIds.
- Restrict CORS to known client origins and use HTTPS in deployment.
- Add rate limits to authentication and public tracking endpoints.
- Store secrets in environment variables; commit only placeholder values in .env.example.
- Never trust the tracking client to choose arbitrary company IDs or submit its own intent score.
- Authenticate Socket.IO connections and authorize every notification room.

## 8. Reliability and consistency

- **Idempotent tracking:** unique event IDs prevent duplicate event deliveries from awarding points multiple times.
- **Persistent notifications:** MongoDB is the source of truth; Socket.IO is only the live delivery channel.
- **Reconnect recovery:** after reconnecting, the dashboard retrieves unread/recent notifications from the REST API.
- **Centralized errors:** API errors are handled consistently without exposing internal stack traces.
- **Data validation:** validate references and business rules before writes.
- **Derived task state:** overdue status is determined from due date and completion state.
- **Scoring consistency:** define one scoring window and repeat-visit rule and reuse it for company details and analytics.

## 9. Performance and scalability

The first release is designed for a small educational/demo workload.

Initial performance practices:

- Add indexes for fields used in filters, joins/lookups, and sorting.
- Paginate large company, lead, contact, and activity lists.
- Limit analytics date ranges and aggregate in MongoDB.
- Avoid loading an entire activity history when only a summary is required.
- Keep route/controller logic thin and isolate business logic in services.
- Emit Socket.IO events only to authorized recipients.

Potential future improvements, only if measured load requires them:

- Move long-running analytics or campaign audience refreshes to background jobs.
- Introduce a queue for high-volume activity processing.
- Add a cache for frequently requested dashboard summaries.
- Separate backend modules into independently deployed services if team size or scale justifies it.
- Add read replicas or database partitioning strategies if database workload grows substantially.

These are future options, not dependencies of the initial design.

## 10. Deployment view

The intended simple deployment topology keeps the two client applications and API separately deployable, with a managed MongoDB database.

~~~mermaid
flowchart TB
    B[User Browser]
    subgraph Hosting["Web hosting platform"]
      FE[MarketPulse Dashboard]
      DEMO[Demo ERP Website]
    end
    subgraph APIHosting["Application hosting platform"]
      APP[Node.js + Express API]
      IO[Socket.IO Gateway]
    end
    DB[(MongoDB Atlas or managed MongoDB)]

    B --> FE
    B --> DEMO
    FE -->|HTTPS REST + Socket.IO| APP
    DEMO -->|HTTPS tracking API| APP
    APP <--> DB
    APP --- IO
~~~

### Environment configuration

- Dashboard and demo website receive the API base URL through environment configuration.
- Backend receives database connection details, authentication secrets, allowed origins, and runtime configuration through environment variables.
- Production secrets must be configured in the hosting provider, not committed to Git.
- Use separate development and production database credentials/environments.

The architecture plan suggests Vercel for frontend hosting and Render or an equivalent platform for the API. The exact provider can be selected during deployment.

## 11. Observability and operations

The initial implementation should provide:

- Structured server logs for request failures and important business events.
- Health endpoint for checking API and database connectivity.
- Error logs that include request correlation information but exclude passwords, tokens, and sensitive payloads.
- Monitoring for API availability, response time, and database connectivity.
- Audit-friendly timestamps for important entities and lead-stage changes.

## 12. Key design decisions

| Decision | Reason |
|---|---|
| Modular monolith backend | Simpler deployment and debugging while preserving clear service boundaries |
| Separate dashboard and demo website | Keeps internal business tools separate from the visitor-facing tracking demo |
| MongoDB as operational database | Fits the selected MERN stack and referenced document model |
| REST for normal operations | Straightforward request/response contract for CRUD and reporting |
| Socket.IO for live notifications | Supports immediate updates while MongoDB retains notification history |
| Deterministic intent scoring | Transparent, testable, and explainable for the initial project |
| CampaignAccounts junction collection | Represents many-to-many campaign/company membership |
| Controlled demo identity | Demonstrates account activity without claiming anonymous visitor deanonymization |

## 13. HLD acceptance checklist

- [ ] Three application boundaries and responsibilities are clear.
- [ ] Dashboard request path is understood.
- [ ] Tracking event path and duplicate-event handling are defined.
- [ ] Intent scoring and high-intent notification flow are defined.
- [ ] Main collections and relationships are documented.
- [ ] Authentication, RBAC, and record-level access are enforced server-side.
- [ ] REST and Socket.IO responsibilities are separated.
- [ ] Deployment environment variables and secret handling are defined.
- [ ] Performance improvements are prioritized based on measured need.

---

**Related documentation**
- [MarketPulse Architecture & Implementation Plan](../README.md)
- [MarketPulse UML Class Diagram](./class-diagram.md)

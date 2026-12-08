# MarketPulse

> **B2B Sales & Marketing Intelligence Platform**  
> **Stack:** MongoDB · Express.js · React.js · Node.js (MERN)  
> **Project status:** Proposed architecture and implementation blueprint

MarketPulse is an educational B2B SaaS project inspired by account-based sales and marketing platforms. It is designed to help teams manage target companies, contacts, and leads; capture engagement on a demonstration ERP website; calculate buying intent; create targeted campaigns; and monitor sales and marketing performance.

The project is a design blueprint. Features described in the documentation are not claimed to be implemented until they are built and tested.

## Core capabilities

- **Account and contact management:** Organize target companies and their contacts.
- **Sales pipeline:** Manage leads, ownership, stages, estimated value, and follow-ups.
- **Website activity tracking:** Capture visitor engagement from a separate demo ERP website using a controlled demo identity.
- **Buying-intent scoring:** Apply deterministic event-based scoring and classify accounts as Low, Medium, or High intent.
- **Campaign targeting:** Build audiences using company industry, location, size, and intent score.
- **Analytics:** Track pipeline, lead conversion, campaign performance, and team activity.
- **Tasks and notifications:** Coordinate follow-ups and deliver persistent, real-time alerts.

## User roles

| Role | Responsibility |
|---|---|
| Admin | Manage users, roles, settings, and system-wide data |
| Sales Manager | Oversee team accounts, leads, assignments, and sales performance |
| Sales Representative | Work on assigned accounts and leads; manage follow-ups |
| Marketing Manager | Create campaigns, define audiences, and review marketing performance |

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT/session strategy, bcrypt |
| API communication | REST, Axios |
| Real-time updates | Socket.IO |
| Charts | Recharts |
| API testing | Postman |
| Deployment (planned) | Vercel for frontend; Render or equivalent for API |

## System overview

MarketPulse is planned as a modular-monolith backend with three separately runnable applications: an internal React dashboard, an Express API, and a demonstration ERP website. MongoDB stores application data. The dashboard uses REST for normal operations and authenticated Socket.IO connections for live notifications.

```mermaid
flowchart TB
    subgraph Clients
      DASH[MarketPulse Dashboard]
      DEMO[Demo ERP Website]
    end
    subgraph Backend["Node.js + Express API"]
      API[REST API]
      AUTH[Authentication + RBAC]
      SERVICES[Business Modules]
      INTENT[Intent Scoring]
      ANALYTICS[Analytics]
      SOCKET[Socket.IO]
    end
    DB[(MongoDB)]
    DASH -->|HTTPS REST| API
    DEMO -->|Tracking events| API
    API --> AUTH
    AUTH --> SERVICES
    SERVICES --> INTENT
    SERVICES --> ANALYTICS
    SERVICES <--> DB
    SERVICES --> SOCKET
    SOCKET -->|Authorized live alerts| DASH
```

**Core business workflow:**  
`Capture activity → Store events → Calculate intent → Prioritize accounts → Follow up → Measure outcomes`

## Project documentation

| Document | Description |
|---|---|
| [Architecture and Implementation Plan](./architecture.md) | Detailed system architecture, requirements, data model, API outline, security, roadmap, testing checklist, and end-to-end demo scenario |
| [High-Level Design (HLD)](./diagrams/high-level-design.md) | Major components, responsibilities, request/event flows, deployment, and scalability |
| [UML Class Diagram](./diagrams/class-diagram.md) | Planned domain classes, attributes, roles, and relationships |

## Planned application structure

```text
projects/marketpulse/
├── frontend/       # Internal React dashboard
├── backend/        # Express API and business modules
├── demo-website/   # Visitor-facing ERP demonstration site
├── diagrams/
│   ├── high-level-design.md
│   └── class-diagram.md
├── architecture.md
└── README.md
```

## Important design notes

- The initial backend is a **modular monolith**, not a microservices system.
- Intent scoring is deterministic and rule-based; it is not an AI prediction.
- Website tracking uses a controlled demo identity. Anonymous company identification and IP-based deanonymization are out of scope.
- Activity ingestion must be idempotent so duplicate events do not award points twice.
- MongoDB stores notifications permanently; Socket.IO is used only for real-time delivery.
- Authentication, role permissions, and record-level access must be enforced by the backend.

---

**Build. Analyze. Prioritize. Convert.**

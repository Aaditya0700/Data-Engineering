# MarketPulse — UML Class Diagram

This diagram represents the planned domain model for MarketPulse. It is a design artifact, not a claim that these classes or collections have already been implemented.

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

## Relationship notes

- A company can have multiple contacts, leads, activities, and tasks.
- A lead belongs to a company, may reference a contact, and is assigned to a user.
- Campaigns and companies have a many-to-many relationship implemented through the `CampaignAccount` junction entity.
- A task may be linked to a company and/or a lead and is assigned to a user.
- A notification belongs to its recipient user and may identify a related record.
- `Role` is an enumeration used by the backend authorization layer.

## Design consistency

The attributes shown are the core fields from the MarketPulse architecture plan. The complete Mongoose schemas may add timestamps, validation fields, metadata, and indexes as implementation proceeds.
```

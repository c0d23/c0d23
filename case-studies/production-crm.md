# Production CRM · Engineering Case Study

**An ongoing business application used by a real sales team.**

`React / Vite` · `PostgreSQL / Supabase` · `TypeScript / Deno` · `REST integrations` · `Regression testing`

> This is an anonymized account of professional work. The production repository, customer information, credentials, and operational configuration are private. Diagrams and examples below are simplified and use fictional data; they are not copies of production source code.

## 1. The engineering problem

The client operates a business with a sales journey that does not fit a generic CRM. A prospect can enter through a marketing campaign or manual registration, receive attention from a representative, submit documentation to an external approval process, and return to sales before progressing toward a transaction.

Previously, the team had to move between multiple tools. That made it harder to keep track of the same customer and preserve the context from one stage to the next.

The project is a custom CRM intended to centralize that workflow, not force the business into an inflexible pipeline.

## 2. My contribution

I work on the system as an ongoing product, translating operational requirements into implementation decisions and maintaining the application as the team uses it. My responsibilities include customer acquisition integrations, lead traceability, workflow changes, requirements clarification, release coordination, and validation with business users.

The key problem I worked on was retaining a stable contact identity throughout the lead lifecycle. Campaign and WhatsApp intake, manual registration, document approval, and subsequent sales stages must refer to the same customer rather than create disconnected pieces of information.

## 3. System overview

```mermaid
flowchart LR
    A[Marketing and messaging channels] --> B[Lead intake and integration]
    M[Manual registration] --> B
    B --> C[(PostgreSQL)]
    C <--> D[React / Vite CRM]
    C <--> E[Document approval integration]
    F[Identity and access controls] --> C
    D --> G[Sales and management workflows]
```

| Layer | Technology / responsibility |
|---|---|
| Application | React and Vite; operational views and sales workflows |
| Data | PostgreSQL via Supabase; persistent records and relationship integrity |
| Backend integrations | Deno and TypeScript Edge Functions; server-side processing |
| Access | Authentication and row-level access controls |
| Delivery | Git, isolated workspaces, pull requests, automated checks and controlled releases |

## 4. A concrete workflow

Imagine a fictional prospect, `LEAD-DEMO-001`, who arrives from a campaign. The system retains the contact identity throughout the workflow.

```mermaid
stateDiagram-v2
    [*] --> NewLead
    NewLead --> Assigned
    Assigned --> DocumentReview
    DocumentReview --> NeedsCorrection
    NeedsCorrection --> DocumentReview
    DocumentReview --> Approved
    Approved --> SalesFollowUp
    SalesFollowUp --> [*]
```

The illustration abstracts the business rules. The important design constraint is that approval should not require the prospect to restart the conversation with another representative. The workflow keeps identity, stage and ownership available to the team.

### Design decisions

- **Stable identity rather than repeated contact records:** customer context needs to survive changes in pipeline stage and channel.
- **Explicit states rather than free-form interpretation:** defined milestones allow the team to see where the customer is and what should happen next.
- **Server-side integration boundaries:** external processes exchange information without exposing privileged credentials in the browser.
- **Role-aware access:** visibility and operations depend on the user's responsibility, rather than trusting interface controls alone.

## 5. Engineering under real usage

One documented release retired an obsolete workflow while preserving historical records and directing new contacts toward the active flow. The release included migration verification and checks in the deployed interface without moving real customer records for testing. Another investigation used a synthetic 1,000-lead Kanban scenario to study rendering and scrolling behavior.

These examples are evidence of engineering work on a maintained product. They are not claims of independently audited financial savings or a comprehensive security audit.

## 6. How I work

```mermaid
flowchart LR
    A[Business requirement] --> B[Technical scope]
    B --> C[Isolated implementation]
    C --> D[Review and validation]
    D --> E[Controlled release]
    E --> F[Feedback from real users]
    F --> A
```

I use a two-computer workflow: one machine for coordination and review, another for isolated implementation and testing. GitHub connects the work through issues, pull requests and validation evidence. AI-assisted coding tools help with exploration and review; technical decisions and release approval remain human responsibilities.

## 7. What I would improve next

I want to keep strengthening integration reliability, automated regression coverage, and testable authorization rules. A separate public [Secure CRM Lab](https://github.com/c0d23/secure-crm-lab) demonstrates some of those access-control concepts with synthetic data. It is an independent learning project, not the production CRM or an assessment of its security.

**Status:** in production and maintained on an ongoing basis.

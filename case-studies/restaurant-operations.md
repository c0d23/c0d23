# Restaurant Operations · Engineering Case Study

**An application being developed and used inside an operating restaurant.**

`Next.js / React` · `NestJS` · `Prisma` · `PostgreSQL / Supabase` · `Business data workflows`

> This anonymized case study describes professional work on an operational application. It does not contain production code, customer records, account details or financial information. The example below is fictional and illustrates the domain rather than the exact implementation.

## 1. The problem

A restaurant needs to understand the relationship between what it purchases, what is available in inventory and the cost of producing what it sells. A useful operational system must preserve this relationship without making daily work harder for the staff.

The application supports restaurant operations, and the ongoing engineering challenge is making the underlying records and cost calculations understandable and reliable.

## 2. My involvement

I am working on the application while it is already being used in a restaurant. My work includes reviewing the existing system, tracing how purchasing and inventory information reaches cost-of-goods calculations, understanding data relationships, and identifying improvements that fit the existing operation.

The project is ongoing. I do not claim that every component was built by me or that the software has generated a measured financial return.

## 3. Technical overview

```mermaid
flowchart LR
    A[Purchasing records] --> B[(PostgreSQL)]
    C[Inventory records] --> B
    D[Next.js / React interface] <--> E[NestJS application]
    E <--> F[Prisma data access]
    F <--> B
    B --> G[Cost calculation and reporting]
```

This diagram summarizes the technologies and domain relationships documented during technical review. It is not a production deployment diagram.

| Concern | Engineering focus |
|---|---|
| Purchasing | Preserve quantities, cost and record history |
| Inventory | Understand stock changes and their effect on current data |
| Cost of goods | Trace how source records influence calculation outputs |
| Interface | Make operational information understandable to end users |
| Data integrity | Identify inconsistencies and validate changes against existing workflows |

## 4. A small fictional example

Suppose a restaurant receives 10 kg of an ingredient for 80 currency units. In an illustrative calculation, the unit cost is 8 per kg, and a recipe using 0.25 kg would have an ingredient cost of 2.

That example has no production data. Real calculations can be more complex because of price changes, inventory movements, units, losses and the chosen costing method. The value of engineering here is ensuring the assumptions are explicit and the output remains traceable to the underlying records.

## 5. What makes this different from a demo

This is a real operational environment, not an assignment where a successful build is the end of the project. Changes need to account for how the staff already uses the application, how existing records are interpreted and whether results remain consistent after a modification. That is why understanding the domain and tracing the data flow matter as much as implementing a feature.

## 6. Next engineering priorities

- Validate calculations with known input cases and boundary conditions.
- Document the relationship between inventory, purchases and cost outputs.
- Improve regression testing before releasing changes to operational workflows.

**Status:** ongoing development and technical review; the application is in use.

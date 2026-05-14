# Databases

## Level 1 – Prepared

1. What is the difference between a relational database and a NoSQL database? When would you choose one over the other?
2. What is a primary key and a foreign key? What is the difference between them?
3. What is an index in a database and why is it important for performance?
4. What are the ACID properties in a database transaction? Can you briefly explain each one?
5. What is the difference between `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`?

---

## Level 2 – Skilled

1. What is database normalization? What are the first three normal forms and why do they matter?
2. What is the difference between a clustered index and a non-clustered index?
3. What is a deadlock in a database? How can it occur and how would you prevent or resolve it?
4. What is the difference between optimistic and pessimistic concurrency control? When would you use each?
5. What are stored procedures and views? What are the advantages and disadvantages of using them heavily in an application?

---

## Level 3 – Advanced

1. How would you approach database partitioning and sharding? What problems do they solve and what tradeoffs do they introduce?
2. What is the CAP theorem? How does it apply when choosing between SQL and NoSQL databases for a distributed system?
3. How would you design a database schema to support multi-tenancy? What are the tradeoffs between a shared schema, separate schemas, and separate databases per tenant?
4. What is an execution plan in SQL? How would you use it to identify and fix a slow query?
5. How does replication work in a relational database? What is the difference between synchronous and asynchronous replication and how does each affect consistency and availability?

---

## Practical Case

**Context:** You are the backend lead at a growing SaaS company. The application started as a single-tenant product with one SQL Server database. The company just signed contracts with 50 new enterprise clients, and the product needs to become multi-tenant within the next quarter. Each enterprise client has strict data isolation requirements — they cannot share data with other tenants under any circumstance. Some clients will have up to 1 million records in the main table, while others will have only a few hundred.

**Question:** How would you design the database architecture to support this multi-tenant requirement? Walk through your decision-making process, the tradeoffs you considered, and how you would handle the migration from single-tenant to multi-tenant without downtime.

**Expected Answer:**
A strong candidate should cover the following:

- **Multi-tenancy strategies:**
  - **Shared database, shared schema** — All tenants in the same tables, rows separated by a `TenantId` column. Cheapest to operate but hardest to isolate; a missing `WHERE TenantId = ?` filter leaks data.
  - **Shared database, separate schemas** — Each tenant gets their own schema within the same database. Better isolation, moderate operational complexity.
  - **Separate database per tenant** — Full isolation, easiest to comply with data residency requirements, but most expensive and complex to operate at scale.
  - Given the strict isolation requirement, the candidate should lean toward **separate schemas or separate databases**, acknowledging the operational cost.

- **Migration strategy:**
  - Extract the current single-tenant data into the new structure first (existing client becomes tenant #1).
  - Use a feature flag or routing layer to direct traffic to the correct tenant database/schema.
  - Run migration scripts per tenant with rollback capability.
  - Blue/green deployment or shadow mode to avoid downtime.

- **Performance considerations:**
  - Index `TenantId` in every shared table if using shared schema.
  - For large tenants (1M rows), consider table partitioning by `TenantId`.
  - Connection pooling strategy changes significantly with separate databases — discuss PgBouncer, Azure SQL Elastic Pools, or similar.

- **Additional concerns a Senior should raise:**
  - How schema migrations are applied across all tenant databases consistently (e.g., a migration runner that iterates all tenants).
  - Data residency and compliance (GDPR, etc.) as a driver for separate databases.
  - Monitoring and alerting per tenant.

A **Junior** candidate should identify the three multi-tenancy strategies and explain the basic tradeoffs.
A **Mid** candidate should recommend a specific approach based on the given constraints and discuss the migration strategy.
A **Senior** candidate should address schema migrations at scale, connection pooling, compliance implications, and operational complexity in a production environment.

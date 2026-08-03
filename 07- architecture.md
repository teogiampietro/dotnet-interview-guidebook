# Architecture

## Level 1 – Prepared

1. What is the difference between a monolithic architecture and a microservices architecture? What are the tradeoffs of each?
2. What is separation of concerns and why is it important when designing a backend application?
3. What is the difference between a layered architecture and a clean architecture?
4. What is the Repository pattern? What problem does it solve?
5. What is the difference between horizontal scaling and vertical scaling?

---

## Level 2 – Skilled

1. What is Clean Architecture? What are the dependency rules between its layers and why do they exist?
2. What is CQRS? What problem does it solve and what complexity does it introduce?
3. What is Domain-Driven Design (DDD)? What are the key building blocks: entities, value objects, aggregates, and domain events?
4. What is the difference between a modular monolith and a microservices architecture? When would you prefer a modular monolith?
5. What is an anti-corruption layer in DDD? When would you use one?

---

## Level 3 – Advanced

1. How would you decompose a monolithic application into microservices? What strategies exist and what are the risks of doing it incorrectly?
2. What is eventual consistency? How do you design a system that embraces it without compromising the user experience?
3. How does CQRS relate to event sourcing? Are they always used together, and what are the tradeoffs of combining them?
4. How would you handle cross-cutting concerns (logging, validation, authorization) in a Clean Architecture without polluting the domain layer?
5. What are the characteristics of a well-defined bounded context in DDD? How do you identify the boundaries and what happens when two bounded contexts need to communicate?

---

## Practical Case

**Context:** You are the lead backend developer at a startup that built an e-commerce platform as a monolith 3 years ago. The platform handles inventory, orders, payments, shipping, and customer accounts — all in a single .NET application with a shared SQL Server database. The business is growing fast, the codebase has become difficult to maintain, deployments are risky because a change in one area breaks another, and two new teams have been hired to work on the product in parallel.

**Question:** The CTO wants to migrate to microservices. How would you approach this migration? What would your first steps be, what risks would you communicate to the CTO, and is microservices necessarily the right answer here?

**Expected Answer:**
A strong candidate should cover the following:

- **Challenge the assumption first:**
  - Microservices are not automatically the right answer. The candidate should ask: is the problem really about deployment coupling, team autonomy, or scaling? A **modular monolith** might solve most of the pain with far less operational complexity.
  - A Senior should push back constructively: "Before committing to microservices, I would explore whether reorganizing the codebase into well-defined modules with clear boundaries solves the problem."

- **If microservices is the direction:**
  - Use the **Strangler Fig pattern**: gradually extract bounded contexts into independent services, routing traffic to the new service while the monolith still handles the rest. Never do a big-bang rewrite.
  - Start with the domain that changes most frequently or causes the most deployment pain — likely orders or inventory.
  - Each service should own its own database. Shared database between services defeats the purpose.

- **Risks to communicate to the CTO:**
  - Distributed systems are significantly harder to operate: network failures, eventual consistency, distributed transactions.
  - Observability complexity increases — you need distributed tracing, centralized logging, and service health monitoring from day one.
  - Team Conway's Law: the architecture will reflect the team structure. Define team ownership of services before defining the services.
  - Operational overhead: each service needs its own CI/CD pipeline, deployment, scaling policy, and monitoring.

- **First concrete steps:**
  - Identify bounded contexts within the monolith (inventory, orders, payments, shipping, accounts).
  - Enforce module boundaries inside the monolith first — stop cross-module direct database access.
  - Extract one low-risk service as a proof of concept and validate the operational model before committing the whole team.

A **Junior** candidate should identify the Strangler Fig pattern and understand why a big-bang rewrite is dangerous.
A **Mid** candidate should discuss bounded contexts, database ownership per service, and the modular monolith alternative.
A **Senior** candidate should challenge the premise, communicate risks clearly, propose a phased migration strategy, and bring up Conway's Law and operational complexity without being prompted.

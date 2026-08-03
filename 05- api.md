# API (REST, Security, gRPC, GraphQL, SignalR)

## Level 1 – Prepared

1. What are the main HTTP methods (GET, POST, PUT, PATCH, DELETE) and when would you use each one?
2. What is the difference between authentication and authorization?
3. What is a JWT token? What are its three parts and what does each contain?
4. What does it mean for an API to be stateless, and why is that important in REST?
5. What is the difference between a `400 Bad Request` and a `422 Unprocessable Entity` response?

---

## Level 2 – Skilled

1. What is the difference between REST and gRPC? In what scenarios would you choose gRPC over REST?
2. How does OAuth2 work at a high level? What is the difference between the Authorization Code flow and the Client Credentials flow?
3. What is CORS? How does it work and how would you configure it correctly in a .NET API?
4. What are the differences between GraphQL and REST? What problems does GraphQL solve and what new problems does it introduce?
5. How would you version a REST API? What are the tradeoffs between URL versioning, header versioning, and query string versioning?

---

## Level 3 – Advanced

1. What is SignalR and when would you use it instead of a REST endpoint or a message queue?
2. How would you secure a .NET API using OAuth2 and OpenID Connect? What is the role of an Identity Provider in this flow?
3. How would you design a rate limiting strategy for a public API? What are the differences between fixed window, sliding window, and token bucket algorithms?
4. What are the security implications of storing a JWT in localStorage vs a HttpOnly cookie? How would you mitigate the risks of each approach?
5. How does gRPC handle streaming? What are the four types of gRPC communication patterns and when would you use each?

---

## Practical Case

**Context:** You are building the backend for a food delivery app. The app has three types of clients: a mobile app for customers, a web dashboard for restaurant owners, and an internal backoffice for the operations team. All three need to interact with the same backend, but they have very different data needs — for example, the mobile app needs lightweight, fast responses, while the backoffice needs complex filtering and large data exports.

**Question:** How would you design the API layer to serve all three clients efficiently? Consider authentication, protocol choice, and how you would handle the different data requirements without creating a maintenance nightmare.

**Expected Answer:**
A strong candidate should address the following:

- **API design approach:**
  - One option is a single REST API with versioning and role-based responses, but this can lead to bloated endpoints.
  - A better approach is to consider a **Backend for Frontend (BFF)** pattern: one API gateway or dedicated adapter per client type, each tailored to its consumer's needs.
  - GraphQL could be a strong fit here — it allows each client to request exactly the fields it needs, reducing over-fetching for mobile and enabling complex queries for the backoffice.

- **Authentication & Authorization:**
  - Use OAuth2 + OpenID Connect with an Identity Provider (e.g., Azure AD B2C, Auth0, or IdentityServer).
  - Mobile customers and restaurant owners use Authorization Code flow with PKCE.
  - The internal backoffice uses Client Credentials or a separate identity provider for internal staff.
  - Role-based or policy-based authorization in .NET to control access per endpoint.

- **Protocol choice:**
  - REST for the mobile app: lightweight, cacheable, easy to consume.
  - GraphQL for the backoffice: flexible queries, no need for dozens of custom endpoints.
  - gRPC for internal service-to-service communication if microservices are involved.
  - SignalR for real-time updates (e.g., order status updates to the restaurant dashboard).

- **Avoiding maintenance complexity:**
  - Shared domain/business logic layer, not duplicated per client.
  - Clear API contracts with versioning strategy.
  - Centralized authentication and logging.

A **Junior** candidate should identify REST as the base and mention JWT for auth.
A **Mid** candidate should bring up BFF, role-based auth, and discuss tradeoffs between REST and GraphQL.
A **Senior** candidate should propose a complete architecture covering protocol selection per client, identity flow, and how to keep the backend maintainable as clients evolve.

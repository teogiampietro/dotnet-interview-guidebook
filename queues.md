# Queues

## Level 1 – Prepared

1. What is a message queue and what problem does it solve in a distributed system?
2. What is the difference between a queue and a topic/pub-sub pattern?
3. What does it mean for a message to be "acknowledged" in a queue? What happens if a message is not acknowledged?
4. What is the difference between at-least-once, at-most-once, and exactly-once delivery guarantees?
5. Can you name any message queue technologies you have worked with or are familiar with?

---

## Level 2 – Skilled

1. What is a dead-letter queue? When would a message end up there and how would you handle it?
2. What is the difference between a pull-based and a push-based message consumption model? What are the tradeoffs?
3. How would you handle duplicate messages in a consumer? What is idempotency and why is it important in queue-based systems?
4. What is message ordering in a queue? Is ordering guaranteed by default in most queue systems, and how would you ensure it when needed?
5. How would you design a retry strategy for a failing consumer? What are the risks of retrying indefinitely?

---

## Level 3 – Advanced

1. What is the difference between RabbitMQ, Azure Service Bus, and Kafka at an architectural level? When would you choose each?
2. How does Kafka achieve high throughput and fault tolerance? What is the role of partitions, consumer groups, and offsets?
3. How would you implement the outbox pattern to guarantee that a database write and a message publication happen atomically?
4. What are the challenges of consuming messages in a distributed environment where multiple instances of the same service are running? How do you avoid race conditions and double processing?
5. How would you monitor the health of a message queue system in production? What metrics would you track and what thresholds would concern you?

---

## Practical Case

**Context:** You are building the backend for an online learning platform. When a student completes a course, several things need to happen: a certificate must be generated, an email must be sent, the student's profile must be updated, and the completion must be reported to a third-party analytics provider. Currently all of this happens synchronously inside the same HTTP request that marks the course as complete, and the endpoint is timing out under load.

**Question:** How would you redesign this flow using a message queue? Walk through your architecture decisions, how you would ensure nothing is lost if a consumer fails, and how you would handle the case where the analytics provider is temporarily unavailable.

**Expected Answer:**
A strong candidate should cover the following:

- **Core redesign:**
  - The HTTP endpoint should only do one thing: mark the course as complete in the database and publish a `CourseCompleted` event to a queue or topic, then return immediately to the client.
  - All downstream actions (certificate generation, email, profile update, analytics reporting) become independent consumers of that event.
  - This decouples the user-facing response time from the processing time of each downstream action.

- **Ensuring nothing is lost:**
  - Use the **outbox pattern**: write the event to a local `OutboxMessages` table in the same database transaction as the course completion. A background worker then publishes it to the queue, guaranteeing atomicity between the DB write and the message publish.
  - Configure consumers with proper acknowledgment — only acknowledge a message after it has been successfully processed.
  - Set up a **dead-letter queue** for messages that fail after a defined number of retries.

- **Handling the unavailable analytics provider:**
  - The analytics consumer should implement a retry strategy with exponential backoff.
  - If the provider is down for an extended period, messages accumulate in the queue (or DLQ) and are processed once it recovers.
  - The analytics consumer should be independent from the others — a failure there should not affect certificate generation or email sending.
  - Consider a circuit breaker pattern to avoid hammering a failing external service.

- **Additional concerns a Senior should raise:**
  - Idempotency in each consumer — if a message is delivered twice, the certificate should not be generated twice.
  - Observability: queue depth monitoring, consumer lag alerts, DLQ size alerting.
  - Whether to use a simple queue (one consumer per message) or a pub/sub topic (multiple consumers receive the same event) — given multiple independent consumers, a topic/pub-sub model is more appropriate here.

A **Junior** candidate should identify that the synchronous flow is the problem and propose moving work to a background process or queue.
A **Mid** candidate should design the consumer separation, mention the DLQ, and discuss retry strategies.
A **Senior** candidate should bring up the outbox pattern, idempotency, circuit breakers, and observability without being prompted.

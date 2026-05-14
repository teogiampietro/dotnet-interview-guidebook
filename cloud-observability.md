# Cloud & Observability (Azure)

## Level 1 – Prepared

1. What is the difference between IaaS, PaaS, and SaaS? Can you give an Azure example of each?
2. What is Azure App Service? What kind of applications would you deploy there?
3. What is the difference between Azure Blob Storage and Azure Table Storage? When would you use each?
4. What is Application Insights and what type of data does it collect by default?
5. What is the difference between a log, a metric, and a trace in the context of observability?

---

## Level 2 – Skilled

1. What is the difference between Azure Functions and Azure App Service? When would you choose one over the other for a .NET backend?
2. What is Azure Key Vault and how would you integrate it with a .NET application to manage secrets securely?
3. What is the difference between Azure Service Bus and Azure Event Hub? What scenarios is each designed for?
4. How does autoscaling work in Azure App Service? What are the differences between manual scaling, scheduled scaling, and rule-based autoscaling?
5. What is a structured log and why is it preferred over plain text logs in a cloud environment? How would you implement structured logging in a .NET application?

---

## Level 3 – Advanced

1. What is Azure Kubernetes Service (AKS)? What operational complexity does it add compared to Azure App Service, and when is it worth it?
2. How would you design a centralized observability strategy for a microservices application running on Azure? What Azure services would you use and how would they work together?
3. What is distributed tracing? How does correlation ID propagation work across multiple services and how would you implement it in .NET?
4. What is the difference between Azure Monitor, Log Analytics, and Application Insights? How do they relate to each other?
5. How would you set up meaningful alerting for a production .NET API on Azure? What metrics and thresholds would you monitor, and how would you avoid alert fatigue?

---

## Practical Case

**Context:** Your company runs a .NET backend API deployed on Azure App Service. The API has been in production for six months. Recently, customers have been reporting intermittent slow responses and occasional 500 errors, but only during peak hours. The development team has no visibility into what is happening — there are no logs beyond the default console output, no metrics, and no alerts configured. The on-call engineer only finds out about incidents when customers complain.

**Question:** How would you build an observability strategy for this application from scratch? Walk through what you would implement, which Azure services you would use, and how you would ensure the team can detect, diagnose, and resolve incidents before customers notice them.

**Expected Answer:**
A strong candidate should cover the following:

- **Logging:**
  - Replace console output with structured logging using `ILogger` and a provider like Serilog or the built-in .NET logging with Application Insights sink.
  - Log at appropriate levels (Information, Warning, Error) and include contextual data: request ID, user ID, operation name, duration.
  - Ship logs to **Azure Application Insights** or **Log Analytics Workspace** for querying and retention.

- **Metrics:**
  - Use Application Insights to automatically capture request rate, response time, failure rate, and dependency calls (SQL, HTTP, queues).
  - Add custom metrics for business-relevant events (e.g., orders processed per minute).
  - Use **Azure Monitor** dashboards to visualize key metrics in real time.

- **Distributed tracing:**
  - Enable Application Insights SDK in the .NET app to automatically propagate correlation IDs across requests and dependencies.
  - Use the `Activity` API or OpenTelemetry for custom spans if needed.
  - This allows the team to trace a slow request end-to-end across the API, database, and any downstream services.

- **Alerting:**
  - Set up **Azure Monitor Alerts** for: error rate above threshold, p95 response time above SLA, CPU/memory above safe levels, dependency failure rate spike.
  - Use action groups to notify the on-call engineer via email, SMS, or Teams.
  - Avoid alert fatigue by setting meaningful thresholds and using dynamic/adaptive thresholds where possible.

- **Proactive detection:**
  - Enable **Smart Detection** in Application Insights for anomaly detection on failure rates and performance degradation.
  - Set up availability tests (ping tests or multi-step tests) to monitor the API from outside Azure.

A **Junior** candidate should identify Application Insights as the primary tool and mention basic logging and alerting.
A **Mid** candidate should design a complete logging + metrics + alerting strategy using Azure native tools.
A **Senior** candidate should bring up distributed tracing, correlation IDs, structured logging best practices, alert fatigue, and how observability ties into incident response and SLAs.

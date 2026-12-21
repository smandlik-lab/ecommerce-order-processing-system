# Repository Task Status

## Completed / Implemented

1. **Authentication:** Registration, login, and authenticated-user profile endpoints.
2. **JWT Authentication:** Bearer authentication configuration and authenticated order endpoints.
3. **Order Operations:** Create, view, cancel, filter, and update order status.
4. **EF Core Persistence:** SQL Server persistence, entity models, code-first setup, and migrations.
5. **Layered Architecture:** Controllers, services, repositories, DTOs, and dependency injection.
6. **Repository Pattern:** Generic and specialized repository implementations and a Unit of Work.
7. **AWS SQS Processing:** Pending-order queue publication and hosted background consumer processing.
8. **Structured Logging:** `ILogger` usage with configured logging levels and scopes.
9. **Distributed Trace Logging:** W3C trace and span context, connection ID, and correlation ID in request logging scopes.
10. **Correlation Propagation:** Correlation middleware and configured `CorrelatedClient` for outbound requests.
11. **OpenTelemetry Metrics:** ASP.NET Core, HttpClient, and runtime instrumentation with a Prometheus exporter at `/metrics`.
12. **Prometheus and Grafana:** Scrape configuration and Docker Compose services.
13. **README Feature Inventory:** Implemented features and API endpoints documented separately from unimplemented integrations.
14. **Copilot Instructions:** Architecture, conventions, secrets, testing, migrations, and AI guardrails documented.
15. **Unit Test Inventory:** 92 xUnit `[Fact]`/`[Theory]` cases identified across controllers, services, SQS, and middleware.
16. **Correlation Test Results:** 26 focused middleware and handler tests passed, including trace, span, parent, connection, and correlation IDs.
17. **Kubernetes Deployment Scaffold:** Added `deployment.yml` with a namespace, API Deployment, internal Service, ConfigMap, ServiceAccount, secret references, probes, and resource limits. Updated the Dockerfile to .NET 10 to match the project target and documented deployment steps in the README.

## Identified Gaps / Follow-up Work

1. **JWT Signing Key:** Replace the tracked signing key with secret-based configuration and rotate the exposed key.
2. **Password Hashing:** Replace plain SHA-256 hashing with a password-specific, salted hashing implementation.
3. **Administrative Authorization:** Review administrative order operations for role-based authorization.
4. **Correlated Outbound HTTP:** Use `CorrelatedClient` through `IHttpClientFactory` for future outbound HTTP integrations.
5. **Grafana Security:** Configure a Prometheus data source and dashboard, and secure default Grafana credentials before external exposure.
6. **Kubernetes Environment Setup:** Replace the sample container image, create the referenced database/JWT Secret, configure AWS workload identity and SQS permissions, and add ingress/load-balancer access if required before deploying to a cluster.

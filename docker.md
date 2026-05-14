# Docker

## Level 1 – Prepared

1. What is Docker and what problem does it solve compared to running an application directly on a server?
2. What is the difference between a Docker image and a Docker container?
3. What is a `Dockerfile`? What are the most common instructions you would find in one?
4. What is the difference between `COPY` and `ADD` in a Dockerfile?
5. What does `docker-compose` do and when would you use it?

---

## Level 2 – Skilled

1. What is a multi-stage build in Docker? What is the benefit of using one for a .NET application?
2. How does Docker networking work? What is the difference between `bridge`, `host`, and `overlay` networks?
3. What is the difference between a Docker volume and a bind mount? When would you use each?
4. How would you manage sensitive configuration (connection strings, API keys) in a Docker container? What should you never do?
5. What happens to data stored inside a container when the container is stopped or removed? How do you persist data correctly?

---

## Level 3 – Advanced

1. What is a container orchestrator? What problems does Kubernetes solve that Docker Compose does not?
2. How would you optimize a Docker image for a .NET backend application to minimize size and build time?
3. What is the difference between a liveness probe and a readiness probe in a containerized environment? Why does the distinction matter?
4. How would you handle container logging in a production environment? What are the risks of writing logs directly inside a container?
5. What are the security best practices for running a .NET application inside a Docker container in production?

---

## Practical Case

**Context:** You have just joined a team that runs a .NET backend API in production using Docker. The current `Dockerfile` looks like this:

```
FROM mcr.microsoft.com/dotnet/sdk:8.0
WORKDIR /app
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o out
EXPOSE 80
ENTRYPOINT ["dotnet", "out/MyApi.dll"]
```

The team is complaining that the Docker image is very large (over 1.5GB), builds are slow, and the container runs as root. They also store the database connection string as an environment variable hardcoded in the `docker-compose.yml` file which is committed to Git.

**Question:** How would you address each of these problems? Walk through the changes you would make to the Dockerfile and the deployment configuration.

**Expected Answer:**
A strong candidate should address each problem separately:

- **Image size and build speed:**
  - Use a **multi-stage build**: the first stage uses the SDK image only for building and publishing, the second stage uses the much smaller `mcr.microsoft.com/dotnet/aspnet:8.0` runtime image to run the app.
  - This alone typically reduces image size from ~1.5GB to ~200MB.
  - Layer caching: copy the `.csproj` files and run `dotnet restore` before copying the rest of the source code, so the restore layer is cached and only rebuilds when dependencies change.

- **Running as root:**
  - Add a non-root user in the Dockerfile using `RUN adduser` or use the built-in `app` user available in the .NET base images.
  - Switch to that user with `USER app` before the `ENTRYPOINT`.

- **Connection string in Git:**
  - Never store secrets in `docker-compose.yml` committed to source control.
  - Use a `.env` file excluded from Git via `.gitignore`, or better, use a secrets manager (Azure Key Vault, Docker Secrets, environment injection from CI/CD pipeline).
  - In production, secrets should be injected at runtime by the orchestration layer, not baked into the image or the compose file.

- **Improved Dockerfile example structure a Senior should describe:**
```
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/out

# Stage 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/out .
USER app
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

A **Junior** candidate should identify the missing multi-stage build and the secret in Git as problems.
A **Mid** candidate should explain multi-stage builds, layer caching, and propose a proper secrets strategy.
A **Senior** candidate should cover all of the above plus the non-root user, explain the security implications of each issue, and mention how secrets management changes in a Kubernetes or cloud environment.

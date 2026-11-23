# Docker Day 7 - Run the Full Stack with Docker Compose

## Goal

Replace manually run Docker containers with Docker Compose.

The application has two parts:

```text
task-api → Flask frontend and API
task-db  → PostgreSQL database
```

Docker Compose defines both parts, their network, environment variables, health checks, and persistent storage in one file.

---

## Starting point

Before Compose, the stack was started manually with separate commands:

```text
docker network create ...
docker run ... task-db ...
docker run ... task-api ...
```

This worked, but required remembering many options:

- network name;
- database credentials;
- API database variables;
- volume mount;
- port mapping;
- restart policy;
- container startup order.

Docker Compose stores this setup in `compose.yaml`.

---

## File created

```text
compose.yaml
```

---

## What the compose file contains

```text
services
→ Defines each container-based application component.

task-db service
→ PostgreSQL database container.

task-api service
→ Flask frontend and API container.

volumes
→ Defines persistent Docker-managed storage.
```

Docker Compose automatically creates a private network for both services.

```text
task-api
→ Compose network
→ task-db:5432
```

The API connects to PostgreSQL using:

```text
DATABASE_HOST=task-db
```

Here, `task-db` is the Compose service name and Docker DNS hostname.

---

## PostgreSQL service

```yaml
task-db:
  image: postgres:16
```

Uses the official PostgreSQL version 16 image.

```yaml
container_name: task-db
```

Names the database container `task-db`.

```yaml
restart: unless-stopped
```

Restarts PostgreSQL automatically if it stops unexpectedly, unless it was manually stopped.

```yaml
environment:
  POSTGRES_DB: tasks
  POSTGRES_USER: taskuser
  POSTGRES_PASSWORD: taskpassword
```

Initialises PostgreSQL with:

```text
Database: tasks
User: taskuser
Password: taskpassword
```

> The password is acceptable only for local learning. In a later task, credentials should move to a `.env` file or secrets management solution and must not be committed.

```yaml
volumes:
  - task-db-data:/var/lib/postgresql/data
```

Mounts persistent storage:

```text
task-db-data Docker volume
→ /var/lib/postgresql/data inside PostgreSQL
```

This keeps PostgreSQL data after the database container is recreated.

---

## PostgreSQL health check

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U taskuser -d tasks"]
  interval: 10s
  timeout: 5s
  retries: 5
```

A container being started does not guarantee the database is ready.

```text
Container starts
→ PostgreSQL initialises database files
→ PostgreSQL begins accepting connections
→ health check becomes healthy
```

`pg_isready` checks whether PostgreSQL is ready for connections.

| Setting | Meaning |
|---|---|
| `test` | Command Docker runs inside the PostgreSQL container. |
| `pg_isready` | PostgreSQL readiness-check command. |
| `-U taskuser` | Check using user `taskuser`. |
| `-d tasks` | Check database `tasks`. |
| `interval: 10s` | Run the health check every 10 seconds. |
| `timeout: 5s` | Fail one attempt if it takes longer than 5 seconds. |
| `retries: 5` | Mark the service unhealthy after 5 failed checks. |

---

## Flask API service

```yaml
task-api:
  build: .
```

Builds the Flask image using the local Dockerfile.

```yaml
image: docker-task-api:latest
```

Tags the built image as:

```text
docker-task-api:latest
```

```yaml
ports:
  - "5000:5000"
```

Maps ports as follows:

```text
Laptop port 5000
→ Flask container port 5000
```

This makes the frontend and API available at:

```text
http://localhost:5000/
```

```yaml
environment:
  PORT: "5000"
  DATABASE_HOST: task-db
  DATABASE_PORT: "5432"
  DATABASE_NAME: tasks
  DATABASE_USER: taskuser
  DATABASE_PASSWORD: taskpassword
```

Passes Flask and PostgreSQL configuration into the API container.

```yaml
depends_on:
  task-db:
    condition: service_healthy
```

This tells Compose:

> Start the PostgreSQL service first. Wait until its health check passes. Then start the Flask API.

Startup flow:

```text
docker compose up -d
→ task-db starts
→ PostgreSQL initialises
→ pg_isready passes
→ task-db status becomes healthy
→ task-api starts
→ Flask connects to task-db:5432
```

---

## Named volume

```yaml
volumes:
  task-db-data:
```

Declares a Docker-managed named volume.

Compose created it with a project prefix:

```text
docker-task-api_task-db-data
```

The prefix avoids collisions with volumes belonging to other projects.

---

## Prepare for Compose

The manually created containers had to be removed first because Compose creates and manages its own containers with the same names.

```powershell
docker rm -f task-api task-db
```

This does not remove named volumes unless explicitly requested.

---

## Start the complete application stack

Command used:

```powershell
docker compose up -d --build
```

| Part | Meaning |
|---|---|
| `docker compose` | Run Docker Compose commands. |
| `up` | Create and start all services. |
| `-d` | Run services in the background. |
| `--build` | Build the Flask image before starting the stack. |

Successful output:

```text
Image docker-task-api:latest        Built
Network docker-task-api_default     Created
Volume docker-task-api_task-db-data Created
Container task-db                   Healthy
Container task-api                  Started
```

This confirmed that Compose:

- built the Flask image;
- created a private network;
- created a named PostgreSQL volume;
- started PostgreSQL;
- waited for PostgreSQL health;
- started the Flask API.

---

## Verify the stack

Check service status:

```powershell
docker compose ps
```

View all logs:

```powershell
docker compose logs
```

View Flask logs:

```powershell
docker compose logs task-api
```

View PostgreSQL logs:

```powershell
docker compose logs task-db
```

Follow logs live:

```powershell
docker compose logs -f
```

Open the frontend:

```text
http://localhost:5000/
```

Test the API:

```powershell
Invoke-RestMethod http://localhost:5000/health
Invoke-RestMethod http://localhost:5000/tasks
```

---

## Application flow

```text
Browser
→ http://localhost:5000/
→ task-api Flask service
→ Docker Compose private network
→ task-db PostgreSQL service
→ task-db-data named volume
```

When a task is added from the browser:

```text
Browser form
→ POST /tasks
→ Flask task-api service
→ task-db:5432
→ PostgreSQL tasks table
→ task-db-data persistent volume
→ task returned to browser
```

---

## Persistence test

Create a task through the frontend.

Then stop and remove the Compose containers:

```powershell
docker compose down
```

Start the stack again:

```powershell
docker compose up -d
```

Open:

```text
http://localhost:5000/
```

The task should still be visible because:

```text
docker compose down
→ removes containers and Compose network
→ preserves named volume

docker compose up -d
→ creates new containers
→ mounts existing named volume
→ PostgreSQL reuses existing data
```

---

## Stop versus remove commands

Stop services but keep containers:

```powershell
docker compose stop
```

Start already-created stopped services:

```powershell
docker compose start
```

Stop and remove containers plus the Compose network:

```powershell
docker compose down
```

Stop and remove containers, network, and named volumes:

```powershell
docker compose down -v
```

> `docker compose down -v` deletes the PostgreSQL volume and all saved tasks. Use it only for an intentional clean reset.

---

## What passed

- Created `compose.yaml`.
- Defined Flask and PostgreSQL as Compose services.
- Built the Flask image through Compose.
- Created an automatic private Compose network.
- Created a persistent PostgreSQL named volume.
- Used `task-db` as the database hostname through Compose DNS.
- Added a PostgreSQL health check.
- Started Flask only after PostgreSQL became healthy.
- Opened the Flask frontend at `http://localhost:5000/`.
- Verified API and database communication through the Compose-managed stack.
- Confirmed tasks survive `docker compose down` followed by `docker compose up -d`.

---

## Key learnings

- Docker Compose defines multi-container applications in a single YAML file.
- A service represents one component of an application.
- Compose automatically creates a private network for services.
- Service names work as internal hostnames through Docker DNS.
- Compose manages environment variables, ports, volumes, health checks, and startup dependencies.
- A health check confirms PostgreSQL is ready, not merely running.
- `depends_on` with `condition: service_healthy` prevents premature Flask startup.
- Named volumes keep PostgreSQL data after containers are removed.
- `docker compose down` preserves data volumes.
- `docker compose down -v` removes data volumes.

---

## Next step

Continue Kubernetes Day 4 by using a ConfigMap to provide non-sensitive application configuration through:

1. environment variables; and  
2. mounted configuration files.
# Docker Day 6 - PostgreSQL Persistent Storage with a Named Volume

## Goal

Make PostgreSQL data survive database-container deletion and recreation.

Before this task, the Flask Task API was connected to PostgreSQL through `task-api-network`, but PostgreSQL stored data only in its container filesystem. If the `task-db` container was removed, the data could be lost.

The goal was to store PostgreSQL data in a named Docker volume.

---

## Starting point

The application was already working with Flask, PostgreSQL, Docker, and a browser frontend.

```text
Browser / PowerShell
→ task-api container
→ task-api-network
→ task-db PostgreSQL container
→ tasks table
```

The Flask API was already reading and writing tasks in PostgreSQL.

Example saved tasks:

```text
Store tasks in PostgreSQL
to do persistent storage as my next task
```

---

## What I added

Created a named Docker volume:

```text
task-db-data
```

Mounted it into the PostgreSQL container at:

```text
/var/lib/postgresql/data
```

The new setup became:

```text
Browser / PowerShell
→ task-api container
→ task-api-network
→ task-db PostgreSQL container
→ task-db-data named Docker volume
```

---

## Why a named volume is needed

A Docker container has its own writable filesystem.

If PostgreSQL stores data only inside the `task-db` container, then removing that container can remove the database files and saved tasks.

A named Docker volume exists independently from the container.

```text
Remove task-db container
→ task-db-data volume remains
→ create a new task-db container using the same volume
→ PostgreSQL reuses existing database files
→ saved tasks remain available
```

---

## Create named volume

Command used:

```powershell
docker volume create task-db-data
```

This created a Docker-managed named volume:

```text
task-db-data
```

Useful commands:

```powershell
docker volume ls
docker volume inspect task-db-data
```

---

## Remove old PostgreSQL container

The old database container was created without a volume.

Container mounts cannot be added to an already-created container, so the old container had to be removed first:

```powershell
docker rm -f task-db
```

Important:

```text
docker rm -f task-db
```

removes the container only.

It does not remove a named volume unless explicitly told to do so.

---

## Run PostgreSQL with the named volume

PostgreSQL was recreated with the named volume mounted:

```powershell
docker run -d --name task-db `
  --network task-api-network `
  -v task-db-data:/var/lib/postgresql/data `
  -e POSTGRES_DB=tasks `
  -e POSTGRES_USER=taskuser `
  -e POSTGRES_PASSWORD=taskpassword `
  postgres:16
```

---

## PostgreSQL command explanation

| Part | Meaning |
|---|---|
| `docker run` | Create and start a new container. |
| `-d` | Run the container in the background. |
| `--name task-db` | Name the PostgreSQL container `task-db`. |
| `--network task-api-network` | Attach PostgreSQL to the private Docker network used by the Flask API. |
| `-v task-db-data:/var/lib/postgresql/data` | Mount the named volume where PostgreSQL stores database files. |
| `-e POSTGRES_DB=tasks` | Create/use the database named `tasks`. |
| `-e POSTGRES_USER=taskuser` | Create/use PostgreSQL user `taskuser`. |
| `-e POSTGRES_PASSWORD=taskpassword` | Set database password for local learning. |
| `postgres:16` | Use the official PostgreSQL version 16 image. |

---

## Volume mount explanation

The most important part of the command is:

```powershell
-v task-db-data:/var/lib/postgresql/data
```

It means:

```text
Docker named volume: task-db-data
        ↓
Mounted inside PostgreSQL container at:
/var/lib/postgresql/data
```

PostgreSQL stores its database files in:

```text
/var/lib/postgresql/data
```

So the database files are now stored in the Docker volume instead of being tied only to the container filesystem.

---

## Verify the volume mount

Command used:

```powershell
docker inspect task-db --format "{{json .Mounts}}"
```

Output:

```json
[
  {
    "Type": "volume",
    "Name": "task-db-data",
    "Source": "/var/lib/docker/volumes/task-db-data/_data",
    "Destination": "/var/lib/postgresql/data",
    "RW": true
  }
]
```

Important details:

```text
Type: volume
Name: task-db-data
Destination: /var/lib/postgresql/data
```

This confirmed that the volume was mounted correctly.

---

## Verify PostgreSQL is ready

Command used:

```powershell
docker logs task-db
```

Important output:

```text
database system is ready to accept connections
```

This confirmed that the new PostgreSQL container started successfully and was ready for the Flask API.

---

## Run the Flask API container

The Flask API needs the same Docker network and database environment variables.

```powershell
docker run -d --name task-api `
  --network task-api-network `
  --restart unless-stopped `
  -e PORT=5000 `
  -e DATABASE_HOST=task-db `
  -e DATABASE_PORT=5432 `
  -e DATABASE_NAME=tasks `
  -e DATABASE_USER=taskuser `
  -e DATABASE_PASSWORD=taskpassword `
  -p 5000:5000 `
  docker-task-api:latest
```

The API connects to PostgreSQL using:

```text
DATABASE_HOST=task-db
```

Docker DNS resolves `task-db` to the database container’s internal IP address.

---

## Persistence verification

After the volume-backed PostgreSQL container was running, the Flask API was checked:

```powershell
Invoke-RestMethod http://localhost:5000/tasks
```

Previously saved tasks were still visible.

This proved the persistence flow:

```text
Old PostgreSQL container removed
→ task-db-data named volume remained
→ new PostgreSQL container mounted task-db-data
→ PostgreSQL reused its database files
→ saved tasks were still available through Flask API
```

The data remained available even though the PostgreSQL container itself was recreated.

---

## What passed

- Created the named volume `task-db-data`.
- Mounted the volume at PostgreSQL’s data directory.
- Verified the volume mount using `docker inspect`.
- Started PostgreSQL successfully with the named volume.
- Confirmed PostgreSQL was ready to accept connections.
- Ran the Flask API with PostgreSQL database environment variables.
- Verified previous tasks were still available after PostgreSQL container recreation.
- Proved that database data persisted independently from the `task-db` container.

---

## Key learnings

- Containers are temporary; data stored only inside them can be lost when they are removed.
- A named Docker volume is managed separately from a container.
- Named volumes survive container deletion.
- PostgreSQL stores its data in `/var/lib/postgresql/data`.
- Mounting `task-db-data` at that path makes the database persistent.
- Container settings such as volume mounts are defined when the container is created.
- `docker inspect` can verify exactly where a volume is mounted.
- Docker volumes are the foundation for later Docker Compose volumes and Kubernetes PersistentVolumeClaims.

---

## Useful commands practised

Create volume:

```powershell
docker volume create task-db-data
```

List volumes:

```powershell
docker volume ls
```

Inspect a volume:

```powershell
docker volume inspect task-db-data
```

Inspect container mounts:

```powershell
docker inspect task-db --format "{{json .Mounts}}"
```

Remove database container:

```powershell
docker rm -f task-db
```

Create volume-backed PostgreSQL container:

```powershell
docker run -d --name task-db `
  --network task-api-network `
  -v task-db-data:/var/lib/postgresql/data `
  -e POSTGRES_DB=tasks `
  -e POSTGRES_USER=taskuser `
  -e POSTGRES_PASSWORD=taskpassword `
  postgres:16
```

Check PostgreSQL logs:

```powershell
docker logs task-db
```

Test task data through Flask API:

```powershell
Invoke-RestMethod http://localhost:5000/tasks
```

---

## Final summary

The Flask Task Manager now uses a persistent PostgreSQL database.

```text
Browser / PowerShell
→ Flask task-api container
→ task-api-network
→ task-db PostgreSQL container
→ task-db-data named volume
```

The PostgreSQL container can now be removed and recreated without losing database data, as long as the new container mounts the same named volume.

---

## Next step

Replace the manual Docker commands with Docker Compose.

Docker Compose will define the Flask API, PostgreSQL database, network, volume, environment variables, and startup configuration in one `compose.yaml` file.

The complete application stack will then start with:

```powershell
docker compose up -d
```
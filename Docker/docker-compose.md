# Docker Compose Command Handbook

Docker Compose is a tool for defining and running multi-container Docker applications using YAML configuration files.

It is particularly useful when an application contains multiple services, such as:
- FastAPI backend
- Streamlit frontend
- PostgreSQL database
- Redis cache

---

# 1. Docker Compose Basics

## 1.1 Check Docker Compose Version

```bash
docker compose version
```

Displays the installed Docker Compose version.

## 1.2 Start Services

```bash
docker compose up
```

Creates and starts all services defined in the Compose configuration.

## 1.3 Start Services in Background

```bash
docker compose up -d
```

Runs services in detached mode.

`-d` means detached mode.

## 1.4 Build and Start Services

```bash
docker compose up --build
```

Builds or rebuilds service images before starting containers.

## 1.5 Build and Start in Background

```bash
docker compose up -d --build
```

Builds images and starts containers in detached mode.

## 1.6 Stop Services

```bash
docker compose stop
```

Stops running services without removing their containers.

## 1.7 Stop and Remove Services

```bash
docker compose down
```

Stops and removes project containers and networks.

## 1.8 Stop and Remove Services with Volumes

```bash
docker compose down -v
```

Also removes project-managed named and anonymous volumes.

**Warning:** Persistent data stored in these volumes may be permanently lost.

---

# 2. Container and Service Management

## 2.1 List Running Services

```bash
docker compose ps
```

Displays containers associated with the current Compose project.

## 2.2 List All Containers

```bash
docker compose ps -a
```

Displays running and stopped project containers.

## 2.3 Start a Specific Service

```bash
docker compose start backend
```

Starts an existing stopped backend container.

## 2.4 Stop a Specific Service

```bash
docker compose stop backend
```

Stops only the backend service.

## 2.5 Restart a Specific Service

```bash
docker compose restart backend
```

Restarts the backend service.

## 2.6 Restart All Services

```bash
docker compose restart
```

Restarts all project services.

---

# 3. Building Images

## 3.1 Build All Service Images

```bash
docker compose build
```

Builds images for services that have a build configuration.

## 3.2 Build Without Cache

```bash
docker compose build --no-cache
```

Builds images without using cached build layers.

## 3.3 Build a Specific Service

```bash
docker compose build backend
```

Builds only the backend image.

## 3.4 Pull Service Images

```bash
docker compose pull
```

Downloads configured service images from their registries.

## 3.5 Force Recreate Containers

```bash
docker compose up -d --force-recreate
```

Recreates containers even if Compose determines that their configuration has not changed.

---

# 4. Logs and Debugging

## 4.1 View All Service Logs

```bash
docker compose logs
```

Displays logs from all services.

## 4.2 Follow Logs

```bash
docker compose logs -f
```

Continuously displays new log entries.

## 4.3 View Specific Service Logs

```bash
docker compose logs backend
```

Displays backend logs only.

## 4.4 Display Recent Logs

```bash
docker compose logs --tail 50 backend
```

Displays the last 50 lines from the backend service.

## 4.5 Display Logs with Timestamps

```bash
docker compose logs -t
```

Includes timestamps in log output.

## 4.6 View Logs from a Specific Service

```bash
docker compose logs -f frontend
```

Continuously monitors the frontend service.

---

# 5. Executing Commands Inside Containers

## 5.1 Open Backend Shell

```bash
docker compose exec backend bash
```

Opens an interactive Bash shell inside the running backend service.

If Bash is unavailable:

```bash
docker compose exec backend sh
```

## 5.2 Execute a Single Command

```bash
docker compose exec backend python --version
```

Checks the Python version inside the backend container.

## 5.3 Run a One-Time Command

```bash
docker compose run backend python --version
```

Creates a one-off container using the backend service configuration and runs the specified command.

Unlike `exec`, `run` creates a new container.

## 5.4 Execute a Command Without Starting Dependencies

```bash
docker compose run --no-deps backend python --version
```

Runs a one-off command without starting linked dependency services.

---

# 6. Docker Compose Configuration

The default configuration filename is:

```text
compose.yaml
```

Other supported common filenames include:

```text
compose.yml
docker-compose.yaml
docker-compose.yml
```

## 6.1 Validate Configuration

```bash
docker compose config
```

Validates and displays the resolved

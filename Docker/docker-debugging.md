# Docker Debugging & Troubleshooting Handbook

A practical guide to diagnosing and fixing common Docker errors while developing and deploying applications.

# 1. Docker Engine and Daemon Issues

## 1.1 Check Docker Client and Server

```bash
docker version
```

Displays Docker client and server versions.

If only Client information appears or the command reports a connection error, the Docker CLI cannot communicate with the Docker Engine.

## 1.2 Check Docker Engine Information

```bash
docker info
```

Displays Docker Engine configuration and runtime information.

## 1.3 Check Docker Contexts

```bash
docker context ls
```

Lists available Docker contexts.

## 1.4 Check Current Context

```bash
docker context show
```

Displays the currently selected Docker context.

## 1.5 Switch Docker Context

```bash
docker context use desktop-linux
```

Switches to the Docker Desktop Linux context, if available.

## 1.6 Inspect Docker Context

```bash
docker context inspect desktop-linux
```

Displays detailed information about the selected context.

---

# 2. Docker Desktop and WSL Troubleshooting

## 2.1 Restart WSL

Run in Windows PowerShell:

```powershell
wsl --shutdown
```

Stops all running WSL distributions and the WSL 2 utility VM.

Reopen Ubuntu afterward.

## 2.2 Check Installed WSL Distributions

```powershell
wsl --list --verbose
```

Displays installed distributions, their states and WSL versions.

## 2.3 Update WSL

```powershell
wsl --update
```

Updates the WSL components.

## 2.4 Check Docker Desktop Integration

In Docker Desktop:

1. Open Settings.
2. Navigate to Resources → WSL Integration.
3. Enable integration for your Ubuntu distribution.
4. Apply changes and restart Docker Desktop.

## 2.5 Common Error: Docker API Connection Failed

Example:

```text
failed to connect to the docker API at
npipe:////./pipe/dockerDesktopLinuxEngine

The system cannot find the file specified.
```

Possible causes:

- Docker Desktop is not running.
- Docker Engine has not started.
- WSL integration is disabled.
- Incorrect Docker context is selected.

Troubleshooting:

```bash
docker context ls
docker context show
docker version
docker info
```

Also verify that Docker Desktop is running on Windows.

**Important:** `wsl --shutdown` restarts WSL, not Docker Desktop itself.

---

# 3. Container Debugging

## 3.1 List All Containers

```bash
docker ps -a
```

Displays running and stopped containers.

## 3.2 Inspect a Container

```bash
docker inspect container_name
```

Displays detailed container configuration, networking, mounts and runtime information.

## 3.3 View Container Logs

```bash
docker logs container_name
```

Displays standard output and error logs.

## 3.4 Follow Container Logs

```bash
docker logs -f container_name
```

Continuously displays new log entries.

## 3.5 Display Recent Logs

```bash
docker logs --tail 50 container_name
```

Displays the last 50 log lines.

## 3.6 Display Logs with Timestamps

```bash
docker logs -t container_name
```

Includes timestamps in the output.

## 3.7 Execute a Shell Inside a Container

```bash
docker exec -it container_name bash
```

Opens an interactive Bash shell inside a running container.

If Bash is unavailable:

```bash
docker exec -it container_name sh
```

## 3.8 Check Container Processes

```bash
docker top container_name
```

Displays processes running inside the container.

## 3.9 Check Container Resource Usage

```bash
docker stats
```

Displays real-time CPU, memory, network and block I/O usage.

## 3.10 Check Container Exit Code

```bash
docker inspect -f '{{.State.ExitCode}}' container_name
```

Displays the container's exit code.

An exit code of `0` generally indicates successful completion. A nonzero exit code generally indicates an error.

---

# 4. Common Container Errors

## 4.1 Container Exits Immediately

Check:

```bash
docker ps -a
docker logs container_name
docker inspect container_name
```

Possible causes:

- Application crashes.
- Incorrect CMD or ENTRYPOINT.
- Missing dependencies.
- Invalid environment variables.
- Application finishes its execution normally.

Remember: Docker containers stop when their main process exits.

## 4.2 Container Keeps Restart

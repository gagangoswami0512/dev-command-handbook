# WSL Command Handbook

Useful Windows Subsystem for Linux commands for managing Ubuntu and its integration with Windows.

## 1. WSL Information

### Check WSL Version

```powershell
wsl --version
```

Displays WSL component versions.

### List Installed Distributions

```powershell
wsl --list --verbose
```

Displays installed Linux distributions and their WSL versions.

### Check Default Distribution

```powershell
wsl --status
```

Displays WSL configuration and default distribution information.

## 2. WSL Management

### Start Default Distribution

```powershell
wsl
```

Starts the default Linux distribution.

### Open a Specific Distribution

```powershell
wsl -d Ubuntu
```

Starts Ubuntu.

### Shut Down WSL

```powershell
wsl --shutdown
```

Terminates all running WSL distributions and the WSL 2 utility VM.

### Terminate a Distribution

```powershell
wsl --terminate Ubuntu
```

Stops the specified distribution.

### Update WSL

```powershell
wsl --update
```

Updates WSL.

## 3. Windows and Linux File Access

### Access Windows Files from WSL

```bash
cd /mnt/c/Users/
```

Accesses the Windows C: drive from Ubuntu.

### Open Current WSL Directory in Windows Explorer

```bash
explorer.exe .
```

Opens the current directory in Windows File Explorer.

### Open Current Directory in VS Code

```bash
code .
```

Opens the current WSL directory in Visual Studio Code.

## 4. Run Windows Commands from WSL

```bash
cmd.exe /c dir
```

Executes a Windows command from WSL.

```bash
powershell.exe
```

Starts Windows PowerShell from WSL.

## 5. Docker and WSL Integration

### Check Docker Version

```bash
docker --version
```

Displays the installed Docker CLI version.

### Check Docker Engine

```bash
docker info
```

Displays Docker Engine information.

### List Containers

```bash
docker ps -a
```

Displays all containers.

### Troubleshoot Docker Desktop Integration

1. Open Docker Desktop.
2. Navigate to Settings → Resources → WSL Integration.
3. Enable integration for your Ubuntu distribution.
4. Apply changes and restart Docker Desktop.

---

**Maintained as part of the Developer Command Handbook.**

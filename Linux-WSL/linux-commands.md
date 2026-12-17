# Linux Command Handbook

A practical reference for commonly used Linux terminal commands with explanations and examples.

## 1. Directory Navigation

### 1.1 Print Working Directory

```bash
pwd
```
Displays the current working directory.

### 1.2 List Files and Directories

```bash
ls
```
Lists files and directories.

```bash
ls -l
```
Displays detailed information such as permissions, ownership, size and modification date.

```bash
ls -a
```
Displays hidden files and directories as well.

```bash
ls -lh
```
Displays file sizes in human-readable format.

### 1.3 Change Directory

```bash
cd folder_name
```
Moves into a directory.

```bash
cd ..
```
Moves one directory backward (to the parent directory).

```bash
cd ~
```
Moves to the home directory.

```bash
cd -
```
Returns to the previous working directory.

### 1.4 Clear Terminal

```bash
clear
```
Clears the terminal screen.

---

## 2. File and Directory Management

### 2.1 Create a Directory

```bash
mkdir project
```
Creates a directory named project.

```bash
mkdir -p parent/child
```
Creates nested directories, including missing parent directories.

### 2.2 Create an Empty File

```bash
touch file.txt
```
Creates an empty file if it doesn't exist. If it exists, updates its modification timestamp.

### 2.3 Copy Files

```bash
cp source.txt destination.txt
```
Copies a file.

```bash
cp -r source_folder destination_folder
```
Copies a directory recursively.

### 2.4 Move or Rename Files

```bash
mv old.txt new.txt
```
Renames a file.

```bash
mv file.txt folder/
```
Moves a file into another directory.

### 2.5 Remove Files

```bash
rm file.txt
```
Deletes a file.

```bash
rm -r folder
```
Deletes a directory and its contents recursively.

**Warning:** Deleted files using `rm` generally cannot be recovered through a normal recycle bin.

---

## 3. Viewing File Contents

### 3.1 Display Entire File

```bash
cat filename.txt
```
Displays the contents of a file.

### 3.2 View File Page by Page

```bash
less filename.txt
```
Allows navigation through large files.

### 3.3 Display First Lines

```bash
head filename.txt
```
Displays the first 10 lines.

```bash
head -n 20 filename.txt
```
Displays the first 20 lines.

### 3.4 Display Last Lines

```bash
tail filename.txt
```
Displays the last 10 lines.

```bash
tail -f application.log
```
Continuously displays new lines added to a log file.

---

## 4. Searching Files and Text

### 4.1 Search for a File

```bash
find . -name "filename.txt"
```
Searches for a file by name starting from the current directory.

### 4.2 Search Text Inside Files

```bash
grep "error" application.log
```
Searches for a specific word or pattern.

```bash
grep -i "error" application.log
```
Performs a case-insensitive search.

```bash
grep -r "import pandas" .
```
Searches recursively through files in the current directory.

```bash
grep -n "error" application.log
```
Displays matching line numbers.

---

## 5. File Permissions

### 5.1 View Permissions

```bash
ls -l
```
Displays file permissions.

Example:

```text
-rwxr-xr-- 1 user user 1024 file.sh
```

### 5.2 Change Permissions

```bash
chmod +x script.sh
```
Adds execute permission.

```bash
chmod 755 script.sh
```
Sets permissions to:
- Owner: read, write, execute
- Group: read, execute
- Others: read, execute

### 5.3 Change Ownership

```bash
sudo chown username:groupname file.txt
```
Changes file ownership.

---

## 6. System Information

### 6.1 Display Linux Information

```bash
uname -a
```
Displays kernel and system information.

### 6.2 Check Disk Space

```bash
df -h
```
Displays available and used filesystem disk space.

### 6.3 Check Directory Size

```bash
du -sh folder/
```
Displays the total size of a directory.

### 6.4 Check Memory Usage

```bash
free -h
```
Displays RAM and swap usage.

### 6.5 View Running Processes

```bash
ps aux
```
Displays running processes.

```bash
top
```
Displays real-time process and resource usage.

---

## 7. Process Management

### 7.1 Find a Process

```bash
ps aux | grep python
```
Searches for processes containing the word python.

### 7.2 Stop a Process

```bash
kill PID
```
Requests a process to terminate.

```bash
kill -9 PID
```
Forcefully terminates a process. Use only when normal termination fails.

### 7.3 Run a Process in the Background

```bash
python app.py &
```
Starts the process in the background.

### 7.4 Display Background Jobs

```bash
jobs
```
Lists jobs started in the current shell.

---

## 8. Package Management (Ubuntu)

### 8.1 Update Package Information

```bash
sudo apt update
```
Downloads the latest package information from configured repositories.

### 8.2 Upgrade Installed Packages

```bash
sudo apt upgrade
```
Installs available package updates.

### 8.3 Install a Package

```bash
sudo apt install package_name
```
Installs a package.

### 8.4 Remove a Package

```bash
sudo apt remove package_name
```
Removes an installed package.

### 8.5 Search for a Package

```bash
apt search package_name
```
Searches available packages.

---

## 9. Networking Commands

### 9.1 Check IP Configuration

```bash
ip addr
```
Displays network interfaces and IP addresses.

### 9.2 Test Network Connectivity

```bash
ping google.com
```
Tests connectivity to a remote host.

### 9.3 Check DNS Resolution

```bash
nslookup google.com
```
Looks up DNS information.

### 9.4 Check Listening Ports

```bash
ss -tuln
```
Displays listening TCP and UDP ports.

### 9.5 Download Files

```bash
wget https://example.com/file.zip
```
Downloads a file from a URL.

```bash
curl -O https://example.com/file.zip
```
Downloads a file using curl.

---

## 10. Pipes and Redirection

### 10.1 Pipe Operator

```bash
ls -l | grep ".py"
```
Passes the output of one command as input to another.

### 10.2 Output Redirection

```bash
echo "Hello" > file.txt
```
Writes output to a file, replacing its existing contents.

```bash
echo "World" >> file.txt
```
Appends output to the end of a file.

### 10.3 Error Redirection

```bash
python app.py 2> error.log
```
Redirects standard error output into a file.

---

## 11. Useful Shortcuts

| Shortcut | Function |
|---|---|
| Ctrl + C | Interrupt current process |
| Ctrl + Z | Suspend current foreground process |
| Ctrl + D | Exit shell or send EOF |
| Ctrl + L | Clear terminal |
| Ctrl + R | Search command history |
| Tab | Autocomplete commands and paths |
| ↑ / ↓ | Navigate command history |

---

## 12. Important Concepts

| Concept | Explanation |
|---|---|
| `sudo` | Executes a command with elevated privileges |
| `~` | Home directory |
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `PATH` | Directories searched for executable commands |
| `PATH variable` | Environment variable containing executable search paths |
| `stdin` | Standard input |
| `stdout` | Standard output |
| `stderr` | Standard error |
| `PID` | Process ID |
| `root` | Superuser account |

---

**Maintained as part of the Developer Command Handbook.**

# Python Virtual Environment (venv) Command Handbook

A practical reference for creating, activating, managing and troubleshooting Python virtual environments.

## 1. What is a Virtual Environment?

A virtual environment is an isolated Python environment that maintains its own installed packages and dependencies.

It helps prevent dependency conflicts between different projects.

For example:

- Project A uses pandas 2.x.
- Project B uses pandas 3.x.
- Both projects can have separate environments.

---

## 2. Creating Virtual Environments

### 2.1 Create an Environment

```bash
python -m venv .venv
```

Creates a virtual environment named `.venv`.

### 2.2 Create an Environment with a Different Name

```bash
python -m venv myenv
```

Creates an environment named `myenv`.

### 2.3 Create an Environment Using a Specific Python Version

```bash
python3.12 -m venv .venv
```

Creates an environment using Python 3.12, provided that version is installed.

### 2.4 Create an Environment in a Specific Location

```bash
python -m venv /path/to/project/.venv
```

Creates an environment at the specified location.

---

## 3. Activating Virtual Environments

### 3.1 Linux / Ubuntu / WSL

```bash
source .venv/bin/activate
```

Activates the virtual environment.

### 3.2 Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

Activates the environment in PowerShell.

### 3.3 Windows Command Prompt

```cmd
.venv\Scripts\activate.bat
```

Activates the environment in CMD.

### 3.4 Git Bash

```bash
source .venv/Scripts/activate
```

Activates the environment in Git Bash on Windows.

---

## 4. Deactivating Virtual Environments

```bash
deactivate
```

Deactivates the currently active virtual environment and returns to the normal shell environment.

---

## 5. Checking Active Environment

### 5.1 Check Python Version

```bash
python --version
```

Displays the Python version being used.

### 5.2 Check Python Executable Location

```bash
which python
```

On Linux/WSL, displays the active Python executable path.

### 5.3 Check Environment Prefix

```bash
python -c "import sys; print(sys.prefix)"
```

Displays the active environment's prefix.

### 5.4 Compare System and Environment Python

```bash
python -c "import sys; print(sys.prefix); print(sys.base_prefix)"
```

When running inside a standard virtual environment, these paths are normally different.

### 5.5 Check Whether an Environment Is Active

```bash
python -c "import sys; print(sys.prefix != sys.base_prefix)"
```

Returns `True` when running inside a standard virtual environment.

---

## 6. Installing Packages Inside venv

### 6.1 Upgrade pip

```bash
python -m pip install --upgrade pip
```

Upgrades pip in the active environment.

### 6.2 Install a Package

```bash
pip install numpy
```

Installs NumPy inside the active environment.

### 6.3 Install Multiple Packages

```bash
pip install pandas numpy matplotlib scikit-learn
```

Installs multiple packages.

### 6.4 List Installed Packages

```bash
pip list
```

Displays packages installed in the active environment.

### 6.5 Uninstall a Package

```bash
pip uninstall pandas
```

Removes a package from the active environment.

---

## 7. Managing Dependencies

### 7.1 Generate requirements.txt

```bash
pip freeze > requirements.txt
```

Exports installed packages and their versions.

### 7.2 Install Dependencies

```bash
pip install -r requirements.txt
```

Installs dependencies listed in requirements.txt.

### 7.3 Check Installed Package Dependencies

```bash
pip check
```

Checks for incompatible or missing dependencies.

---

## 8. Removing Virtual Environments

### Linux / Ubuntu / WSL

```bash
rm -rf .venv
```

Deletes the virtual environment directory.

### Windows PowerShell

```powershell
Remove-Item -Recurse -Force .venv
```

Deletes the environment directory in PowerShell.

**Important:** Deleting a virtual environment does not uninstall Python itself or delete your project source files.

---

## 9. Recreating a Virtual Environment

Sometimes an environment becomes corrupted or needs to be recreated.

```bash
deactivate
rm -rf .venv
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

This removes the old environment and creates a fresh one with the documented dependencies.

---

## 10. Troubleshooting

### 10.1 Error: No module named venv

On Ubuntu / WSL, install the venv package:

```bash
sudo apt update
sudo apt install python3-venv
```

For a version-specific installation, use the corresponding package if available, for

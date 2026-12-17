# Python Command Handbook

A practical reference for Python interpreter commands, execution, debugging and development workflows.

## 1. Python Version and Installation

### Check Python Version

```bash
python --version
```

Displays the installed Python version.

```bash
python3 --version
```

Checks the Python 3 version.

### Locate Python Executable

```bash
which python
```

Displays the location of the Python executable.

```bash
which python3
```

Displays the location of Python 3.

### Display Python Installation Details

```bash
python -c "import sys; print(sys.executable)"
```

Displays the exact Python interpreter path.

```bash
python -c "import sys; print(sys.version)"
```

Displays detailed Python version information.

## 2. Execute Python Programs

### Run a Python File

```bash
python main.py
```

Executes a Python script.

### Run Python in Interactive Mode

```bash
python
```

Starts the Python interactive interpreter.

### Execute a Single Python Statement

```bash
python -c "print('Hello World')"
```

Executes Python code directly from the terminal.

### Run a Python Module

```bash
python -m module_name
```

Executes a module as a script.

Example:

```bash
python -m http.server 8000
```

Starts a simple HTTP server on port 8000.

## 3. Python Compilation

### Compile a Python File

```bash
python -m py_compile main.py
```

Compiles a Python source file into bytecode and reports syntax errors.

### Compile All Python Files

```bash
python -m compileall .
```

Compiles Python files in the current directory and subdirectories.

## 4. Python Debugging

### Run Python Debugger

```bash
python -m pdb main.py
```

Starts the built-in Python debugger.

### Check Syntax

```bash
python -m py_compile main.py
```

Checks whether a Python file has valid syntax.

### Display Module Information

```bash
python -c "import pandas; print(pandas.__file__)"
```

Displays the location from which a module is imported.

## 5. Python Environment Information

### Display Environment Variables

```bash
python -c "import os; print(os.environ)"
```

Displays environment variables accessible to Python.

### Display Python Search Paths

```bash
python -c "import sys; print(sys.path)"
```

Displays directories searched by Python when importing modules.

### Display Installed Python Modules

```bash
python -m pip list
```

Displays installed packages in the active Python environment.

---

**Maintained as part of the Developer Command Handbook.**

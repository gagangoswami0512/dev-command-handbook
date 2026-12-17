# Python pip Command Handbook

pip is Python's package installer. It is used to install, update, remove and manage Python packages.

## 1. Check pip Version

```bash
pip --version
```

Displays the installed pip version.

Recommended alternative:

```bash
python -m pip --version
```

Ensures pip runs through the selected Python interpreter.

## 2. Install Packages

### Install a Package

```bash
pip install pandas
```

Installs the pandas library.

### Install Multiple Packages

```bash
pip install numpy pandas matplotlib scikit-learn
```

Installs multiple packages together.

### Install a Specific Version

```bash
pip install pandas==2.2.3
```

Installs a specific package version.

### Upgrade a Package

```bash
pip install --upgrade pandas
```

Updates pandas to the latest compatible version.

### Install from requirements.txt

```bash
pip install -r requirements.txt
```

Installs all dependencies listed in the requirements file.

## 3. Uninstall Packages

```bash
pip uninstall pandas
```

Uninstalls a package.

```bash
pip uninstall -y pandas
```

Uninstalls without asking for confirmation.

## 4. Inspect Installed Packages

### List Installed Packages

```bash
pip list
```

Displays installed packages and their versions.

### Show Package Details

```bash
pip show pandas
```

Displays package information, version, installation location and dependencies.

### Check Dependency Compatibility

```bash
pip check
```

Checks whether installed packages have compatible dependencies.

## 5. requirements.txt Management

### Generate requirements.txt

```bash
pip freeze > requirements.txt
```

Exports installed package versions into a requirements file.

### Install Dependencies

```bash
pip install -r requirements.txt
```

Installs dependencies from the file.

### Display Requirements

```bash
cat requirements.txt
```

Displays the contents of the requirements file.

## 6. Download Packages Without Installing

```bash
pip download pandas
```

Downloads the package and its dependencies into the current directory.

## 7. Clear pip Cache

```bash
pip cache purge
```

Removes cached package files.

## 8. Useful Notes

- Prefer `python -m pip` to ensure you're using pip associated with the intended Python interpreter.
- Activate your virtual environment before installing dependencies.
- Use `requirements.txt` to document project dependencies.
- Avoid blindly using `pip freeze` from an environment containing unrelated packages.
- Pin dependency versions when reproducible installations are important.

---

**Maintained as part of the Developer Command Handbook.**

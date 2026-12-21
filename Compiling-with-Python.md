# Compiling with Python

This page provides a detailed guide on how to build and package Editorial from source on **Windows**, **macOS**, and **Linux** into standalone, runnable executables.

Editorial is built using **Python 3**, **Tkinter** for the user interface, **spaCy** for NLP/text analysis, **pyspellchecker** for spelling features, and **python-docx** for native Word (`.docx`) support. It uses **PyInstaller** to compile the codebase into native binaries.

> [!NOTE]
> PyInstaller packages the application into a binary specific to the platform on which you run it. It does **not** support cross-compilation (e.g., you cannot build a macOS executable from Windows or vice versa). You must run the compilation steps on the target operating system.

---

## Prerequisites (All Platforms)

1. **Python 3.8+** installed on your system.
2. The project source downloaded or cloned locally.
3. A python virtual environment (`.venv`) set up inside the project folder:
   ```bash
   python -m venv .venv
   ```

---

## Windows Compilation

On Windows, you can package the app with a single automated PowerShell script or use manual commands.

### Option A: Automated Packaging (Recommended)
This method compiles the binary, updates installer configurations, and bundles it as a portable ZIP and an executable installer (requires Inno Setup).

1. Open PowerShell in the project directory.
2. Run the packaging script with your target version:
   ```powershell
   .\scripts\package.ps1 -Version 2.0.0
   ```
3. Locate the output files in the `release/` folder:
   - `Editorial-Setup-X.Y.Z.exe` (Windows Installer)
   - `Editorial-X.Y.Z-portable.zip` (Portable Package)

### Option B: Manual Command Line
If you do not want to use PowerShell or Inno Setup:

1. Activate your virtual environment and install dependencies:
   ```powershell
   & .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```
2. Build the `.exe` file:
   ```powershell
   pyinstaller --noconfirm --clean --onefile --windowed --name Editorial --collect-all en_core_web_sm --collect-all pyspellchecker editorial.py
   ```
3. Extract dictionary and copy configuration files to the output `dist/` directory:
   ```powershell
   python -c "import gzip, json, pkgutil; open('dist/dictionary.json', 'w', encoding='utf-8').write(json.dumps(json.loads(gzip.decompress(pkgutil.get_data('spellchecker', 'resources/en.json.gz')).decode('utf-8')), indent=2))"
   copy cliches.txt dist\
   copy redundancies.txt dist\
   xcopy /E /I help dist\help
   ```

---

## macOS Compilation

To build a native macOS application bundle (`.app`) or Mach-O executable:

1. Open Terminal in the project directory.
2. Activate your virtual environment and install dependencies:
   ```bash
   source .venv/bin/activate
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```
3. Compile the application using PyInstaller:
   ```bash
   pyinstaller --noconfirm --clean --onefile --windowed --name Editorial --collect-all en_core_web_sm --collect-all pyspellchecker editorial.py
   ```
4. Copy the resource configuration files and dictionary to the `dist/` directory:
   ```bash
   python3 -c "import gzip, json, pkgutil; open('dist/dictionary.json', 'w', encoding='utf-8').write(json.dumps(json.loads(gzip.decompress(pkgutil.get_data('spellchecker', 'resources/en.json.gz')).decode('utf-8')), indent=2))"
   cp cliches.txt dist/
   cp redundancies.txt dist/
   cp -r help dist/
   ```

> [!WARNING]
> **macOS Gatekeeper Warnings**:
> Built macOS binaries/bundles are unsigned. If you share the compiled `Editorial.app` with other macOS users, Gatekeeper will block it by default with a warning.
> To distribute it cleanly, it requires signing and notarization via an Apple Developer Account. Alternatively, users can bypass the warning by right-clicking the app and selecting **Open**, or running the command:
> `xattr -cr /path/to/Editorial.app`

---

## Linux Compilation

To build a native Linux ELF executable:

1. **Install Tkinter**: On many Linux distributions, Tkinter is not installed by default with Python. Use your system package manager to install it first:
   * **Ubuntu/Debian**:
     ```bash
     sudo apt update
     sudo apt install python3-tk
     ```
   * **Fedora/RHEL**:
     ```bash
     sudo dnf install python3-tkinter
     ```
2. Activate your virtual environment and install dependencies:
   ```bash
   source .venv/bin/activate
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```
3. Compile the application using PyInstaller:
   ```bash
   pyinstaller --noconfirm --clean --onefile --windowed --name Editorial --collect-all en_core_web_sm --collect-all pyspellchecker editorial.py
   ```
4. Copy the dictionary and configuration files to the output `dist/` directory:
   ```bash
   python3 -c "import gzip, json, pkgutil; open('dist/dictionary.json', 'w', encoding='utf-8').write(json.dumps(json.loads(gzip.decompress(pkgutil.get_data('spellchecker', 'resources/en.json.gz')).decode('utf-8')), indent=2))"
   cp cliches.txt dist/
   cp redundancies.txt dist/
   cp -r help dist/
   ```

# 🚀 Global Installation & Setup Guide
This guide covers everything from a fresh repository clone to building and installing the final Desktop GUI application.
---
## 1. Fresh Project Setup 📦
Start by cloning the repository and checking that the core engine is responsive.
```bash
# Clone the repository
git clone https://github.com/dmitryflynn/netlogic.git
# Enter the project directory
cd netlogic
# Verify the Python engine
python3 netlogic.py --version
Note: No pip installations are required for the scanner engine; it uses the standard library.
```
## 2. Desktop GUI (Developer Mode) 💻
If you want to run the interface directly from the source code, you will need Node.js installed.

```bash
# Install Electron and dashboard dependencies
npm install
# Launch the GUI in development mode
npm run dev
```
## 3. Building the Production Installer 🛠️
To create an installer (.exe) that you can distribute or install on your own machine.

```bash
# Option A: Build via npm (Recommended for Electron GUI)
npm run build
# Option B: Build via the main pipeline (Requires NSIS)
./build.bat
```
## 4. Final Steps: Using your Setup.exe 📁
Where to find your files:
After running the build commands above, your files will be located here:

Installer: dist/NetLogic-1.0.0-Setup.exe

Portable EXE: dist/netlogic-portable.exe

Post-Build Actions:
1. Installation: Run NetLogic-1.0.0-Setup.exe to install the app and create a desktop shortcut.
2. Launching: Open the app from your Start Menu.
3. Initialization: The first launch will automatically create your local CVE cache folder at ~/.netlogic/nvd_cache/.
4. Admin Mode: If network scans feel restricted, right-click the shortcut and select 'Run as Administrator'.
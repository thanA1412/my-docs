# Standard Operating Procedure: Installing Docker Desktop

## 1. Title
**Installing Docker Desktop on Windows 10/11 with WSL2 Container Engine**

## 2. Purpose
This document provides complete instructions for installing Docker Desktop on Windows. Docker allows developers to run application software inside isolated lightweight environments called containers.

## 3. Audience
- Software Engineers & DevOps Technicians
- Quality Assurance (QA) Testers
- Systems Administrators

## 4. Prerequisites
- **Operating System**: Windows 10 64-bit (Build 19044+) or Windows 11.
- **Hardware Virtualization**: Enabled in computer BIOS/UEFI.
- **RAM**: Minimum 8 GB (16 GB recommended).
- Administrator privileges on Windows.

## 5. Basic Knowledge
- **Container**: A standardized software unit that packages code and all its dependencies so the application runs quickly and reliably from one environment to another.
- **WSL 2 (Windows Subsystem for Linux 2)**: A feature of Windows that allows you to run a full Linux kernel natively inside Windows without virtual machine overhead.

## 6. Workflow Overview
```mermaid
graph TD
    A["Start: Check Windows Hardware Virtualization"] --> B["Enable WSL 2 Feature in Windows"]
    B --> C["Download Docker Desktop Installer"]
    C --> D["Run Setup Wizard and Select WSL2 Engine"]
    D --> E["Reboot Windows Computer"]
    E --> F["Launch Docker Desktop Application"]
    F --> G["Verify Installation with hello-world Container"]
```

## 7. Step-by-Step Guide

### Step 1: Enable WSL 2 in Windows
1. Right-click the **Start Button** and select **Terminal (Admin)** or **PowerShell (Admin)**.
2. Execute the following command:
   ```powershell
   wsl --install
   ```
3. Restart your computer when prompted.

### Step 2: Download Docker Desktop
1. Open your web browser and navigate to [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/).
2. Click **Download for Windows - AMD64**.

### Step 3: Execute Setup Wizard
1. Locate `Docker Desktop Installer.exe` in your `Downloads` directory and double-click to run.
2. In the Configuration dialog:
   - Ensure **Use WSL 2 instead of Hyper-V (recommended)** is **CHECKED**.
   - Ensure **Add shortcut to desktop** is **CHECKED**.
3. Click **OK**. The installer will extract files and install Docker components.
4. When installation finishes, click **Close and restart**.

### Step 4: Initial Launch and Licensing Setup
1. After computer reboots, double-click the **Docker Desktop** desktop icon.
2. Accept the **Docker Subscription Service Agreement**.
3. Select **Use recommended settings (Requires administrator password)** and click **Finish**.

## 8. Expected Result
Docker Desktop opens displaying a **Green Engine Icon** in the bottom-left corner indicating "Engine Running".

## 9. Verification
1. Open **PowerShell** or **Command Prompt**.
2. Run the Docker version check command:
   ```powershell
   docker --version
   ```
   *Expected output: `Docker version 25.0.x, build ...`*
3. Run the test container:
   ```powershell
   docker run hello-world
   ```
4. **Expected Output**:
   ```text
   Hello from Docker!
   This message shows that your installation appears to be working correctly.
   ```

## 10. Common Errors
- **Error**: `WSL 2 installation is incomplete`.
  - *Cause*: Linux kernel update package is missing.
  - *Fix*: Run `wsl --update` in PowerShell (Admin).
- **Error**: `Hardware assisted virtualization and data execution protection must be enabled in the BIOS`.
  - *Cause*: Virtualization is disabled in computer BIOS settings.

## 11. Troubleshooting
- **Fixing BIOS Virtualization Error**:
  1. Restart your computer and press `F2`, `F10`, or `Del` to enter BIOS Setup.
  2. Locate **Intel VT-x** or **AMD-V / SVM Mode**.
  3. Change status from *Disabled* to *Enabled*.
  4. Save settings (`F10`) and restart into Windows.

## 12. FAQ
- **Q: Does Docker Desktop require a paid subscription?**
  - *A: Docker Desktop is free for personal use, small businesses (under 250 employees and $10M revenue), education, and non-commercial open-source projects.*

## 13. Checklist
- [ ] Windows Virtualization enabled in BIOS.
- [ ] `wsl --install` executed successfully.
- [ ] Docker Desktop installer executed with WSL2 selected.
- [ ] Computer restarted.
- [ ] Docker Desktop status badge shows "Engine Running" (Green).
- [ ] `docker run hello-world` verified in terminal.

## 14. References
- [Docker Desktop Windows Installation Documentation](https://docs.docker.com/desktop/install/windows-install/)
- [Microsoft WSL Setup Guide](https://learn.microsoft.com/en-us/windows/wsl/install)

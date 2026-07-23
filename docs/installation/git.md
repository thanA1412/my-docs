# Standard Operating Procedure: Installing Git Version Control System

## 1. Title
**Installing Git Version Control System across Operating Systems**

## 2. Purpose
This document provides complete, zero-assumption step-by-step instructions for installing Git—the industry-standard distributed version control system—on Windows, macOS, and Linux operating systems.

## 3. Audience
- New Employees and Onboarding Staff
- Software Developers and DevOps Engineers
- Technical Writers and System Administrators

## 4. Prerequisites
- Computer running Windows 10/11, macOS 11+, or Ubuntu/Debian Linux.
- Administrator access on your local machine (to authorize software installation).
- Stable internet connection.

## 5. Basic Knowledge
- **What is Git?**: Git is a software utility that tracks changes in files over time. It allows multiple people to work on the same project without overwriting each other's work.
- **Terminal / Command Prompt**: A text-based screen where you type commands to instruct the computer to perform actions.
- **Path Environment Variable**: A system setting that tells your computer where executable programs (like `git.exe`) are located so you can run them from any folder.

## 6. Workflow Overview
```mermaid
graph TD
    A["Start: Identify OS"] --> B{"Choose OS"}
    B -->|"Windows"| C["Download Git for Windows Installer"]
    B -->|"macOS"| D["Run Homebrew or Xcode Command Line Tools"]
    B -->|"Linux"| E["Run APT Package Manager"]
    C --> F["Execute Setup Wizard with Default Settings"]
    D --> G["Wait for Automated Installation"]
    E --> G
    F --> H["Open Terminal / PowerShell"]
    G --> H
    H --> I["Configure Global User Name and Email"]
    I --> J["Verify Git Installation via Version Check"]
```

## 7. Step-by-Step Guide

=== "Windows Installation"

    1. **Download Official Installer**:
       - Open your web browser and navigate to [https://git-scm.com/download/win](https://git-scm.com/download/win).
       - Click **64-bit Git for Windows Setup**.
    2. **Run Installer**:
       - Open your `Downloads` folder and double-click `Git-2.4x.x-64-bit.exe`.
       - When prompted by Windows User Account Control (UAC), click **Yes**.
    3. **Follow Wizard Configuration**:
       - Click **Next** on the License screen.
       - Select installation location (Keep default: `C:\Program Files\Git`).
       - On **Choosing the default editor**, select **Use Visual Studio Code as Git's default editor** (or Notepad).
       - On **Adjusting your PATH environment**, select **Git from the command line and also from 3rd-party software** (Recommended).
       - Click **Install** and wait for completion. Click **Finish**.
    4. **Configure Global Identity**:
       - Open **PowerShell** or **Git Bash** and type:
         ```bash
         git config --global user.name "Your Name"
         git config --global user.email "your.email@company.com"
         ```

=== "macOS Installation"

    1. **Open Terminal**:
       - Press `Cmd + Space`, type `Terminal`, and press `Enter`.
    2. **Run Xcode Select Install**:
       - Type the following command into Terminal and press `Enter`:
         ```bash
         xcode-select --install
         ```
       - A popup window will appear asking to install developer tools. Click **Install** and agree to the terms.
    3. **Configure Global Identity**:
       - In Terminal, set your user information:
         ```bash
         git config --global user.name "Your Name"
         git config --global user.email "your.email@company.com"
         ```

=== "Linux (Ubuntu/Debian) Installation"

    1. **Update Package Manager Index**:
       - Open Terminal (`Ctrl + Alt + T`) and type:
         ```bash
         sudo apt update -y
         ```
    2. **Install Git**:
       - Run the installation command:
         ```bash
         sudo apt install git -y
         ```
    3. **Configure Identity**:
       - Set your git name and email:
         ```bash
         git config --global user.name "Your Name"
         git config --global user.email "your.email@company.com"
         ```

## 8. Expected Result
Git is successfully installed on your operating system and registered in your system PATH.

## 9. Verification
1. Open your terminal (PowerShell, Command Prompt, or Terminal).
2. Type the following command and press `Enter`:
   ```bash
   git --version
   ```
3. **Expected Output**:
   ```text
   git version 2.43.0
   ```
4. Verify configuration identity:
   ```bash
   git config --list
   ```
   *Expected Output should show your `user.name` and `user.email`.*

## 10. Common Errors
- **Error**: `'git' is not recognized as an internal or external command` (Windows).
  - *Cause*: Git was installed without adding it to the system PATH.
- **Error**: `fatal: unable to auto-detect email address` when committing.
  - *Cause*: Step 4 (Identity configuration) was skipped.

## 11. Troubleshooting
- **Resolving Unrecognized Command on Windows**:
  1. Restart your terminal application.
  2. If the issue persists, re-run the Git installer setup wizard.
  3. Ensure **"Git from the command line and also from 3rd-party software"** is checked.

## 12. FAQ
- **Q: Do I need to re-install Git when updating?**
  - *A: On Windows, run `git update-git-for-windows`. On macOS/Linux, update via your package manager.*
- **Q: What is Git Bash?**
  - *A: Git Bash is an included application for Windows that provides a Unix-style command-line environment for running Git commands.*

## 13. Checklist
- [ ] Installer downloaded from official `git-scm.com` site.
- [ ] Installation completed without setup wizard errors.
- [ ] Terminal restarted after installation.
- [ ] `git --version` verified in terminal.
- [ ] `user.name` configured globally.
- [ ] `user.email` configured globally.

## 14. References
- [Official Git Reference Documentation](https://git-scm.com/docs)
- [Pro Git Book (Free Resource)](https://git-scm.com/book/en/v2)

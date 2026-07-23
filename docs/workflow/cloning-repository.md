# Standard Operating Procedure: Cloning a Git Repository

## 1. Title
**Cloning Remote Git Repositories to Local Workspaces via HTTPS and SSH**

## 2. Purpose
This procedure details how to safely copy (clone) a remote software or documentation repository from GitHub to your local workstation.

## 3. Audience
- All Developers, Engineers, Technical Writers, and Project Contributors.

## 4. Prerequisites
- [Git installed](file:///c:/Users/thana/Documents/my_project/my-docs/docs/installation/git.md) on your local computer.
- Access permissions to the target GitHub repository (`https://github.com/thanA1412/my-docs.git`).
- Terminal or PowerShell application open.

## 5. Basic Knowledge
- **Repository**: A digital folder containing project files, history, and version control metadata.
- **Git Clone**: Command that downloads an exact replica of a remote repository to your computer.
- **HTTPS vs. SSH**: Two connection methods. HTTPS requires a Personal Access Token (PAT), while SSH uses cryptographic keys for passwordless authentication.

## 6. Workflow Overview
```mermaid
graph TD
    A[Start: Navigate to GitHub Repository] --> B[Click Code Button & Copy URL]
    B --> C{Choose Method}
    C -->|HTTPS URL| D[Copy https://github.com/... URL]
    C -->|SSH URL| E[Copy git@github.com:... URL]
    D --> F[Open Local Terminal]
    E --> F
    F --> G[Run git clone <URL>]
    G --> H[Navigate into Project Directory: cd <folder>]
    H --> I[Verify Active Branch: git status]
```

## 7. Step-by-Step Guide

### Option A: Cloning using HTTPS (Simplest for Beginners)

1. Open your web browser and navigate to the GitHub repository:
   `https://github.com/thanA1412/my-docs`
2. Click the green **Code** button near the top right of the file listing.
3. Select the **HTTPS** tab and click the **Copy icon** next to the URL:
   `https://github.com/thanA1412/my-docs.git`
4. Open **PowerShell** or **Terminal** on your computer.
5. Create or navigate to your preferred workspace directory:
   ```bash
   mkdir -p ~/Projects
   cd ~/Projects
   ```
6. Execute the `git clone` command followed by the copied URL:
   ```bash
   git clone https://github.com/thanA1412/my-docs.git
   ```
7. Move into the newly cloned repository folder:
   ```bash
   cd my-docs
   ```

---

### Option B: Cloning using SSH Keys

1. Ensure your SSH public key (`id_ed25519.pub`) is added to your GitHub Account Settings under **SSH and GPG keys**.
2. On the GitHub repository page, click **Code** → select **SSH** tab → Copy URL:
   `git@github.com:thanA1412/my-docs.git`
3. Open your terminal and run:
   ```bash
   git clone git@github.com:thanA1412/my-docs.git
   cd my-docs
   ```

## 8. Expected Result
A new folder named `my-docs` is created on your hard drive containing all project code, documentation, and hidden `.git` tracking directory.

## 9. Verification
1. Run `git status` inside the cloned directory:
   ```bash
   git status
   ```
2. **Expected Output**:
   ```text
   On branch main
   Your branch is up to date with 'origin/main'.
   nothing to commit, working tree clean
   ```
3. List folder contents:
   ```bash
   ls -la
   ```
   *Verify `mkdocs.yml`, `docs/`, and `README.md` are present.*

## 10. Common Errors
- **Error**: `fatal: destination path 'my-docs' already exists and is not an empty directory`.
  - *Cause*: A folder named `my-docs` already exists in your current terminal location.
- **Error**: `Repository not found` or `Authentication failed`.
  - *Cause*: Incorrect URL or missing repository permissions.

## 11. Troubleshooting
- **Resolving Existing Directory Error**:
  - Choose a different target directory, or delete the old folder if it contains no uncommitted work:
    ```bash
    rm -rf my-docs
    ```
  - Re-run `git clone`.

## 12. FAQ
- **Q: Does `git clone` download all commit history?**
  - *A: Yes, `git clone` downloads the entire commit history and all historical branches by default.*

## 13. Checklist
- [ ] Repository URL copied from official GitHub interface.
- [ ] Terminal navigated to correct local parent workspace.
- [ ] `git clone` executed without permission errors.
- [ ] Navigated into target directory (`cd my-docs`).
- [ ] `git status` verified branch status as clean.

## 14. References
- [GitHub Official Guide: Cloning a Repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

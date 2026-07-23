# Standard Operating Procedure: Creating Your First Pull Request

## 1. Title
**Creating and Submitting Pull Requests (PR) for Peer Review**

## 2. Purpose
This document provides complete instructions for proposing changes to a project repository via a Git Feature Branch and GitHub Pull Request (PR).

## 3. Audience
- All Developers, Technical Writers, QA Testers, and Documentation Contributors.

## 4. Prerequisites
- Cloned copy of the repository on your local computer.
- Local Git user identity configured (`user.name` and `user.email`).

## 5. Basic Knowledge
- **Branch**: An independent line of development. The default branch is `main`. Creating a feature branch isolates your changes so you don't affect the production website.
- **Commit**: A recorded snapshot of changes made to your files.
- **Pull Request (PR)**: A formal request on GitHub to review and merge your branch changes into the `main` branch.

## 6. Workflow Overview
```mermaid
graph TD
    A["Start: Main Branch Clean"] --> B["Sync Main: git pull origin main"]
    B --> C["Create Feature Branch: git checkout -b feature/name"]
    C --> D["Make File Edits and Test Locally"]
    D --> E["Stage and Commit Changes: git add . and git commit"]
    E --> F["Push Branch to Remote: git push -u origin feature/name"]
    F --> G["Open GitHub Repository Page"]
    G --> H["Click Compare and Pull Request"]
    H --> I["Fill PR Template and Submit for Review"]
```

## 7. Step-by-Step Guide

### Step 1: Update Your Local Main Branch
Before making changes, always fetch the latest updates from the remote repository:
```bash
git checkout main
git pull origin main
```

### Step 2: Create a New Feature Branch
Create and switch to a descriptive branch name (e.g., `feature/add-zabbix-sop`):
```bash
git checkout -b feature/add-zabbix-sop
```

### Step 3: Make Your Edits and Verify Locally
1. Edit or create your Markdown document inside the `docs/` folder.
2. Test your changes locally:
   ```bash
   mkdocs serve
   ```
3. Preview the changes in your browser at `http://127.0.0.1:8000/`. Press `Ctrl + C` in terminal to stop server.

### Step 4: Stage and Commit Your Changes
1. Check changed files:
   ```bash
   git status
   ```
2. Stage all changed files:
   ```bash
   git add .
   ```
3. Commit changes with a descriptive commit message following conventional commits format:
   ```bash
   git commit -m "docs(sop): add zabbix host onboarding guide for switches and servers"
   ```

### Step 5: Push Branch to GitHub
Push your feature branch to the remote GitHub repository:
```bash
git push -u origin feature/add-zabbix-sop
```

### Step 6: Create the Pull Request on GitHub
1. Open the GitHub repository in your web browser: `https://github.com/thanA1412/my-docs`.
2. A yellow banner will appear at the top saying **"feature/add-zabbix-sop had recent pushes"**.
3. Click **Compare & pull request**.
4. Provide a clear title and description explaining what was added or changed.
5. Click **Create pull request**.

## 8. Expected Result
Your Pull Request is created on GitHub. Automated CI checks run to validate Markdown syntax and links, and reviewers are notified.

## 9. Verification
1. Navigate to the **Pull requests** tab on the GitHub repository.
2. Verify your PR appears in the list.
3. Check the bottom of the PR page to confirm the **Build & Deploy Documentation** GitHub Action check passes (Green Checkmark).

## 10. Common Errors
- **Error**: `src refspec feature/... does not match any` when pushing.
  - *Cause*: Typo in the local branch name when running `git push`.
- **Error**: Merge conflicts detected on GitHub PR.
  - *Cause*: Someone else updated `main` while you were editing.

## 11. Troubleshooting
- **Resolving Merge Conflicts**:
  1. Switch back to your local feature branch:
     ```bash
     git checkout feature/add-zabbix-sop
     ```
  2. Fetch and merge latest main changes:
     ```bash
     git fetch origin
     git merge origin/main
     ```
  3. Resolve conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in your text editor.
  4. Commit resolution and push:
     ```bash
     git add .
     git commit -m "fix: resolve merge conflicts with main"
     git push
     ```

## 12. FAQ
- **Q: Should I delete my feature branch after merging?**
  - *A: Yes. Once your PR is merged into `main`, click the **Delete branch** button on GitHub to keep the repository clean.*

## 13. Checklist
- [ ] Switched from `main` to a new `feature/*` branch before editing.
- [ ] Site verified locally using `mkdocs serve`.
- [ ] Descriptive commit message written.
- [ ] Feature branch pushed to `origin`.
- [ ] Pull Request opened on GitHub with clear title and summary.
- [ ] GitHub Actions CI check passed (Green Checkmark).

## 14. References
- [GitHub Official Guide: Creating a Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

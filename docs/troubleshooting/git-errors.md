# Standard Operating Procedure: Troubleshooting Common Git Errors

## 1. Title
**Troubleshooting and Resolving Common Git Terminal and Authentication Errors**

## 2. Purpose
This document provides exact diagnostic procedures and step-by-step resolution solutions for the four most frequent Git errors encountered during development and documentation operations.

## 3. Audience
- All Developers, Systems Administrators, and Technical Content Authors.

## 4. Prerequisites
- Git installed on your computer.
- Terminal or PowerShell access.

## 5. Basic Knowledge
- **Merge Conflict**: Occurs when Git cannot automatically reconcile differences in code between two commits.
- **Detached HEAD State**: Occurs when your working repository points directly to a specific commit hash rather than a named branch.
- **Fast-Forward Push**: A push operation where the remote repository only needs to update its tip commit to match the local commit tree.

## 6. Workflow Overview
```mermaid
graph TD
    A["Start: Git Error Occurs"] --> B{"Identify Error Message"}
    B -->|"Permission denied publickey"| C["Fix SSH Key or Use HTTPS Token"]
    B -->|"updates were rejected / non-fast-forward"| D["Run git pull --rebase origin main"]
    B -->|"You are in detached HEAD state"| E["Checkout Branch: git checkout main"]
    B -->|"Automatic merge failed"| F["Open File, Resolve Markers, Commit"]
```

## 7. Step-by-Step Guide & Resolution Procedures

---

### Scenario A: `Permission denied (publickey)`

#### Cause
Git is attempting to connect to GitHub via SSH, but no valid SSH private key is loaded in your system SSH Agent, or your SSH public key has not been uploaded to your GitHub account.

#### Resolution Procedure
1. Test SSH connection to GitHub:
   ```bash
   ssh -T git@github.com
   ```
2. If output says `Permission denied (publickey)`:
   - Generate a new SSH key:
     ```bash
     ssh-keygen -t ed25519 -C "your.email@company.com"
     ```
     *(Press Enter to accept default file location).*
   - Start SSH Agent and add your key:
     ```bash
     eval "$(ssh-agent -s)"
     ssh-add ~/.ssh/id_ed25519
     ```
   - Print your public key:
     ```bash
     cat ~/.ssh/id_ed25519.pub
     ```
   - Copy the output, go to **GitHub Settings** → **SSH and GPG keys** → **New SSH Key**, paste the key, and click **Add SSH key**.

---

### Scenario B: `error: failed to push some refs (non-fast-forward)`

#### Cause
The remote GitHub repository contains commits that you do not have on your local machine. Git prevents you from pushing to prevent overwriting your team members' work.

#### Resolution Procedure
1. Fetch and integrate remote changes cleanly using rebase:
   ```bash
   git pull --rebase origin main
   ```
2. Once rebase completes, push your local commits:
   ```bash
   git push origin main
   ```

---

### Scenario C: `You are in 'detached HEAD' state`

#### Cause
You executed `git checkout <commit-hash>` instead of checking out a branch name. Any new commits made in this state will not belong to any branch and will be lost.

#### Resolution Procedure
1. Check current state:
   ```bash
   git status
   ```
2. Return safely to the main branch:
   ```bash
   git checkout main
   ```
3. If you made commits in detached HEAD state that you wish to keep:
   ```bash
   git branch my-recovered-work
   git checkout my-recovered-work
   ```

---

### Scenario D: `Automatic merge failed; fix conflicts and then commit the result`

#### Cause
Two commits modified the exact same line of text in different ways, requiring human decision to decide which text to preserve.

#### Resolution Procedure
1. Run `git status` to locate files listed under **Unmerged paths**.
2. Open each listed file in your text editor (e.g., VS Code).
3. Search for conflict markers:
   ```text
   <<<<<<< HEAD
   Current local text
   =======
   Incoming remote text
   >>>>>>> origin/main
   ```
4. Delete the unwanted lines and the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
5. Save the file.
6. Stage and finalize the merge:
   ```bash
   git add .
   git commit -m "fix: resolve merge conflict"
   git push
   ```

---

## 8. Expected Result
The target Git operation completes cleanly without warning or error output.

## 9. Verification
Run status check after applying any resolution:
```bash
git status
```
*Expected Output: `On branch main. Your branch is up to date with 'origin/main'. nothing to commit, working tree clean`.*

## 10. Common Errors
- **Accidentally running `git push --force`**: Overwrites remote commits and destroys team history. *Never run force push on shared branches.*

## 11. Troubleshooting
- If a rebase operation gets stuck due to multiple merge conflicts:
  - You can cancel the rebase and restore your original repository state at any time:
    ```bash
    git rebase --abort
    ```

## 12. FAQ
- **Q: How can I avoid merge conflicts in the future?**
  - *A: Always pull remote changes (`git pull origin main`) before starting new work, and keep Pull Requests small and focused.*

## 13. Checklist
- [ ] Error message copied and matched to exact scenario above.
- [ ] Correct resolution steps executed sequentially.
- [ ] No conflict markers remaining in source files.
- [ ] `git status` verified clean working tree.

## 14. References
- [Official Git Documentation: Advanced Merging and Conflicts](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

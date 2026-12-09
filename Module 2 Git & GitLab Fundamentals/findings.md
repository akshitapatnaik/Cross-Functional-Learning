# Findings – GitHub Workflow

## 1. Objective
To understand and practise the GitHub workflow using feature branches, commits, Pull Requests, conflict resolution, and Git logs.

## 2. Tasks Performed

### 1. Repository Setup
Worked with the `Cross-Functional-Learning` repository.

### 2. Create Feature Branch
Created a separate feature branch to make changes without directly modifying the main branch.

```bash
git checkout -b feature/git-documentation
```

### 3. Modify Files
Updated the `findings.md` file with Git branching and Pull Request practice details.

### 4. Stage and Commit Changes
Saved the changes and created commits to track the updates.

```bash
git add .
git commit -m "Add Git workflow documentation"
```

### 5. Push Feature Branch
Pushed the feature branch to the remote GitHub repository.

```bash
git push -u origin feature/git-documentation
```

### 6. Create Pull Request
Created Pull Request #1 to propose merging the feature branch into the `main` branch.

### 7. Resolve Merge Conflict
Encountered a merge conflict in `findings.md` and resolved it by removing the conflict markers and keeping the required content.

### 8. Review and Merge
Checked the Pull Request and its merge status before merging.

### 9. Update Local Repository
Learned how to switch to the main branch and pull the latest changes.

```bash
git checkout main
git pull origin main
```

### 10. View Git History
Used the following command to view the commit history.

```bash
git log --oneline
```

## 3. Key Findings
- Learned how to create and work with feature branches.
- Understood how commits track file changes.
- Practised pushing changes to GitHub.
- Learned how to create and review Pull Requests.
- Understood how to identify and resolve merge conflicts.
- Learned how to view commit history using Git log.

## 4. Deliverables
1. Pull Request screenshot.
2. `git log --oneline` screenshot.
3. Repository URL: https://github.com/akshitapatnaik/Cross-Functional-Learning

## 5. Learning Outcome
Gained practical knowledge of the GitHub workflow, including branch creation, version control, Pull Request review, merge conflict resolution, and commit history.

# Pull Requests & Code Review

## 1. What is a Pull Request?

A Pull Request (PR) is a request to merge changes from one branch into another branch.

It allows team members to review code before merging it into the main branch.

## 2. Why Pull Requests Are Used

- Code quality checks
- Peer code reviews
- Detect bugs before merging
- Maintain branch protection
- Team collaboration
- Approval before production changes

## 3. Pull Request Workflow

1. Developer creates a feature branch.
2. Developer makes code changes.
3. Developer commits changes.
4. Developer pushes the branch to GitHub.
5. Developer creates a Pull Request.
6. Reviewer checks the changes.
7. Reviewer approves or requests changes.
8. Developer updates the code if required.
9. Pull Request gets merged into main.

## 4. Important Git Commands

| Command | Purpose |
|---|---|
| `git switch -c feature/login` | Create and switch to a new branch |
| `git add .` | Stage changes |
| `git commit -m "Add login feature"` | Commit changes |
| `git push -u origin feature/login` | Push branch to GitHub |

## 5. Pull Request Review Checklist

- Is the code readable?
- Does the change solve the intended problem?
- Are there any security issues?
- Are unnecessary files included?
- Are configuration secrets exposed?
- Have required tests passed?

## 6. Common Pull Request Terms

- **Reviewer:** Person who checks the code.
- **Assignee:** Person responsible for the PR.
- **Approve:** Reviewer accepts the changes.
- **Request Changes:** Reviewer asks for modifications.
- **Merge:** Combines changes into the target branch.
- **Conflict:** Occurs when changes cannot be merged automatically.

## 7. Real-World Scenario

A developer is working on a new login feature.

Instead of directly modifying the main branch, the developer creates a feature branch, pushes the changes and opens a Pull Request.

The senior developer reviews the code, requests corrections if needed, and approves the PR before merging it into main.

# Git Merge Conflicts

## 1. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

It commonly happens when multiple developers modify the same lines of a file.

## 2. Common Causes

- Two developers modify the same line.
- One developer deletes a file while another modifies it.
- Changes from different branches cannot be automatically combined.

## 3. Conflict Markers

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature-branch
```

## 4. Commands for Conflict Resolution

| Command | Purpose |
|---|---|
| `git status` | Identify conflicted files |
| `git diff` | Inspect conflicting changes |
| `git add filename` | Mark a file as resolved |
| `git commit` | Complete the merge |
| `git merge --abort` | Cancel the merge |

## 5. Conflict Resolution Workflow

1. Start merging another branch.
2. Git reports a merge conflict.
3. Run `git status`.
4. Open the conflicted file.
5. Review both versions.
6. Decide which content to keep.
7. Remove conflict markers.
8. Save the file.
9. Run `git add filename`.
10. Complete the merge with `git commit`.

## 6. Real-World Scenario

Two developers modify the same Kubernetes deployment YAML file.

One changes the replica count while another modifies the container configuration.

During the merge, Git reports a conflict. The team reviews both changes and resolves the file before merging it into the main branch.

## 7. Best Practices

- Pull the latest changes before starting work.
- Keep feature branches updated.
- Communicate with team members.
- Review conflicts carefully.
- Test the application after resolving conflicts.

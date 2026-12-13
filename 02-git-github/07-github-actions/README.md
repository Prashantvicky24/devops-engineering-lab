# GitHub Actions

## 1. What is GitHub Actions?

GitHub Actions is a CI/CD automation platform that allows developers to automate software development workflows directly inside GitHub.

## 2. Why GitHub Actions?

- Automate application builds.
- Execute automated tests.
- Perform code quality checks.
- Build and push Docker images.
- Automate application deployments.
- Reduce manual intervention.

## 3. Core Components

| Component | Description |
|---|---|
| Workflow | Complete automation process |
| Event | Trigger that starts a workflow |
| Job | Group of tasks executed on a runner |
| Step | Individual task inside a job |
| Runner | Machine that executes workflow jobs |
| Action | Reusable unit of automation |

## 4. Workflow File Location

```text
.github/
    workflows/
        ci-pipeline.yml
```

## 5. Common Workflow Triggers

- push
- pull_request
- workflow_dispatch
- schedule

## 6. Important Workflow Keywords

| Keyword | Purpose |
|---|---|
| `name` | Workflow name |
| `on` | Workflow trigger |
| `jobs` | Defines jobs |
| `runs-on` | Selects runner |
| `steps` | Defines individual tasks |
| `uses` | Executes a reusable action |
| `run` | Executes shell commands |
| `env` | Defines environment variables |
| `secrets` | Accesses repository or organization secrets |

## 7. Common GitHub-hosted Runners

- ubuntu-latest
- windows-latest
- macos-latest

## 8. Real-World DevOps Scenario

A developer pushes application code to the main branch.

GitHub Actions automatically starts a workflow that checks out the code, installs dependencies, builds the application, executes tests and prepares the deployment artifact.

## 9. Best Practices

- Store secrets in GitHub Secrets.
- Use appropriate permissions.
- Keep workflows reusable.
- Pin actions to trusted versions.
- Separate build and deployment jobs when appropriate.
- Review workflow execution logs.

# Git Tags & Releases

## 1. What is a Git Tag?

A Git tag is a reference to a specific commit in Git history.

Tags are commonly used to mark software versions and releases.

## 2. Types of Git Tags

### Lightweight Tag

```bash
git tag v1.0.0
```

Creates a simple reference to a commit.

### Annotated Tag

```bash
git tag -a v1.0.0 -m "First production release"
```

Stores additional metadata such as tagger, date and message.

## 3. Important Git Commands

| Command | Purpose |
|---|---|
| `git tag` | List existing tags |
| `git tag v1.0.0` | Create lightweight tag |
| `git tag -a v1.0.0 -m "Release"` | Create annotated tag |
| `git show v1.0.0` | View tag details |
| `git push origin v1.0.0` | Push a specific tag |
| `git push origin --tags` | Push all local tags |
| `git tag -d v1.0.0` | Delete a local tag |

## 4. What is a GitHub Release?

A GitHub Release is a published version of a project associated with a Git tag.

It can include:
- Release title
- Release notes
- Version information
- Downloadable assets

## 5. Semantic Versioning

A common version format is:

`MAJOR.MINOR.PATCH`

Example: `2.4.1`

- MAJOR: Breaking changes
- MINOR: New backward-compatible features
- PATCH: Backward-compatible bug fixes

## 6. Real-World DevOps Scenario

A company deploys application version `v1.0.0` to production.

After adding a new feature, the team creates `v1.1.0`.

If a bug fix is required, the team releases `v1.1.1`.

Tags help identify which exact code version is deployed.

## 7. Best Practices

- Use meaningful version numbers.
- Prefer annotated tags for releases.
- Create tags after validating code.
- Keep release notes updated.
- Never move production tags carelessly.

# Campus Events

Nginx in front of a Node.js API, backed by PostgreSQL. The workflow in `.github/workflows/stack-check.yml` has TODOs. Your assignment tells you how to complete it.

Run the stack locally with Docker Compose v2:

```bash
export DB_PASSWORD=local-practice-only
docker compose up -d --build --wait --wait-timeout 120
curl http://127.0.0.1:8095/api/events
docker compose down
```

On Windows, use Git Bash for these commands.

`DB_PASSWORD` is a throwaway practice value. This stack holds dummy data only. Do not use a real password and do not deploy it.







LU 1: CI Stack Check
1. CI/CD Recap
2. Unit Tests vs Integration Tests
3. CI Pipeline Workflow
4. GitHub Actions Overview
5. Workflow YAML Structure
6. Trigger Events (push, pull_request)
7. Jobs and Steps
8. Docker Compose in CI
9. Service Containers (App + Database)
10. Environment Variables and Secrets
11. Automated Test Execution
12. CI Failure Analysis
13. Build and Test Validation
14. Branch Protection and Merge Checks
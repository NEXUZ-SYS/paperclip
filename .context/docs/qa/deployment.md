---
slug: deployment
category: operations
generatedAt: 2026-03-18T00:14:12.434Z
relevantFiles:
  - Dockerfile
  - Dockerfile.onboard-smoke
  - docker-compose.quickstart.yml
  - docker-compose.untrusted-review.yml
  - docker-compose.yml
  - .github/workflows/e2e.yml
  - .github/workflows/pr-policy.yml
  - .github/workflows/pr-verify.yml
  - .github/workflows/refresh-lockfile.yml
  - .github/workflows/release.yml
---

# How do I deploy this project?

## Deployment

### Docker

This project includes Docker configuration.

```bash
docker build -t app .
docker run -p 3000:3000 app
```

### CI/CD

CI/CD pipelines are configured for this project.
Check `.github/workflows/` or equivalent for pipeline configuration.
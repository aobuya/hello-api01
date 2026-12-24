# hello-api01

A small FastAPI service built to practise the container and CI half of a delivery pipeline: tests, a hardened multi-stage image, and an automatic build and push on every merge to `main`.

```mermaid
flowchart LR
  A[git push main] --> B[GitHub Actions]
  B --> C[pytest]
  C --> D[docker buildx build]
  D --> E[(Docker Hub<br/>:latest and :commit-sha)]
  E -.-> F[hello-api-gitops<br/>ArgoCD deploys it]
```

## What this demonstrates
- Multi-stage Docker build that runs as a non-root user (uid 10001).
- CI that gates the image on passing tests, then pushes `latest` and an immutable `:<commit sha>` tag.
- Health and load endpoints designed for Kubernetes probes and HPA demos.
- Registry credentials kept in GitHub Actions secrets, never in the repo.

## Endpoints
| Route | Purpose |
|---|---|
| `GET /` | JSON greeting (business endpoint) |
| `GET /health` | Plain-text health check for liveness and readiness probes |
| `GET /burn` | Burns CPU on purpose to trigger a Horizontal Pod Autoscaler |

## Run locally
```bash
pip install -r requirements.txt
pytest
uvicorn app.main:app --reload
# or
docker build -t hello-api01 . && docker run -p 8000:8000 hello-api01
```

## CI/CD
`.github/workflows/build.yaml` runs on push to `main`. Add the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

## Related
Deployment manifests and the ArgoCD application live in [hello-api-gitops](https://github.com/aobuya/hello-api-gitops).

See [TODO.md](TODO.md) for the roadmap. Licensed under MIT.

# Angular + Spring Boot Starter

Angular, Spring Boot, and PostgreSQL with Docker Compose, automated tests, and a Helm chart.

## Start

Install Git and Docker with Compose. On Windows, use Docker Desktop with Linux containers and the WSL 2 engine. Run the commands in PowerShell.

1. Create a repository with **Use this template** and clone it.
2. Run `Copy-Item .env.example .env` from the repository root. On Linux, use `cp .env.example .env`.
3. Give `STARTER_PROJECT_NAME` a unique value and set three distinct PostgreSQL passwords in `.env`.
4. Start the stack.

```powershell
docker compose up --build -d --wait
```

Open [localhost:8081](http://localhost:8081/). To use a different port, set `FRONTEND_PORT` in `.env`.

Use `docker compose logs -f backend` to see Spring logs. Stop the stack with `docker compose down` to keep the database.

## Run tests

Run these commands from the repository root. Use `npm` on Linux.

| Test        | Command                          | Setup                                |
| ----------- | -------------------------------- | ------------------------------------ |
| Angular     | `npm.cmd --prefix frontend test` | [Frontend guide](frontend/README.md) |
| Spring Boot | `mvn -f backend/pom.xml test`    | [Backend guide](backend/README.md)   |
| Playwright  | `npm.cmd --prefix e2e test`      | [E2E guide](e2e/README.md)           |

## CI

Open **Actions → Build** after a push or PR update. **Quality Gate** runs unit tests and Spotless, builds the frontend and backend images, and runs Playwright against them with PostgreSQL. A successful run uploads `starter-images-<SHA>`. [Workflow](.github/workflows/quality.yml)

### Run a CI build

Download the artifact from a successful push to `main` and extract `starter-images.tar` in a checkout of the same commit. Set up `.env` as above. The archive contains Linux amd64 images. Run in PowerShell from the repository root.

```powershell
$sha = Read-Host 'SHA from the artifact name'
docker image load -i starter-images.tar
$env:STARTER_FRONTEND_IMAGE = "starter-frontend:$sha"
$env:STARTER_BACKEND_IMAGE = "starter-backend:$sha"
docker compose up --no-build -d --wait
```

Open the same local URL. Use a new terminal when you switch back to building from source.

## Guides

- [Local Kubernetes with Helm](helm/README.md)
- [Detailed architecture guide in Russian](docs/repository-architecture.md)
- [Codex skills](.agents/skills/) and [MIT license](LICENSE)

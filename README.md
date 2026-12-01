# express-docker-app-day6

> A TypeScript Express API in a multi-stage Docker image, with a Jenkins pipeline that sends n8n notifications, built as a workshop exercise.

## Overview

A TypeScript Express API in a multi-stage Docker image, with a Jenkins pipeline that sends n8n notifications.

This is a workshop exercise. The Jenkinsfile comments are teaching notes in Thai.

## Objectives

- Practise a Jenkins pipeline that tests in a container, builds and pushes a Docker image, and runs it on the Jenkins agent.
- Practise sending pipeline results to an n8n webhook.

## Key Features

- Four GET routes: `/`, `/api/hello`, `/api/health` and `/api/users`.
- Multi-stage Dockerfile: a `builder` stage and a `production` stage.
- Tests run inside a `node:22-alpine` container, so the agent does not need Node.js.
- Image tags: the Jenkins build number and `latest`.
- n8n webhook message after a successful deploy and when the pipeline fails.

## Architecture

The app is one Express process in `src/app.ts`. It listens on port 3000. It has no database; `/api/users` returns a hard-coded list.

```text
Jenkins agent
  -> node:22-alpine container: npm ci and npm test
  -> docker build --target production -> DOCKER_REPO:<build number> and DOCKER_REPO:latest
  -> docker push to Docker Hub
  -> docker pull DOCKER_REPO:latest -> container APP_NAME on port 3000 (same agent)
  -> n8n webhook (deployed or failed)
```

## System Workflow

The `Jenkinsfile` runs these stages:

1. **Checkout**: `checkout scm`.
2. **Install & Test**: `npm ci` and `npm test` inside a `node:22-alpine` container.
3. **Build Docker Image**: builds the `production` target, tagged with the build number and `latest`.
4. **Push Docker Image**: logs in to Docker Hub and pushes both tags.
5. **Cleanup Docker**: removes the local images and prunes the build cache.
6. **Deploy Local**: pulls `latest` and runs it as a container on port 3000.

After **Deploy Local** succeeds, and when the pipeline fails, the pipeline posts a JSON message to an n8n webhook.

## Tech Stack

- Node.js 22 (`node:22-alpine` image)
- TypeScript 5
- Express 5
- Jest 30, ts-jest and Supertest for tests
- Docker
- Jenkins with the Docker Pipeline plugin
- n8n webhooks for notifications

## Quick Start

Install, test, build and run the app, then build and run the Docker image:

```bash
npm ci && npm test
npm run build && npm start      # or: npm run start:ts
docker build --target production -t express-docker-app .
docker run -d -p 3000:3000 express-docker-app
```

## Configuration

The app reads no environment variables. The port is fixed at 3000 in `src/app.ts`.

For Jenkins, create these credentials: `dockerhub-cred` (username and password) and `n8n-webhook` (secret text with the webhook URL). The agent needs Docker and the Docker Pipeline plugin. The HTTP Request plugin is optional; the pipeline falls back to Java `URLConnection`.

`DOCKER_REPO` and `APP_NAME` in the `Jenkinsfile` are hard-coded. Replace them with your own Docker Hub repository and container name.

## Usage

Call the routes with `curl`:

```bash
curl http://localhost:3000/api/health
# {"status":"UP"}

curl http://localhost:3000/api/hello
# {"message":"Hello from Express API!"}
```

## Project Structure

| File | Purpose |
| --- | --- |
| `src/app.ts` | Express app and routes. |
| `tests/app.test.ts` | Jest and Supertest test for `GET /api/hello`. |
| `Dockerfile` | `builder` stage compiles TypeScript; `production` stage installs only production dependencies and runs `dist/app.js`. |
| `Jenkinsfile` | Jenkins pipeline described in [System Workflow](#system-workflow). |
| `package.json` | Scripts: `build`, `start`, `start:ts`, `test`. |
| `tsconfig.json`, `jest.config.js` | TypeScript and Jest settings. |
| `.dockerignore`, `.gitignore` | Files left out of the Docker build context and of Git. |

## Testing & Evaluation

```bash
npm test
```

`tests/app.test.ts` has one test for `GET /api/hello`. The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.

The **Install & Test** stage runs `npm test` before the image is built. `npm test` runs `jest` without `--coverage`, so it writes no coverage report.

## Deployment

The **Deploy Local** stage runs the container on the Jenkins agent itself. It stops and removes the old `APP_NAME` container, then runs `DOCKER_REPO:latest` on port 3000.

## Monitoring & Observability

- `GET /api/health` returns `{"status":"UP"}`. It does not check anything else.
- The app logs one line at start-up: `Application is running on port 3000`.
- The Dockerfile has no `HEALTHCHECK`.
- The pipeline posts a JSON message to the n8n webhook with these fields: `project`, `stage`, `status`, `build`, `image`, `container`, `url` and `timestamp`. `status` is `deployed` after **Deploy Local** and `failed` when the pipeline fails.
- A failed webhook call does not fail the pipeline. The pipeline prints the error and continues.

## Security

- Docker Hub and n8n values come from the Jenkins credentials `dockerhub-cred` and `n8n-webhook`. None are stored in the repository.
- The pipeline passes the Docker Hub password with `--password-stdin` and runs `docker logout` after the push.
- `.gitignore` and `.dockerignore` exclude `.env` files.
- The API has no authentication.
- The Dockerfile has no `USER` line, so the app runs as root inside the container.

## Troubleshooting

- **The Install & Test stage fails before `npm` runs.** The stage uses `docker.image(...).inside`. Install the Docker Pipeline plugin and make sure the agent can run Docker.
- **No n8n message arrives.** Create the Jenkins credential `n8n-webhook` with the webhook URL. The console log shows `Failed to notify n8n` when both send methods fail.
- **The push is denied.** Set `DOCKER_REPO` in the `Jenkinsfile` to a Docker Hub repository you can push to.

## Known Limitations

- This is a workshop exercise, not a production service.
- The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.
- `DOCKER_REPO` and `APP_NAME` in the `Jenkinsfile` are hard-coded. Replace them with your own Docker Hub repository and container name.
- The deploy stage runs the container on the Jenkins agent itself.
- The **Cleanup Docker** stage runs `docker image prune -af` and `docker builder prune -af`. These remove all unused images and the build cache on the agent, not only this project's.

## Contributing

This is a workshop exercise. Open an issue to report a bug or suggest a change.

## Documentation

Portfolio: https://suphanut.pages.dev

This README is the only documentation in the repository.

## License & Ownership

No licence file; all rights reserved by the author. `package.json` sets `"license": "UNLICENSED"` and `"private": true` to match.

Maintained by fluke-suphanut.

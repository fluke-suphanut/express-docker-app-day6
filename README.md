# express-docker-app-day6

![Banner: a crane lifts a mustard shipping container, with an alert bell on its cab](docs/banner.png)

A TypeScript Express API in a multi-stage Docker image, with a Jenkins pipeline that sends n8n notifications.

Portfolio: https://suphanut.pages.dev

## What it is

This is a workshop exercise. The Jenkinsfile comments are teaching notes in Thai.
The app listens on port 3000 and has four GET routes: `/`, `/api/hello`, `/api/health` and `/api/users`.

The `Jenkinsfile` runs these stages:

1. **Checkout**: `checkout scm`.
2. **Install & Test**: `npm ci` and `npm test` inside a `node:22-alpine` container.
3. **Build Docker Image**: builds the `production` target, tagged with the build number and `latest`.
4. **Push Docker Image**: logs in to Docker Hub and pushes both tags.
5. **Cleanup Docker**: removes the local images and prunes the build cache.
6. **Deploy Local**: pulls `latest` and runs it as a container on port 3000.

After **Deploy Local** succeeds, and when the pipeline fails, the pipeline posts a JSON message to an n8n webhook.

## Files

| File | Purpose |
| --- | --- |
| `src/app.ts` | Express app and routes. |
| `tests/app.test.ts` | Jest and Supertest test for `GET /api/hello`. |
| `Dockerfile` | `builder` stage compiles TypeScript; `production` stage installs only production dependencies and runs `dist/app.js`. |
| `Jenkinsfile` | Jenkins pipeline described above. |
| `package.json` | Scripts: `build`, `start`, `start:ts`, `test`. |
| `tsconfig.json`, `jest.config.js` | TypeScript and Jest settings. |

## How to run

```bash
npm ci && npm test
npm run build && npm start      # or: npm run start:ts
docker build --target production -t express-docker-app .
docker run -d -p 3000:3000 express-docker-app
```

For Jenkins, create these credentials: `dockerhub-cred` (username and password) and `n8n-webhook` (secret text with the webhook URL). The agent needs Docker and the Docker Pipeline plugin. The HTTP Request plugin is optional; the pipeline falls back to Java `URLConnection`.

## Example

```bash
curl http://localhost:3000/api/health
# {"status":"UP"}

curl http://localhost:3000/api/hello
# {"message":"Hello from Express API!"}
```

## Limits

- This is a workshop exercise, not a production service.
- The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.
- `DOCKER_REPO` and `APP_NAME` in the `Jenkinsfile` are hard-coded. Replace them with your own Docker Hub repository and container name.
- The deploy stage runs the container on the Jenkins agent itself.

## Licence

This repository has no licence file, so default copyright applies.

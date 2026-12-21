# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Training workspace for the OpenClassrooms "Gérez l'intégration et la livraison continue" project (P8, CI/CD + Docker). A single git repository at the root tracks two applications:

- `Exo_1_Docker/Application_Java` - Workshop Organizer, Spring Boot 3.2.4 / JDK 21 / Gradle 8.7 REST API backed by PostgreSQL 13.
- `Exo_1_Docker/Application_Angular` - Olympic Participation Tracker, Angular 20 SPA served by nginx.

Both started as separate clones of the OpenClassrooms starter repos; their own `.git` directories were removed in favour of the root repository, so the upstream history is no longer available locally. Each app keeps its own `.gitignore`, which applies from its directory down; the root `.gitignore` only covers IDE and OS files.

The applications themselves are given as-is; the work of the project is the packaging and delivery layer. As of now there is **no Dockerfile and no CI pipeline file in either repo** - these are expected deliverables, along with the `# TODO:` markers left in the k8s manifests and `values.tpl.yaml` templates.

## Commands

### Application_Java (run from `Exo_1_Docker/Application_Java`)

```bash
./gradlew clean compileJava   # also runs openApiGenerate (compileJava depends on it)
./gradlew bootRun             # local run, needs a reachable PostgreSQL
./gradlew clean test          # JUnit reports in build/test-results/test
./gradlew test --tests 'fr.oc.devops.backend.services.WorkshopServiceTest'   # single test class
./gradlew bootWar             # deployable WAR (plain war task is disabled)
./gradlew publish             # pushes bootWar to the GitLab Maven registry
docker compose up -d          # app + postgres, expects an image tagged workshop-organizer
```

`publish` needs `GITLAB_PROJECT_ID`, `GITLAB_TOKEN_NAME` and `GITLAB_TOKEN` in the environment.

### Application_Angular (run from `Exo_1_Docker/Application_Angular`)

```bash
npm ci --cache .npm --prefer-offline   # CI-friendly install, cache inside the workspace
npm start                              # ng serve on http://localhost:4200
npm run build                          # production build into dist/olympic-games-starter
npm test                               # ng test --watch false, ChromeHeadless, JUnit report in reports/
npm pack                               # prepack runs ng build, packs dist/*
npm publish                            # needs .npmrc + GITLAB_PROJECT_ID / GITLAB_TOKEN
```

Publishing requires renaming the package scope in `package.json` to the GitLab group slug and creating an `.npmrc` (see the app README). `node_modules` is not installed in this workspace.

## Architecture

### Java backend: contract-first

`src/main/resources/specs/openapi.yaml` is the source of truth. The `org.openapi.generator` Gradle plugin generates Spring interfaces (`WorkshopsApi`, `NotionsApi`) and DTOs into `src/main/java-generated`, which is wired in as an extra `sourceSet` and is gitignored. Never edit generated code: change the spec and rebuild. The same spec is also copied into `static/` by `processResources` so the bundled Swagger UI serves it.

Hand-written code follows the generated contract:

- `controllers/` - `@RestController`s that *implement* the generated API interfaces and translate DTOs to entities with ModelMapper.
- `services/` - business layer, also maps between the generated DTO (`Workshop`) and the JPA entity (`WorkshopModel`).
- `repositories/`, `models/` - Spring Data JPA.
- `WebMvcConfig` prefixes every `@RestController` path with `api`, so spec path `/workshops` is actually served at `/api/workshops`.

The app extends `SpringBootServletInitializer`, so it runs both as an executable boot WAR and inside an external Tomcat 10.1.24.

Database config comes from `application.properties` (localhost defaults, `ddl-auto=update`) and is overridden in containers by `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`. `db/` holds a pg_dump-style seed script plus `init_db.sh`, which parses a `DATABASE_URL` of the form `postgres://user:pass@host:port/db` and applies every `*.sql` of the folder it is given, in sorted order.

### Angular frontend

Standalone-component app (no NgModule): `main.ts` bootstraps `AppComponent` with `app.config.ts`, routes in `app.routes.ts` use a functional resolver that calls `OlympicService.getOlympics()`. Data is a static mock, `src/assets/mock/olympic.json`, fetched over HTTP, so there is no backend call to the Java API.

The production image is expected to serve the built `dist/olympic-games-starter` from `/app`, using `nginx/nginx.conf`. That config is written for an unprivileged container: pid and all temp paths are under `/tmp`, it listens on port 80, and it falls back to `index.html` for client-side routing.

### Deployment

Each app carries a `k8s/` folder (Deployment + Service, plus a Secret for the Java side) and a `values.tpl.yaml` whose keys are intentionally empty - they are templates to be filled by the pipeline. The remaining `# TODO:` comments mark exactly what the project expects: image references pointing at the GitLab container registry, the Postgres password in the Secret and in both Deployments, and an `imagePullSecrets` entry so the cluster can pull from the private registry.

Note that the k8s manifests and `docker-compose.yml` disagree on database names and credentials (`workshop-organizer-database` / `postgres` vs `workshopsdb` / `workshops_user`); reconciling them is part of filling in the TODOs.

## Gotchas

- `npm test` needs a Chrome binary and fails with `No binary for Chrome browser on your platform` if `CHROME_BIN` is unset. The snap chromium on this machine is unreliable under karma; the puppeteer cache works:
  `CHROME_BIN=~/.cache/puppeteer/chrome/linux-157.0.8103.50/chrome-linux64/chrome npm test` (5 specs, all passing). In a container, install Chrome and export `CHROME_BIN` in the image.
- `karma.conf.js` still declares `frameworks: ['jasmine', '@angular-devkit/build-angular']` and `angular.json` still uses the legacy `main: src/test.ts` option, even though the builder is now `@angular/build:karma`. Both are tolerated by that builder, tests run fine, leave them alone.
- Credentials are hardcoded in `application.properties`, `docker-compose.yml` and the k8s Secret. They are the training defaults, but do not copy them into anything that leaves this workspace.

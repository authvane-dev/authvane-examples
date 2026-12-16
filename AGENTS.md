# AGENTS.md

Instructions for AI coding agents (Claude, Gemini, Codex, Cursor and others) working in this repository. Human contributors may find them useful too.

## Project

Sample applications that show how to integrate with Authvane, a headless, multi-tenant identity and access management server. The server lives in `authvane-dev/authvane`, the Spring Boot connector in `authvane-dev/authvane-connector-spring`. Every example runs against a locally running Authvane server (API at `http://localhost:8080`, console at `http://localhost:4200`).

The examples are teaching material. Prefer code that is short, explicit and easy to read over clever abstractions, and keep each example self-contained.

## Repository layout

1. `spring-boot-sample-service/`: Spring Boot 4.1 (Java 21) resource service on port `8081`. Uses the published `dev.authvane:authvane-connector-spring-boot-starter` from Maven Central. Package root: `dev.authvane.spring.connector.sample`.
2. `sample-service-ui/`: Angular 22 client on port `4201`. Password login, self-registration, federated sign-in with PKCE, refresh-token rotation and calls to the sample service.
3. `google-login-ui/`: Angular 22 client on port `4202`. Minimal federated "Sign in with Google" flow.
4. Each example has its own `README.md` with setup steps. The root `README.md` lists the examples and the console setup they share.

## Commands

1. Sample service build and test: `cd spring-boot-sample-service && ./mvnw -B verify`
2. Sample service run: `cd spring-boot-sample-service && set -a && source .env && set +a && ./mvnw spring-boot:run`
3. Angular examples: `cd <example> && npm install && npm start`, and `npm run build` to check the build.

## Conventions

1. The sample service depends on a released connector version. When the connector releases a new version, update the version in `spring-boot-sample-service/pom.xml` and in the READMEs together.
2. Configuration comes from `.env` files. Each example ships a `.env.example` with placeholder or local-development values; real `.env` files are not committed.
3. The Angular examples generate `src/environments/environment*.ts` from `.env` through `scripts/load-env.js` before `start` and `build`. These files are gitignored. Do not edit them by hand and do not force-add them; change `.env`, `.env.example` or the defaults in `scripts/load-env.js` instead.
4. Call Authvane only through its documented public API (`/v1/{appSlug}/...`). Do not use internal or console-only endpoints in examples.
5. When behavior or setup changes, update the example's `README.md` in the same change.

## Language

Code, comments, log messages, error messages, commit messages and documentation are written in English.

## Security

1. Never commit `.env` files, client secrets, tokens or passwords. Confidential client secrets in examples are always empty placeholders.
2. Keep security-relevant steps in the examples (PKCE, `state` checks, token validation, permission checks) even when simplifying code; readers copy these examples.

## Branching

1. Never push directly to `main`, under any circumstances.
2. Do all development on a branch created from `development`.
3. When the work is done, open a pull request (merge request) from that branch into `development`.

## Working rules for agents

1. Before starting, update `development` and create a work branch from it: `git switch development`, `git pull`, then `git switch -c <type>/<short-description>`, where `<type>` is `feat`, `fix`, `docs`, `refactor`, `test` or `chore`.
2. Commit only on that work branch, with Conventional Commits messages (`feat: ...`, `fix: ...`, `docs: ...`).
3. Push only that work branch, then open a pull request from it into `development`. Never push to `main` or `development`, and never merge a pull request yourself; a human reviews and merges it.
4. Never run `git tag`, force-push, `git reset --hard`, or otherwise rewrite the history of a pushed branch.
5. Ask before adding a dependency or a new example.
6. Before finishing, build every example you changed: `./mvnw -B verify` for the sample service, `npm run build` for the Angular examples.

# Authvane Spring Boot Sample Service

A sample invoice management resource server built with Spring Boot 4.1 (Java 21) and [`authvane-connector-spring-boot-starter`](https://github.com/authvane-dev/authvane-connector-spring). It demonstrates:

- RS256 JWT access token validation against an Authvane application's JWKS.
- Startup synchronization of declared permissions with Authvane.
- Endpoint authorization via `@AppPermission`, `@PermissionGroup`, and `@AuthenticatedOnly`.
- Programmatic permission checks via `@DeclaredPermission` and `AuthvanePermissions` (requiring `invoice:approve-large` for amounts above 10,000).
- Tenant isolation using `AuthvanePrincipal#tenantId()`.

The connector dependency (`io.github.gunerkaanalkim.authvane:authvane-connector-spring-boot-starter:0.1.0`) is resolved directly from Maven Central.

---

## Prerequisites

1. Java 21 LTS.
2. A running [Authvane](https://github.com/authvane-dev/authvane#quickstart-with-docker-compose) server (default: `http://localhost:8080`).
3. An Authvane application property and a **Confidential** client registered under it.

---

## Environment Variables

Copy `.env.example` to `.env` (or export the variables in your shell):

```bash
cp .env.example .env
```

| Variable | Example | Description |
|---|---|---|
| `SERVER_PORT` | `8081` | HTTP port for the sample service |
| `AUTHVANE_BASE_URL` | `http://localhost:8080` | Base URL of the Authvane server |
| `AUTHVANE_APP_SLUG` | `acme` | Slug of the Authvane application property |
| `AUTHVANE_CLIENT_ID` | `cl_...` | Confidential client ID registered in Authvane |
| `AUTHVANE_CLIENT_SECRET` | `...` | Confidential client secret |
| `LOGGING_LEVEL_COM_AUTHVANE_SPRING_CONNECTOR` | `DEBUG` | Log level for the Authvane connector package |

---

## Running Locally

```bash
set -a && source .env && set +a
./mvnw spring-boot:run
```

Or pass the environment variables inline:

```bash
SERVER_PORT=8081 \
AUTHVANE_BASE_URL=http://localhost:8080 \
AUTHVANE_APP_SLUG=acme \
AUTHVANE_CLIENT_ID=<client-id> \
AUTHVANE_CLIENT_SECRET=<client-secret> \
LOGGING_LEVEL_COM_AUTHVANE_SPRING_CONNECTOR=INFO \
./mvnw spring-boot:run
```

To build and run the test suite:

```bash
./mvnw -B verify
```

---

## Endpoints

| Method | Path | Access / Permission |
|---|---|---|
| `GET` | `/public/ping` | Public (unauthenticated) |
| `GET` | `/me` | Authenticated (`@AuthenticatedOnly`) |
| `GET` | `/reports/summary` | `report:read` |
| `GET` | `/invoices` | `invoice:read` |
| `POST` | `/invoices` | `invoice:create` |
| `POST` | `/invoices/{id}/approve` | `invoice:approve` (and `invoice:approve-large` when amount > 10,000) |
| `DELETE` | `/invoices/{id}` | `invoice:delete` |
| `GET` | `/invoices/export` | `invoice:export` |

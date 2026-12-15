# Authvane Examples

Sample applications demonstrating how to integrate with [Authvane](https://github.com/authvane-dev/authvane) for user authentication, federated OIDC sign-in, and fine-grained permission enforcement.

## Prerequisites

All examples require a running Authvane server. Follow the [Authvane Quickstart](https://github.com/authvane-dev/authvane#quick-start) to start Authvane locally (API at `http://localhost:8080`; Management Console at `http://localhost` with the Quick Start, or `http://localhost:4200` in local development).

Before running an example, create the following in the Authvane Management Console:

1. **Application (Property):** Create an application (for example, `acme`) and at least one **Tenant** (for example, `acme-tenant`).
2. **Public Client (for the Angular UIs):** Create a **Public** client for browser sign-in and configure:
   - **Allowed origins:** `http://localhost:4201` (`sample-service-ui`) and/or `http://localhost:4202` (`google-login-ui`).
   - **Allowed redirect URIs** (for federated sign-in and logout): `http://localhost:4201/auth/callback`, `http://localhost:4201/login`, `http://localhost:4202/auth/callback`, `http://localhost:4202/login`.
3. **Confidential Client (for the Spring Boot sample service):** Create a **Confidential** client with service permissions enabled so `spring-boot-sample-service` can synchronize its declared permissions and resolve role permissions.

---

## Examples

| Directory | Stack | Port | What it demonstrates |
|---|---|---|---|
| [`spring-boot-sample-service`](spring-boot-sample-service/README.md) | Spring Boot 4.1 (Java 21) | `8081` | Resource server integration with [`authvane-connector-spring-boot-starter`](https://github.com/authvane-dev/authvane-connector-spring): RS256 JWT validation, `@AppPermission` endpoint authorization, `@DeclaredPermission` programmatic checks, and startup permission catalog sync. |
| [`sample-service-ui`](sample-service-ui/README.md) | Angular 22 + Tailwind CSS | `4201` | Full-stack client that authenticates users against Authvane (password login, self-registration, federated OIDC + PKCE sign-in, automatic refresh-token rotation, logout) and calls `spring-boot-sample-service`. |
| [`google-login-ui`](google-login-ui/README.md) | Angular 22 + Tailwind CSS | `4202` | Minimal federated **Sign in with Google** demo using Authvane's OIDC Authorization Code + PKCE S256 flow and displaying the decoded JWT access token header and claims. |

---

## Related Repositories

- [`authvane-dev/authvane`](https://github.com/authvane-dev/authvane) — Authvane server, Management Console, OpenAPI contracts, Docker setup, and documentation.
- [`authvane-dev/authvane-connector-spring`](https://github.com/authvane-dev/authvane-connector-spring) — Spring Boot starter library used by `spring-boot-sample-service`.

---

## License

The examples are licensed under the [MIT License](LICENSE). Copy and adapt them freely in your own projects.

## Security

Report security issues in Authvane through the [Authvane repository](https://github.com/authvane-dev/authvane/security/advisories/new), not through public issues.

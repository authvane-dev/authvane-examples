# Contributing to the Authvane examples

Thank you for your interest in the examples. Fixes, clearer explanations and new examples are all welcome.

## Before you start

1. **Security issues in Authvane:** Do not open a public issue. Follow the [Authvane security policy](https://github.com/authvane-dev/authvane/security/policy).
2. **Problems with the Authvane server or the connector:** Report them in the [Authvane](https://github.com/authvane-dev/authvane/issues) or [connector](https://github.com/authvane-dev/authvane-connector-spring/issues) repository.
3. **New examples:** Open an issue first and describe the integration you want to show, so we can agree on the scope.

## Guidelines

1. The examples are teaching material. Prefer short, explicit code over abstractions, and keep each example self-contained.
2. Keep the security-relevant steps (PKCE, `state` checks, token validation, permission checks) even when you simplify code. Readers copy these examples.
3. Configuration comes from `.env` files. Update `.env.example` when you add a setting, and never commit a real `.env` file or a client secret.
4. Update the example's `README.md` in the same change when setup or behavior changes.
5. Build every example you changed before you open the pull request: `./mvnw -B verify` for `spring-boot-sample-service`, `npm run build` for the Angular examples.

The conventions are also described in [AGENTS.md](AGENTS.md), which AI coding tools load automatically.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<optional scope>): <summary>`, with the example name as the scope, for example `fix(sample-service-ui): refresh the token before it expires`.

## License

The examples are licensed under the [MIT License](LICENSE). By submitting a contribution, you agree that it is licensed under the same license.

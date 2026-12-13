# Security Policy

## Supported Versions

`pakaiwa-platform` is a shared Go core library for the PakaiWA ecosystem. Security fixes and dependency updates are applied only to the active `main` branch and the latest auto-generated release tag (`v0.yy.m-dhhmm` in `Asia/Jakarta` time).

| Version / Branch | Supported |
| --- | --- |
| `main` (latest HEAD) | :white_check_mark: |
| Latest release tag (`v0.yy.m-dhhmm`) | :white_check_mark: |
| Older release tags | :x: |

> **Runtime Requirement**: Ensure downstream services build with the Go toolchain version specified in [go.mod](go.mod) and keep `github.com/PakaiWA/pakaiwa-platform` updated to the latest tag.

## Security Boundaries & Caller Responsibilities

Because `pakaiwa-platform` is a foundational library imported by downstream services, callers must uphold the following boundaries:

- **SSRF Protection (`messaging/http` & `http/client`)**:
  - `messaging/http.NewHttpProducer` validates URL syntax (`url.ParseRequestURI`) and restricts schemes to `http` and `https`, blocking non-HTTP schemes such as `file://` or `gopher://`.
  - Neither `messaging/http` nor `http/client` filters private, loopback, or link-local IP/CIDR ranges. Downstream services accepting external or user-supplied URLs (e.g., webhook targets) **must** enforce hostname/IP/CIDR validation before passing URLs to `pakaiwa-platform`.
- **Password Hashing (`security/password`)**:
  - Uses `bcrypt` (`bcrypt.DefaultCost`), which enforces a maximum input length of 72 bytes. Downstream services must validate password length at the API/DTO layer.
- **Credential & Secret Hygiene**:
  - Sensitive configuration fields (such as `cache/redis.Config.Password`) are tagged with `json:"-"` to prevent accidental log exposure. Downstream services must ensure secrets are never logged via `ctxmeta` fields or error messages.
- **Reverse Proxy Trust (`http/server/fiber`)**:
  - `DefaultOptions()` enables `TrustProxy` and `EnableIPValidation`. Services deployed behind reverse proxies should explicitly populate `Options.TrustedProxies`.

## Automated Security Tooling

This repository uses:

- **CodeQL** ([codeql.yml](.github/workflows/codeql.yml)) for Go and GitHub Actions code scanning.
- **Dependabot** for automated dependency update pull requests.
- **Pre-push local checks** ([.pre-commit-config.yaml](.pre-commit-config.yaml)) including `govulncheck ./...`, `gosec ./...`, and `staticcheck ./...`.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, report vulnerabilities privately through GitHub Security Advisories:

- **Report URL**: https://github.com/PakaiWA/pakaiwa-platform/security/advisories/new

When submitting a report, please include:

1. Affected package or file path and release tag / commit hash.
2. A clear description of the vulnerability and potential impact.
3. Steps to reproduce or a minimal proof of concept.

Maintainers will review reports privately via the GitHub Security Advisory thread and coordinate a fix on `main` followed by a new release tag.

# Proposal

## Why

The server pins Echo `v5.0.4` and Go `1.26`. Echo has shipped `v5.4.0`–`v5.5.0`
with several security fixes (scheme spoofing, static path traversal, redirect
hardening) and bug fixes in middleware we use (Gzip `Accept-Encoding` quality
values, response flush/commit, zoned IPv6 `RealIP`). Go `1.27` is the current
stable toolchain. Staying current keeps the security baseline and CI aligned.

## What Changes

- Bump `github.com/labstack/echo/v5` from `v5.0.4` to `v5.5.0` (and the
  transitive `golang.org/x/time` it pulls) via `go get` + `go mod tidy`.
- Raise the `go` directive in `go.mod` from `1.26.0` to `1.27.0`; CI and the
  release workflow follow it through `go-version-file: go.mod`.
- Docker build stage: `golang:1.26-alpine` → `golang:1.27-alpine`.
- Docs: Go version in `README.md` ("Go 1.27+") and the `AGENTS.md` stack table.
- Preserve current behaviour against two Echo defaults that changed: disable
  group auto-404 routes (unknown `/api/admin/*` stays 404, not 401) and set the
  30 s `WriteTimeout` that Echo no longer applies.
- `frontend/go.mod` marker module follows the `go 1.27.0` directive.
- No HTTP API, CLI or UI behaviour changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None — dependency and toolchain upgrade only (`skip_specs: true`).

## Impact

- `go.mod`, `go.sum`, `frontend/go.mod`, `internal/server/server.go` (+ test), `Dockerfile`, `README.md`, `AGENTS.md`, `CHANGELOG.md`.
- Building from source now needs Go 1.27+.
- Echo behaviour changes reviewed against our usage (see design.md); none
  affects go-dash.

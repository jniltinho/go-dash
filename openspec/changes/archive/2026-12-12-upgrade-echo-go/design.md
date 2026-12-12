# Design

## Context

go-dash uses Echo v5 for routing and these built-in middlewares: `Recover`,
`RequestID`, `Gzip`, `BodyLimit`, `RequestLoggerWithConfig`. It starts with
`echo.StartConfig.Start`/`StartTLS(certFile, keyFile)` and uses `c.RealIP()`
(via a configured `IPExtractor`) as the login/unlock rate-limit key. HTTPS
detection for HSTS and the `Secure` cookie is our own `isHTTPS` (honours
`X-Forwarded-Proto` only with `trust_proxy`), not `Context.Scheme()`. Static
files are served by our own SPA handler, not `e.Static`/`middleware.Static`.
No Proxy, Rewrite, CSRF, CORS, JSONP, MethodOverride or redirect middleware
from Echo is used.

## Goals / Non-Goals

**Goals:**
- Run on Echo v5.5.0 and Go 1.27 with all existing tests (Go, Vitest, e2e) green.

**Non-Goals:**
- Adopting new Echo APIs or Go 1.27 language features (`go fix` modernizations).
- Upgrading other Go or npm dependencies.

## Decisions

- **Upgrade straight to v5.5.0** rather than stepping through minors: no public
  API removals between v5.0.4 and v5.5.0; the code compiles unchanged.
- **Review of Echo behaviour changes against our usage:**
  - `StartTLS` no longer mutates the caller's `TLSConfig` — we pass none, so no effect.
  - `Context.Scheme()` / Secure middleware trust changes — unused (own `isHTTPS`).
  - Static / Proxy / Rewrite / redirect / CSRF / JSONP changes — unused.
  - Gzip now honours `q=0` and skips already-encoded responses — strictly safer.
  - `RealIP()` drops IPv6 zones (`fe80::1%eth0` → `fe80::1`) — only affects
    in-memory rate-limit keys; no persisted data.
  - Built-in error handler clears stale encoding headers — we use our own
    error mapping writing JSON through `c.JSON`, unaffected in practice.
- **Keep unknown API paths a 404** (found in Codex review): since v5.3.0 Echo
  auto-registers a `RouteNotFound` per group, which runs the group's
  middleware first, so an anonymous `GET /api/admin/nope` became `401`. We set
  `echo.Config{NoGroupAutoRegister404Routes: true}`; the explicit
  `api.RouteNotFound("/*")` keeps answering 404. Covered by
  `TestUnknownAPIRoutesAreNotFound`.
- **Keep the 30 s write timeout** (found in Codex review): since v5.1.0
  `StartConfig` no longer sets `http.Server.WriteTimeout` (was 30 s). We set it
  in `BeforeServeFunc` next to the header/idle timeouts so slow clients stay
  bounded as before.
- **`go 1.27.0` directive** (not a `toolchain` line): CI reads it via
  `go-version-file`; the Docker stage is pinned to the matching minor.

## Risks / Trade-offs

- [Subtle middleware behaviour change in production] → full `make test` and
  `make e2e` against the real binary before release.
- [Contributors on Go 1.26 can no longer build] → documented in README and CHANGELOG.

## Migration Plan

Release as a patch/minor version; rollback is reinstalling the previous release
binary or image (no database migration involved).

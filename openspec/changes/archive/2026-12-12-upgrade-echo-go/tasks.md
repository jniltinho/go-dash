# Tasks

## 1. Dependencies and toolchain

- [x] 1.1 Bump Echo to v5.5.0 and the `go` directive to 1.27.0 (`go get github.com/labstack/echo/v5@v5.5.0`, `go mod edit -go=1.27.0`, `go mod tidy`); verify `go build ./...` succeeds
- [x] 1.2 Update the Docker build stage to `golang:1.27-alpine`; verify with `grep golang: Dockerfile`
- [x] 1.3 Update Go version in `README.md` and the `AGENTS.md` stack table; verify `grep -rn "1\.26" README.md AGENTS.md` returns nothing

- [x] 1.4 Keep unknown API routes 404 (`NoGroupAutoRegister404Routes`) and the 30 s `WriteTimeout`; verify with `go test ./internal/server -run TestUnknownAPIRoutesAreNotFound`

## 2. Verification

- [x] 2.1 `make fmt && make lint && make test` pass
- [x] 2.2 `make build && make e2e` pass against the new binary
- [x] 2.3 Add an `Unreleased`/next-version entry to `CHANGELOG.md` describing the upgrade

## Workflow follow-up

- Validate with Codex (read-only), archive the change, commit, push and cut the release with the `create-release` skill.

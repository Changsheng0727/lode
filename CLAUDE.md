# lode — notes for Claude Code

- The full product spec is in `SPEC.md`. Read it before starting any work. Where it is silent, follow §12 and record decisions in `docs/decisions.md`.
- Build one milestone at a time (§10), in order. At the end of each milestone: `go vet ./...`, `go test ./...` and `go build ./cmd/lode` must pass; commit with a message `M<n>: <summary>`; then stop for review unless told to continue.
- Go module path: `github.com/aurelius15/lode`. Binary: `lode`. `CGO_ENABLED=0`.
- Keep dependencies to the ones in SPEC.md §3 unless there is a clear reason; note any addition in `docs/decisions.md`.
- Never put real hosts, credentials or secrets in code, tests, fixtures or commits. Test configs use `localhost` and `env:` / `cmd:` password sources only.
- All I/O runs in `tea.Cmd`s; `Update` / `View` never block (§8 Rules).

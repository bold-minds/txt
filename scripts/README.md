# scripts

## validate.sh

```bash
./scripts/validate.sh        # local mode
./scripts/validate.sh ci     # ci mode: stricter, see below
```

Runs the repository's checks locally, in the order below. Needs Go (at
least the version in `go.mod`), git, and bash. It runs golangci-lint at
the version CI pins; if that version is not installed, it builds it with
`go run` (slow the first time, cached after).

### Steps

The script stops at the first failing step.

1. **Environment Check**: Go and git are installed, the installed Go is at
   least the `go` version in `go.mod`, and the directory is a git repository.
2. **Linting**: `gofmt -l .` must list no files, then `golangci-lint run`
   with `.golangci.yml` (which includes `go vet`, staticcheck and gosec).
3. **Build Validation**: `go build ./...`, then `go mod tidy`. In ci mode,
   any change `go mod tidy` makes is a failure; in local mode it is kept.
4. **Unit Tests**: `go test -race ./...`, writing `coverage.out`.
5. **Integration Tests**: `go test -tags=integration` in `./test`,
   `./tests`, `./integration` or `./e2e`, if any of them has test files.
   Skipped with `SKIP_INTEGRATION=true`.
6. **Coverage Check**: total coverage from `coverage.out` must be at least
   `COVERAGE_THRESHOLD`. In ci mode it also writes `coverage.html`.
7. **Documentation**: `README.md` must exist (required in ci mode). Warns
   about `internal/*`, `pkg/*` or `cmd/*` directories without a README.
8. **Final Validation**: in ci mode, the working tree and index must have
   no uncommitted changes.

### Settings

| Variable | Default | Meaning |
|----------|---------|---------|
| `COVERAGE_THRESHOLD` | `80` | Minimum total coverage, in percent. Keep it equal to `COVERAGE_FLOOR` in `.github/workflows/test.yaml`. |
| `TEST_TIMEOUT` | `10m` | Timeout for `go test` and golangci-lint. |
| `INTEGRATION_TAG` | `integration` | Build tag for integration tests. |
| `SKIP_INTEGRATION` | `false` | `true` skips step 5. |
| `GOLANGCI_LINT_VERSION` | `v2.15.0` | golangci-lint version; matches `test.yaml`. |

Exit code 0 means every step passed; 1 means one failed.

### How it relates to CI

`.github/workflows/test.yaml` does not call this script. It runs the
same checks as separate jobs, plus what a laptop cannot: the
macOS/Windows and oldest-Go legs, benchmarks, and govulncheck.

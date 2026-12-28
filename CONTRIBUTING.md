# Contributing to netcdf

Thank you for your interest in contributing to scigolib/netcdf!

## Prerequisites

- **Go 1.27 or newer** (the `go` line of `go.mod`; [download](https://go.dev/dl/))
- Optional, for interop checks: the netCDF C tools (`ncgen`, `ncdump`, `nccopy`) and Python
  with `h5py`

## Building & Testing

```bash
go build ./...                  # build all packages
go test ./...                   # run all tests
go test -v -run TestName        # run a single test
go test -cover ./...            # check coverage
```

### Oracle checks

The differential harness compares our reader and writer against netCDF-C's own tools over a
corpus from its test suite. It needs `ncgen`, `ncdump` and `nccopy` (the `netcdf-bin`
package on Debian/Ubuntu) and never skips with the tag set — a missing tool is a failure:

```bash
go test -tags oracle -run TestOracle -v ./...
# or point at one directory that holds all three tools:
NETCDF_ORACLE_BIN=/path/to/tools go test -tags oracle -run TestOracle -v ./...
```

The race detector needs cgo: `go test -race ./...` runs on Linux, macOS, or in WSL on Windows.

## Code Style

- Run `gofmt ./...` before every commit; exported identifiers have doc comments.
- Zero cgo and no external dependencies without a discussion first.
- The classic NetCDF formats are big-endian by definition: never assume the host byte order,
  decode with `encoding/binary` and an explicit order.
- Binary parsers check every length and offset against the input size before allocating.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:`, `fix:`, `docs:`, `test:`, `chore:`.

## Pull Request Workflow

1. Branch from `main` and make your change with tests.
2. A bug fix starts with a test that fails before the fix; a parser change names the spec
   section or the `ncdump`/`nccopy` output it is checked against.
3. Verify:
   ```bash
   gofmt -l .      # must print nothing
   go test ./...
   golangci-lint run
   ```
4. Open the pull request against `main`. The `Required checks` gate must be green, and every
   pull request needs one approving review from someone other than its author.

Contributors do not edit `CHANGELOG.md`. For a change users can notice, the maintainers write the
`[Unreleased]` entry — at merge or in the release preparation — crediting the author
(`(#N, by @login)`); the pull request description carries the summary the entry is written from.
One writer keeps the file in one voice, and two open pull requests never collide in the same
`[Unreleased]` section.

## Reporting Bugs

- Include the file that reproduces the problem when you can (the smallest one that does), the
  format (CDF-1, CDF-2, CDF-5 or NetCDF-4), what you expected and what happened.
- Security issues go through [SECURITY.md](SECURITY.md), never a public issue.

## License

By contributing you agree that your contributions are licensed under the MIT License.

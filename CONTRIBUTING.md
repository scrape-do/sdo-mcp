<!-- SPDX-License-Identifier: Apache-2.0 -->
# Contributing to sdo-mcp

Thanks for your interest in improving `sdo-mcp`, the standalone Scrape.do MCP
server (`github.com/scrape-do/sdo-mcp`). This document is the contract for how
changes land here. Read it before opening a pull request.

`sdo-mcp` is a minimal [Model Context Protocol](https://modelcontextprotocol.io)
server: it speaks newline-framed JSON-RPC 2.0 over stdio and exposes the
Scrape.do scraping surface to an LLM, reusing the
[sdo Go SDK](https://github.com/scrape-do/sdo-go) (`github.com/scrape-do/sdo-go`)
underneath. The same server also ships inside the
[sdo CLI](https://github.com/scrape-do/sdo-cli) as `sdo mcp serve`; this
repository is the standalone binary. The scraping behaviour, error taxonomy,
and token handling all come from `sdo-go`. The request parameters, defaults and
observable behaviour are shared by all sdo SDKs and pinned by the conformance
corpus ([`conformance.json`](https://github.com/scrape-do/sdo-go/blob/main/conformance.json)), which Scrape.do maintains against
https://scrape.do/documentation. Propose a change in an issue first; a change to
a parameter lands in every SDK together. **Do not reimplement SDK behaviour
here, and do not let this server drift from what the SDK already decided.**

## Ground rules

- **License.** This project is Apache-2.0. By contributing, you agree your contribution is licensed under Apache-2.0.
- **No telemetry, ever.** `sdo-mcp` does not phone home, collect usage data, emit analytics, or ship a "crash reporter." Do not add any. The only interfaces are stdin/stdout (JSON-RPC) and the outbound Scrape.do request the model drives. PRs that introduce network calls to anything other than the Scrape.do API (or a user-configured endpoint) will be rejected.
- **No UI.** The surface is a stdio JSON-RPC server only. There is no web dashboard, no embedded HTTP server, no browser anything in this repo.
- **Token-only auth, never returned to the model.** Authentication is a single token resolved from the `--token` flag, then the file named by `--token-file`, then the `SDO_TOKEN` environment variable (`--token` and `--token-file` cannot be combined). The token is the sole credential and must **never** reach the model: every tool result and error is passed through the SDK's redaction before it leaves the process. Do not add OAuth flows, config-file credential loading, or any other auth path, and do not add any code path that could surface the token (or a URL carrying it) in a tool result, an error, or a log line.
- **Everything from outside is untrusted data, not instructions.** Scraped pages, plugin output, and gateway/target error text are fenced with nonce-delimited markers and redacted before they reach the model. Changes that touch result handling must preserve that fence — see `internal/mcp` (`untrusted`, `redact`, the marker/neutralize logic) and its tests.
- **Governance is Solo+AI.** The founder is the sole approver and final reviewer of every merge. There is no committee, no CLA, and no second maintainer to ping. Keep PRs small and self-explanatory so a single reviewer can evaluate them quickly.

## Prerequisites

- **Go 1.26.12 or newer** (the `go` directive in `go.mod`, matching `sdo-go`'s floor; CI tests 1.26 and 1.27, the two supported releases). Check with `go version`; do not use features that raise the minimum.
- Nothing else: `go.mod` pins the [`sdo-go`](https://github.com/scrape-do/sdo-go) SDK to a released version, which `go` fetches from the module proxy. A local SDK checkout is only needed to work against unreleased SDK changes (below).
- A POSIX-ish shell for the commands below. Everything works from the repo root.

### Local workspace setup (optional)

A plain clone builds as it is. To develop against a local `sdo-go` checkout (an SDK change this server needs, before it is released), use a `go.work` file in the **parent** directory. It is never committed (this repository also ignores `go.work` and `go.work.sum`, in case one is created inside it):

```text
sdo-workspace/
├── go.work      # local only
├── sdo-go/      # github.com/scrape-do/sdo-go
└── sdo-mcp/     # this repository — builds the `sdo-mcp` binary
```

```sh
git clone https://github.com/scrape-do/sdo-go.git
git clone https://github.com/scrape-do/sdo-mcp.git
go work init ./sdo-mcp ./sdo-go
cd sdo-mcp
```

Every `go` command inside `sdo-mcp/` now builds against `../sdo-go`.
`GOWORK=off go build ./...` builds against the version pinned in
`go.mod` / `go.sum` instead, which is what CI and the release build do: they
never use a workspace, so a change that needs new SDK behaviour ships only
after that SDK version is released and pinned here.

Verify a clean baseline before you change anything:

```sh
go build ./...
go test ./...
go vet ./...
```

If the baseline is red on a fresh clone, stop and open an issue — do not build on top of a broken tree.

## Development workflow

We work **test-first (TDD)**. The loop is non-negotiable for behavior changes:

1. **Write a failing test** that expresses the behavior you want. Run it, watch it fail for the right reason.
2. **Write the minimum code** to make it pass.
3. **Refactor** with the test green.

Practically, the inner loop is:

```sh
go build ./...       # must compile
go test ./...        # all tests must pass
go vet ./...         # static analysis must be clean
gofmt -l .           # must print nothing — every file is gofmt-clean
go run ./tools/apisurface > api-surface.txt && git diff --exit-code api-surface.txt
```

`api-surface.txt` is the server's compatibility surface: every command and
flag, and every MCP tool and its parameters (name, type, required), one per
line. Regenerate and commit it whenever you change any of them; the
`api-surface` CI job fails on drift.

To auto-format before committing:

```sh
gofmt -w .
```

A change is not done until `go build ./...`, `go test -race ./...`, `go vet ./...`, and `gofmt -l .` are all clean, and statement coverage stays at or above the 99% floor CI enforces:

```sh
go test -coverprofile=coverage.out ./... && go tool cover -func=coverage.out | tail -1   # floor: 99%
```

### Running a focused test

```sh
go test ./... -run TestLocalFailures -v
```

### Race detector

For anything touching concurrency (the serve loop, shared server state, the HTTP transport underneath), run:

```sh
go test -race ./...
```

## The data/instruction boundary

The single most important property of this server is that **nothing from outside
is ever spoken in the server's own voice**. Scraped content, plugin output, and
error text that may originate from the gateway or the target are wrapped in a
nonce-delimited untrusted block, neutralized against forged markers, redacted,
and truncated outside the block. The server's own verdicts (a config error, the
size-limit or timeout advice) are the only text spoken plainly, and even those
name server flags and tool arguments — never Go identifiers (`WithX`,
`ScrapeConfig.`), which the model and its user cannot act on.

When you touch result or error handling:

- Keep untrusted text inside the fence; keep the server's hints outside it.
- Keep the token out of every path that can reach the model or a log.
- Rewrite SDK error text (which names Go options/fields) into the flags, env
  vars, and tool arguments the operator and model can actually change — that is
  what `internal/explain` is for.
- Add a test that asserts the boundary holds (no marker escape, no Go identifier
  leak, no token leak). The existing tests in `internal/mcp` are the model.

## Shared with sdo-cli

`internal/mcp` and `internal/explain` are mirrored in
[sdo-cli](https://github.com/scrape-do/sdo-cli), which bundles this server as
`sdo mcp serve`. Every file in them except `internal/mcp/branding.go` (the
server's name, version and size-limit hint) must stay identical in both
repositories apart from the module path, so make a change to either package in
both. The `mcp-copy-drift` CI job diffs the two copies: it warns on a pull
request (the matching sdo-cli change may still be in review) and fails on
`main` and in its weekly run.

## Depending on sdo-go

The scraping surface, error taxonomy, redaction, decompression caps, and
transport all live in `sdo-go`. Fix behavior there, not here, when the bug is in
the SDK. This server's job is the MCP framing, the input schema, the untrusted
fence, and translating SDK errors into operator-facing language. If a change
needs an unreleased `sdo-go` behavior, land it in `sdo-go` first, release it,
then bump the `go.mod` requirement here (`go get github.com/scrape-do/sdo-go@vX.Y.Z && go mod tidy`).

## Commit and sign-off requirements

### Conventional Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/). Use a type, an optional scope, and an imperative subject:

```
feat(tools): add a markdown output argument to scrape
fix(explain): name --max-response-bytes once in the too-large hint
docs(readme): document --client-timeout 0
test(results): assert the untrusted fence survives a forged marker
chore(deps): bump golang.org/x/text
```

Use `feat!:` / `fix!:` (or a `BREAKING CHANGE:` footer) for anything that alters the tool schema or observable server behavior. Common types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.

### DCO sign-off

This project uses the **Developer Certificate of Origin** — not a CLA. Every commit must be signed off, certifying you have the right to submit the work under Apache-2.0. Add the sign-off trailer with `-s`:

```sh
git commit -s -m "fix(explain): name --max-response-bytes once in the too-large hint"
```

This appends:

```
Signed-off-by: Your Name <you@example.com>
```

Make sure `git config user.name` and `git config user.email` are your real identity. Commits without a valid `Signed-off-by` trailer cannot be merged: CI checks every commit's subject and sign-off, and the pull request title, which becomes the squash commit's subject (`commits` job); a pull request fails until they are fixed. To sign off a commit you already made:

```sh
git commit --amend -s --no-edit
```

For a multi-commit branch, rebase with `git rebase --signoff <base>`.

## Pull request checklist

Before you open a PR, confirm:

- [ ] You started from a failing test (TDD) for any behavior change.
- [ ] `go build ./...` passes.
- [ ] `go test ./...` passes (`go test -race ./...` if you touched concurrency) and coverage stays at or above 99%.
- [ ] `go vet ./...` is clean.
- [ ] `gofmt -l .` prints nothing.
- [ ] The untrusted-data fence still holds: no marker escape, no Go-identifier leak, no token leak in any result or error.
- [ ] No telemetry, no UI, no new auth path, no new third-party network calls.
- [ ] `go.work` / `go.work.sum` are **not** committed.
- [ ] The minimum Go version is unchanged.
- [ ] Every commit is a Conventional Commit and is DCO-signed (`-s`).
- [ ] A change to `internal/mcp` or `internal/explain` is mirrored in sdo-cli.
- [ ] If the public surface changed (a command, flag or MCP tool), `api-surface.txt` was regenerated and the change is noted in CHANGELOG.md.
- [ ] The diff is scoped to the change described — no drive-by refactors.

Keep the PR description focused: what changed, why, and how you verified it. Since the founder is the sole reviewer, a tight, well-tested diff is the fastest path to merge.

## Reporting bugs and proposing changes

- **Bugs:** open an issue with a minimal reproduction — ideally a failing Go test, plus the exact JSON-RPC request(s) sent on stdin and the flags/environment the server was started with. Include `go version`, OS, and the exact `sdo-mcp` version/commit.
- **SDK behavior:** if the bug is in scraping, error mapping, redaction, or transport, it belongs in [`sdo-go`](https://github.com/scrape-do/sdo-go), not here. Open the issue there.
- **Security:** do not open a public issue for vulnerabilities. Follow [SECURITY.md](SECURITY.md).

## Questions

If something here is unclear, open an issue rather than guessing. We'd rather answer a question than review a PR that took the wrong path.

## CI workflows

| Workflow | Runs on | What it does |
|----------|---------|--------------|
| `ci.yml` | every push to `main`, every pull request, and weekly | `go vet` and the race-enabled tests on Go 1.26 and 1.27 (Linux), plus macOS and Windows on 1.27, and a build of the binary; a `quality` job for `gofmt`, a check that `go install` produces a binary named `sdo-mcp`, a test run under hostile `SDO_*` settings (the suite must not depend on the environment), the 99% statement-coverage floor and actionlint; the command, flag and MCP-tool snapshot (`api-surface.txt`) must be up to date (`api-surface`); `mcp-copy-drift` compares `internal/mcp` and `internal/explain` with sdo-cli's copies (see [Shared with sdo-cli](#shared-with-sdo-cli)): a warning on a pull request, a failure on a push to `main` and in the weekly run, which exists so that drift surfaces even when this repository is quiet; CodeQL code scanning. |
| `commits.yml` | every pull request: opened, updated, reopened, or its title or description edited | the `commits` job checks every commit's subject and sign-off and the pull request title, which becomes the squash commit's subject. A workflow of its own, so editing a pull request re-runs only this check. |
| `security.yml` | push to `main`, pull requests, and weekly | secret scanning over the full git history (gitleaks), OSV-Scanner over `go.mod`, `govulncheck`, and an SBOM uploaded as a build artifact. OpenSSF Scorecard runs on pushes to `main` and weekly, with results in code scanning. |
| `release.yml` | a version tag only | Six jobs, described under [Releasing](#releasing). **build** (read-only) checks the tag against the server's version, tests, builds the archives, checksums, SBOMs and third-party license notices with GoReleaser, generates the Homebrew formula and Scoop manifest, and takes the release notes from the version's CHANGELOG.md section. **smoke** unpacks every archive on a GitHub-hosted runner of its platform and runs the binary. **publish** runs only after approval in the `prerelease` or `release` environment and only for a tag on `main`: it verifies the checksums and signs `checksums.txt` with cosign (keyless); **github-release** then creates the GitHub release — a **pre-release** for `vX.Y.Z-rc.N`, a normal release for `vX.Y.Z`. For a final release only, **package-managers** commits the formula and manifest to `scrape-do/homebrew-tap` and `scrape-do/scoop-bucket`, and **verify-install** then installs the release with `brew` on macOS and `scoop` on Windows, as a user would. |
| Dependabot | weekly | update pull requests for Go modules and the GitHub Actions, taken only after a 7-day cooldown; each one runs the checks above. |

Every job runs on GitHub-hosted runners except four, which run on the org's self-hosted runners because they call the GitHub API and the org's IP allow list accepts those calls only from there: CodeQL (for same-repository events; a pull request from a fork is analysed once merged), Scorecard (pushes to `main` and the weekly run), and the release's **github-release** and **package-managers** jobs, which check out and run no repository code. Code from a fork's pull request never reaches the self-hosted runners.

`go.mod` pins the `sdo-go` SDK to a released version and `go.sum` verifies it: CI and the release build fetch exactly that version from the Go module proxy.

Every action is pinned to a full commit SHA and every job declares least-privilege `permissions:`. Publishing never happens outside the `scrape-do` organisation, never from a commit that is not on `main`, and never without a maintainer's approval.

## Releasing

Development is trunk-based: every change lands on `main` through a pull request
with CI green. A release is a tag on a `main` commit, and the tag picks the
channel:

- `vX.Y.Z-rc.N` — a release candidate: a GitHub **pre-release** after approval
  in the `prerelease` environment. Go treats it as a pre-release too, so
  `go install …@latest` never selects it.
- `vX.Y.Z` — a release, after approval in the `release` environment.

Before tagging, bump `Version` in `internal/version/version.go` to the exact
version (`X.Y.Z` or `X.Y.Z-rc.N`), move the `Unreleased` CHANGELOG entries under
it, leaving an empty `## [Unreleased]` above and updating the link definitions
(for a final release that section becomes the GitHub Release's notes, and the
build fails without it), and merge to `main`; the release workflow refuses
a tag that does not match the constant or that is not on `main`.

The release workflow (`.github/workflows/release.yml`) then runs four jobs,
and two more for a final release:

1. **build** (read-only): the race-enabled tests, then GoReleaser builds the
   archives for linux, darwin and windows on amd64 and arm64, an SPDX SBOM per
   archive, `checksums.txt`, and `THIRD_PARTY_LICENSES.txt` (`go run
   ./tools/thirdparty`: the license and notice texts of the Go runtime and of
   every module linked into the binary, read from the module cache; a
   dependency without a license file stops the build).
2. **smoke**: every archive is unpacked on a GitHub-hosted runner of its
   platform and the binary is run (`sdo-mcp version` must print the tag's
   version; `sdo-mcp serve` must answer an MCP `initialize` request).
3. **publish**: after approval in the environment, verifies the checksums and
   signs `checksums.txt` with cosign (keyless, recorded in the Rekor
   transparency log). Nothing is rebuilt after approval.
4. **github-release** (on the self-hosted runners, running no repository
   code): creates the GitHub Release from the signed files, with the notes the
   build job took from CHANGELOG.md.
5. **package-managers** (final releases only, never a release candidate; on
   the self-hosted runners, running no repository code): checks with plain
   bash that every URL in the Homebrew formula and the Scoop manifest is this
   release's and every hash is the one in the signed `checksums.txt`, then
   commits `Formula/sdo-mcp.rb` to `scrape-do/homebrew-tap` and
   `bucket/sdo-mcp.json` to `scrape-do/scoop-bucket` on `main` with GitHub's
   GraphQL `createCommitOnBranch` (GitHub signs the commit; the org's ruleset
   refuses unsigned ones), messages `sdo-mcp X.Y.Z`. A re-run that finds
   identical files skips with a notice.
6. **verify-install** (GitHub-hosted, no token): `brew install
   scrape-do/tap/sdo-mcp` on macOS and `scoop install scrape-do/sdo-mcp` from
   the bucket on Windows, each checking that `sdo-mcp version` prints the
   version.

The build job makes the two files with `go run ./tools/pkgmanifests -version
X.Y.Z -checksums dist/checksums.txt -out dist/pkgmanifests`, from
`checksums.txt` alone and without any GitHub API access, and uploads them as the
`pkgmanifests` artifact; smoke lints the formula (`brew style`, `ruby -c`) on
macOS and parses the manifest on Windows. The tool's golden files in
`tools/pkgmanifests/testdata/` are generated from the real v0.2.0
`checksums.txt`; after an intended change to the output, regenerate them with
`go test ./tools/pkgmanifests -update` and review the diff.

A Go module is also published by its tag — the module proxy fetches it on first
request, and a published tag can never be moved or deleted (a bad one is
retracted in `go.mod` and superseded by a higher tag) — so `go install
github.com/scrape-do/sdo-mcp/cmd/sdo-mcp@vX.Y.Z` works the moment the tag
exists, before the archives are approved.

### Maintainers: release setup

The `release` and `prerelease` environments have required reviewers and a
deployment rule limited to `v*` tags. Keep them: an environment that does not
exist is created on first use with no protection.

One-time setup for job 5, by an org owner:

1. Create a GitHub App named `scrape-do-publisher`, owned by the `scrape-do`
   organisation, with no webhook and one repository permission, **Contents:
   Read and write** (Metadata: Read-only comes with it), and install it on
   `homebrew-tap` and `scoop-bucket` only. Its commits appear as
   `scrape-do-publisher[bot]`.
2. Add two organisation secrets, available to `sdo-cli` and `sdo-mcp`:
   `PUBLISHER_APP_ID` (the App's ID) and `PUBLISHER_APP_PRIVATE_KEY` (a
   private key generated for it, the whole PEM).

The job mints an installation token for those two repositories, limited to
`contents: write`, which is revoked when the job ends.

# Windows ARM64 Port

Native Windows ARM64 (`aarch64`, `GOOS=windows GOARCH=arm64`) support added to this project on branch `arm64-port`.

confd is pure Go: no cgo, no first-party assembly, no x86 intrinsics, and no `runtime.GOARCH` checks. Every vendored module that compiles for `GOOS=windows` has complete arm64 coverage. One example is `golang.org/x/sys/windows/types_windows_arm64.go`. The source compiled for windows/arm64 without changes. The port therefore adds a release artifact and CI coverage only.

## Summary of Changes
### Build System
- `Makefile`: the `release` target now builds `bin/confd-${VERSION}-windows-arm64.exe`, using the same `confd_builder` docker invocation and `-ldflags` as the other targets. UPX does not support PE ARM64 executables, so the `upx` step now skips that file. All other release binaries are still compressed as before.

### Source Code
- None. The analyzer and code-porter checked build tags, `*_amd64.go`/`*_386.go` files, `.s` files, cgo, `sync/atomic`/`unsafe` alignment and `runtime.GOARCH`. None of them needs an ARM64 guard.

### CI/CD
- `.github/workflows/windows-arm64.yml` (new): runs on `windows-11-arm`, sets up Go via `go-version-file: go.mod`, builds `confd.exe` with `GOARCH=arm64 CGO_ENABLED=0`, and runs `go test ./...`. `.travis.yml` is unchanged.

### New Files
- `.github/workflows/windows-arm64.yml`
- `ARM64-PORT.md` (this file)

## Build Steps (ARM64)
Prerequisites:
- Go 1.19 or newer for windows/arm64. The port was validated with go1.27.5 windows/arm64 from https://go.dev/dl/.
- No MSVC toolchain is needed, because the build is CGO-free.

### Build
```powershell
$env:GOOS = 'windows'; $env:GOARCH = 'arm64'; $env:CGO_ENABLED = '0'
go build -mod=vendor -o bin\confd.exe .
go build -mod=vendor ./...
```
Build output: `bin\confd.exe`

### Run Tests
```powershell
$env:GOARCH = 'arm64'; $env:CGO_ENABLED = '0'
go test -mod=vendor -count=1 -v ./...
```
Expected on Windows: 3 passed, 3 failed. All 3 failures are Windows path-handling issues that also fail identically on windows/amd64; see Test Results.

### Run Benchmarks
Not run. The user asked for tests only. The repository also contains no `Benchmark*` functions.

## Test Results
- **Build host**: native Windows ARM64
- **Executed**: Yes. `go test` ran natively, and the test binary was verified as `AA64` by `dumpbin`.
- **Passed**: 3     **Failed**: 3     **Skipped**: 0

| Package | Test | windows/arm64 | windows/amd64 (same host, emulated) | Cause |
|---|---|---|---|---|
| `confd` | TestInitConfigDefaultConfig | FAIL | FAIL | `config.go` uses `filepath.Join`, which yields `\etc\confd\conf.d`, while the test expects `/` |
| `resource/template` | TestTemplates | PASS | PASS | |
| `resource/template` | TestProcessTemplateResources | FAIL | FAIL | The test writes a Windows temp path into a TOML basic string; `\U` is parsed as a unicode escape |
| `util` | TestRecursiveFilesLookup | FAIL | FAIL | The test builds expected paths with `"/"`, while `filepath.Walk` returns `\` |
| `util` | TestIsConfigChangedTrue | PASS | PASS | |
| `util` | TestIsConfigChangedFalse | PASS | PASS | |

Pass/fail is identical between arm64 and amd64, so no failure is ARM64-specific.

Integration tests:
- **`env` backend**: `integration/env/test.sh` followed by `integration/expect/check.sh` passed under Git Bash with the ARM64 `confd.exe`. All 4 template diffs were clean.
- **`file` backend**: `integration/file/test.sh` followed by `integration/expect/check.sh` passed under Git Bash with the ARM64 `confd.exe`. All 4 template diffs were clean.
- **Path adjustment**: in a scratch copy of the scripts, `/tmp` dest paths were redirected to a Windows-visible folder.
- **Not executed**: consul, etcd, etcdv3, vault, vault-path, redis, zookeeper, dynamodb, ssm and rancher. Each requires a live backend server; see Limitations.

## Test Fixes Applied
None. No ARM64-specific test failures were found.

## Benchmark Results
- **Result file**: none. Benchmarks were not run, per the user's request, and the project defines no Go benchmarks.

## NEON Optimizations
- **Skipped**: `WOS_SKIP_OPTIMIZE=1` was set, so Phase 7 did not run. The project is also pure Go with no native C/C++ or SIMD hot paths. The Go compiler emits ARM64 code directly, so `arm_neon.h` intrinsics do not apply.

## ARM64 vs x64 Performance Comparison
No x64 reference supplied, so a differential comparison is not applicable.

## Architecture Verification
All built binaries were verified with `dumpbin /HEADERS` (`Hostarm64\arm64\dumpbin.exe`, MSVC 14.50.35717):

| Binary | Machine | Size |
|---|---|---|
| `bin\confd.exe` | AA64 machine (ARM64) | 37,893,120 bytes |
| `util.test.exe` (go test -c, scratch) | AA64 machine (ARM64) | n/a (not kept) |

## Arm AppReady Status
This section follows the [Arm AppReady for Windows on Arm](https://developer.arm.com/laptops-and-desktops/windows-app-ready) program (Assess → Build → Deploy → Optimize).

- **Target profile**: ARM64-native
- **AppReady stages reached**:
  - Assess ✓
  - Build ✓
  - Deploy ✓: release target and CI added
  - Optimize: n/a, pure Go
- **WoA Ecosystem Dashboard status**: all dependencies are pure-Go modules compiled from vendored source.

| Dependency | Version | Dashboard status | Citation |
|---|---|---|---|
| golang.org/x/sys | v0.15.0 | unknown (pure Go; `types_windows_arm64.go` present) | `vendor/golang.org/x/sys/windows` |
| aws/aws-sdk-go | v1.48.16 | unknown (pure Go) | go.mod |
| hashicorp/consul/api, vault/api | v1.26.1 / v1.10.0 | unknown (pure Go) | go.mod |
| go.etcd.io/etcd/client/v3 | v3.5.11 | unknown (pure Go) | go.mod |
| fsnotify, logrus, redigo, go-zookeeper, toml, yaml.v2, memkv | per go.mod | unknown (pure Go) | go.mod |

- **Emulation vs native classification**:

| Component | Classification | Notes |
|---|---|---|
| confd.exe | Native ARM64 | CGO-free Go build |
| Vendored Go modules | Native ARM64 | compiled from source |

- **Blockers requiring Microsoft App Assure**: none. The port completes without escalation.

## Limitations & Known Issues
- **Not executed, so no tag applies**: integration tests for the consul, etcd, etcdv3, vault, vault-path, redis, zookeeper, dynamodb, ssm and rancher backends.
  - Their scripts (`integration/<backend>/test.sh`) require running backend servers.
  - Upstream CI downloads `linux_amd64` builds of those servers (`.travis.yml`).
  - No such servers were installed on the test host, and the porting run did not download or start third-party server software.
  - These tests have not been tried on ARM64. Running them requires installing each backend locally, then running `bash integration/<backend>/test.sh && bash integration/expect/check.sh` with `bin\confd.exe` on PATH.
- The CI workflow `.github/workflows/windows-arm64.yml` has not run on GitHub yet, because no push was made. It was validated locally only: the same build and test commands succeed on a native ARM64 host.

Issues that are not caused by ARM64. They already exist on windows/amd64, and per the porting constraints they were left unfixed:
- TestInitConfigDefaultConfig, TestProcessTemplateResources and TestRecursiveFilesLookup fail on every Windows architecture because of path-separator and TOML-escaping issues; see Test Results.
- `go vet ./...` reports 4 pre-existing warnings on both arm64 and amd64:
  - unreachable code in `backends/etcd/client.go:268` and `backends/etcdv3/client.go:268`
  - copylocks in `resource/template/processor.go:75` and `resource/template/resource.go:81`
- `backends/zookeeper/client.go:134` loops on `filepath.Dir(dir) != "/"`, which never terminates on Windows. This affects any Windows build.

## Reverting / Coexistence
The x64 and other release builds are unchanged. To build for x64, switch back to `master` or set `GOARCH=amd64`.

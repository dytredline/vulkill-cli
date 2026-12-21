# VulKill CLI

VulKill CLI runs authorized source, web, API, infrastructure, and configuration security checks through the VulKill service. The [VulKill security catalog](https://vulkill.com/#kontrol-katalogu) describes 260+ controls across 12 areas. Each scan report identifies the controls actually completed, skipped, or failed for that target and mode; the catalog size is not a per-scan coverage claim.

The CLI also supports JSON and SARIF reports, Watchtower monitoring, and package supply chain checks. See `vulkill --help` and `vulkill capabilities` for the installed version's commands and current server capabilities. Check the release status below before using a scan as a CI gate.

## Current download: 1.2.2 limited preview

- [Download, setup, and verification guide](https://vulkill.com/cli/)
- [SHA-256 checksums](https://vulkill.com/downloads/cli/v1.2.2/SHA256SUMS.txt) and [Minisign signature](https://vulkill.com/downloads/cli/v1.2.2/SHA256SUMS.txt.minisig)
- macOS Intel and Apple Silicon binaries: Apple Developer ID signed and notarized.
- Linux AMD64 and ARM64 binaries, `.deb`, and `.rpm`: covered by the signed release inventory and SHA-256 checks.
- Windows 1.2.2: Microsoft Store package is a private draft; there is no direct Windows download.
- Homebrew 1.2.2: formula publication is pending. The existing public tap still points to an older version.

Install `minisign` with your system package manager before running the installer. Confirm it is available with `command -v minisign`; the installer stops if signature verification is unavailable.

Download and inspect the installer before running it:

```sh
curl -fsS https://vulkill.com/downloads/cli/v1.2.2/install.sh -o /tmp/vulkill-install.sh
sh /tmp/vulkill-install.sh --base-url https://vulkill.com/downloads/cli/v1.2.2
```

The installer checks the Minisign signature and binary SHA-256, then verifies Apple code signing on macOS. The offline `vulkill pre-commit run --all .` command checks eligible local files for secrets. Server source and infrastructure jobs can finish and produce reports, but the current CLI marks their assessment unverified and exits with code 1. You can read a completed job with `vulkill --no-snippets report show <scan-id>`; do not treat it as a passing CI gate or evidence that all 260+ catalog controls ran.

## Previous tagged release: 1.2.0

- [Release and signed files](https://github.com/dytredline/vulkill-cli/releases/tag/v1.2.0)
- Homebrew formula: `brew install dytredline/tap/vulkill` currently installs 1.2.0.
- macOS Intel and Apple Silicon binaries: Apple Developer ID signed and notarized.
- Linux AMD64 and ARM64 binaries, `.deb`, and `.rpm`: SHA-256 lists signed with Minisign.
- Windows 1.2.0.0: submitted for certification on the [Microsoft Store listing](https://apps.microsoft.com/detail/9N1SQM6MPTJG). The Store package is not yet a verified public 1.2 download.

**Known 1.2.0 limitation:** Do not use `--no-snippets` for a full source scan. In this version it replaces file contents with placeholders before upload, so source analysis cannot inspect the real code. The normal scan keeps the default sensitive-file exclusions. Check each report's completed, skipped, and failed controls before treating it as coverage evidence.

This repository currently publishes the tagged 1.2.0 release artifacts and verification material. The 1.2.2 preview downloads are on the official site; the CLI source is not published here.

# VulKill CLI

VulKill CLI runs authorized source, web, API, infrastructure, and configuration security checks through the VulKill service. The [VulKill security catalog](https://vulkill.com/#kontrol-katalogu) describes 260+ controls across 12 areas. Each scan report identifies the controls actually completed, skipped, or failed for that target and mode; the catalog size is not a per-scan coverage claim.

The CLI also supports JSON and SARIF reports, CI gates, Watchtower monitoring, and package supply chain checks. See `vulkill --help` and `vulkill capabilities` for the installed version's commands and current server capabilities.

## Version 1.2.0

- [Release and signed files](https://github.com/dytredline/vulkill-cli/releases/tag/v1.2.0)
- [Direct macOS and Linux downloads](https://vulkill-cli-downloads.dytredline.chatgpt.site/cli/v1.2.0/)
- Homebrew: `brew install dytredline/tap/vulkill`
- macOS Intel and Apple Silicon binaries: Apple Developer ID signed and notarized.
- Linux AMD64 and ARM64 binaries, `.deb`, and `.rpm`: SHA-256 lists signed with Minisign.
- Windows 1.2.0.0: submitted for certification on the [Microsoft Store listing](https://apps.microsoft.com/detail/9N1SQM6MPTJG). The Store package is not yet a verified public 1.2 download.

The signed `install.sh` needs a direct download URL until the main `vulkill.com` download path is updated:

```sh
sh install.sh --base-url https://vulkill-cli-downloads.dytredline.chatgpt.site/cli/v1.2.0
```

The installer checks the Minisign signature and binary SHA-256, then verifies Apple code signing on macOS. Download and inspect the script before running it. GitHub release asset URLs redirect and are not suitable as `--base-url`.

**Known 1.2.0 limitation:** Do not use `--no-snippets` for a full source scan. In this version it replaces file contents with placeholders before upload, so source analysis cannot inspect the real code. The normal scan keeps the default sensitive-file exclusions. Check each report's completed, skipped, and failed controls before treating it as coverage evidence.

This repository publishes release artifacts and verification material. The CLI source is not published here.

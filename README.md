# oxvault/scan-action

A GitHub Action that runs the [Oxvault MCP Security Scanner](https://github.com/oxvault/scanner) against your MCP server code and configurations. It downloads the pre-built `oxvault` binary directly from GitHub Releases — no Go toolchain required on the runner — executes `oxvault scan` with your chosen options, and optionally uploads SARIF results to the GitHub Security tab so findings appear as code scanning alerts on your repository.

---

## Permissions

To upload results to the GitHub Security tab, the job needs the `security-events: write` permission:

```yaml
permissions:
  contents: read
  security-events: write
```

If you only want to run the scan and fail the build on findings (without SARIF upload), `contents: read` is sufficient.

---

## Quick Start

```yaml
name: Security Scan

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  security-events: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: oxvault/scan-action@v1
        with:
          target: .
```

This scans the current repository, fails on any `critical` finding, and uploads a SARIF report to the Security tab.

---

## Full Example

```yaml
name: Security Scan

on:
  push:
    branches: [main]
  pull_request:
  schedule:
    # Run nightly at 02:00 UTC
    - cron: '0 2 * * *'

permissions:
  contents: read
  security-events: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: oxvault/scan-action@v1
        with:
          # Path to scan — a directory, file, or MCP server entry point
          target: ./my-mcp-server

          # Pin a specific oxvault release (default: latest)
          version: '0.1.0'

          # Fail the job when findings reach this severity or above
          # Choices: critical | high | warning | info
          fail-on: high

          # Output format — sarif is required for Security tab upload
          # Choices: sarif | json | terminal
          format: sarif

          # Upload SARIF to the GitHub Security tab (default: true)
          upload-sarif: 'true'

          # Optional: skip individual scan phases
          skip-manifest: 'false'
          skip-sast: 'false'
          skip-egress: 'false'
```

---

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `target` | Yes | — | Path to the MCP server or directory to scan. |
| `version` | No | `latest` | oxvault release version to install, e.g. `0.1.0`. Use `latest` to always fetch the newest release. |
| `fail-on` | No | `critical` | Minimum severity that causes a non-zero exit code. One of `critical`, `high`, `warning`, `info`. |
| `format` | No | `sarif` | Output format. One of `sarif`, `json`, `terminal`. SARIF upload requires `sarif`. |
| `upload-sarif` | No | `true` | Upload SARIF results to the GitHub Security tab. Requires `security-events: write`. |
| `skip-manifest` | No | `false` | Skip manifest and dependency scanning. |
| `skip-sast` | No | `false` | Skip static analysis (SAST). |
| `skip-egress` | No | `false` | Skip egress/network reachability checks. |

## Outputs

| Output | Description |
|---|---|
| `sarif-file` | Absolute path to the generated SARIF file. Only set when `format` is `sarif`. |

---

## Supported Platforms

The action downloads a pre-built binary and supports:

| OS | Architectures |
|---|---|
| Linux | `amd64`, `arm64` |
| macOS | `amd64`, `arm64` |
| Windows | `amd64`, `arm64` |

---

## How It Works

1. Resolves the requested `version` — queries the GitHub Releases API when `latest` is specified.
2. Detects the runner OS and architecture.
3. Downloads the matching `scanner_VERSION_OS_ARCH.tar.gz` archive from `https://github.com/oxvault/scanner/releases`.
4. Extracts the `oxvault` binary and adds it to `$PATH`.
5. Runs `oxvault scan <target>` with the provided inputs.
6. When `format: sarif` and `upload-sarif: true`, uploads the SARIF file using `github/codeql-action/upload-sarif@v3`. This step runs with `if: always()` so results are uploaded even when the scan exits non-zero due to findings.

---

## Links

- Scanner repository: [github.com/oxvault/scanner](https://github.com/oxvault/scanner)
- Releases: [github.com/oxvault/scanner/releases](https://github.com/oxvault/scanner/releases)
- Security findings documentation: [github.com/oxvault/scanner/blob/main/README.md](https://github.com/oxvault/scanner/blob/main/README.md)

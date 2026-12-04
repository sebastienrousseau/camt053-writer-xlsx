<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Getting support

Thanks for using `camt053-writer-xlsx`. Here's the fastest way to
get help, by need.

## Read first

- **[README.md](README.md)** — install, quick start, the four-sheet
  workbook layout.
- **[`examples/`](examples/)** — two runnable scripts exercised in CI.

## Questions & how-to

Open an [issue](https://github.com/sebastienrousseau/camt053-writer-xlsx/issues/new)
(this repository has no Discussions) with:

- Python version + OS
- `camt053-writer-xlsx` version + `camt053` version
- A minimal reproducer (CLI invocation or short Python snippet)
- The full error output

Cross-package questions (e.g. how does this writer interact with
camt053's REST API?) are also welcome as an
[issue on the core](https://github.com/sebastienrousseau/camt053/issues/new).

## Bugs

Open an [issue](https://github.com/sebastienrousseau/camt053-writer-xlsx/issues/new)
with:

- The same triage data as above
- A reproducer that constructs the failing `ParsedDocument`
  (sensitive values redacted as needed)
- Expected vs. actual behaviour

## Feature requests

Likely categories:

- **Custom sheet layouts** — currently out of scope; the four-sheet
  layout is stable by design for downstream tooling.
- **`.xls` (legacy binary)** — out of scope; openpyxl writes `.xlsx`
  only.
- **Encrypted workbooks** — out of scope; encrypt downstream with
  `msoffcrypto-tool`.

Anything else? Open an issue.

## Security

**Do not** open public issues for vulnerabilities. Follow the
private disclosure process in [SECURITY.md](SECURITY.md).

## Support tiers

This package is open source under Apache-2.0 OR MIT. There is no paid
support tier.

- **Community support** (issues and PRs): best effort.
- **Commercial support**: not available today. Contact
  `support@camt053.com` so the maintainer can gauge demand.

## The camt053 suite

This package is one of six, released together at one version:

- [`camt053`](https://github.com/sebastienrousseau/camt053): core
  library, CLI, REST API
- [`camt053-loader-mt940`](https://github.com/sebastienrousseau/camt053-loader-mt940):
  SWIFT MT940 loader
- [`camt053-loader-mt942`](https://github.com/sebastienrousseau/camt053-loader-mt942):
  SWIFT MT942 loader
- [`camt053-writer-xlsx`](https://github.com/sebastienrousseau/camt053-writer-xlsx):
  **Excel writer (this package)**
- [`camt053-mcp`](https://github.com/sebastienrousseau/camt053-mcp): MCP
  server (AI agents)
- [`camt053-lsp`](https://github.com/sebastienrousseau/camt053-lsp):
  Language Server (editors)

Issues spanning multiple packages can be filed against `camt053`
(the core); the maintainer will route them.

## Supported versions

See the supported-versions table in [SECURITY.md](SECURITY.md#supported-versions).
Requires Python 3.11+, `camt053 >= 0.0.26` and `openpyxl >= 3.1`.

## Contributing & maintaining

Pull requests are welcome; start with [CONTRIBUTING.md](CONTRIBUTING.md).
The project is looking for a second maintainer: if you review or contribute
regularly and want release authority, say so in an issue.

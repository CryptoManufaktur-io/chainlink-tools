# chainlink-tools

Utilities for operating Chainlink node stacks.

Currently this repository contains a single tool, `eaupdate.py`, which keeps the
Chainlink External Adapter (EA) images in a compose-style YAML file in sync with
an official `external-adapters-js` release.

## Table of contents

1. [What the tool does](#what-the-tool-does)
2. [What the tool does not do](#what-the-tool-does-not-do)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Usage](#usage)
6. [How services are classified](#how-services-are-classified)
7. [Example stack file](#example-stack-file)
8. [Sample output](#sample-output)
9. [JSON output](#json-output)
10. [Automation and exit codes](#automation-and-exit-codes)
11. [How it works](#how-it-works)
12. [Troubleshooting](#troubleshooting)
13. [Limitations](#limitations)
14. [Contributing](#contributing)
15. [License](#license)

## What the tool does

`eaupdate.py` compares the adapter images referenced in your stack file against
the adapter versions published in a specific
[`external-adapters-js`](https://github.com/smartcontractkit/external-adapters-js)
release and reports every service it can safely move forward.

For each service it:

1. Reads the `image:` value.
2. Normalises it to an adapter name plus tag, e.g.
   `public.ecr.aws/chainlink/adapters/coingecko-adapter:1.4.0` becomes
   `coingecko-adapter` and `1.4.0`.
3. Looks the adapter up in the `MASTERLIST.md` of the requested release.
4. Fetches the manifest of the candidate image from the public AWS ECR registry
   (`public.ecr.aws`) with [`skopeo`](https://github.com/containers/skopeo) to
   make sure the exact tag actually exists and is pullable.
5. Emits a report, and optionally rewrites the affected `image:` lines in place.

Only adapters whose candidate tag is present in the public registry are ever
written back, so a stack is never pointed at an image that cannot be pulled.

## What the tool does not do

- It does not touch non-adapter services (nginx, PostgreSQL, the Chainlink node
  itself, monitoring, ...).
- It does not change an adapter into a different adapter. `coingecko-adapter`
  can move from `1.4.0` to `1.5.0`, but never to `coinmarketcap-adapter`.
- It does not preserve a custom registry or namespace. Every rewritten image is
  rebuilt as `public.ecr.aws/chainlink/adapters/<adapter>:<version>`, because
  that is the only place the official adapter builds are published.
- It does not run `docker compose pull`, deploy anything, or restart services.
- It does not resolve YAML anchors and re-serialise the file. The original text
  is preserved and only the matched image strings are substituted, so comments,
  key order and anchor definitions survive untouched.

## Requirements

- Python 3.8 or newer.
- `skopeo` on `PATH`. It performs the registry lookups and handles the public
  ECR token handshake for you.
- Network access to `github.com`, `raw.githubusercontent.com` and
  `public.ecr.aws`.
- A compose-style YAML file with a top-level `services` mapping.

Install `skopeo` first:

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install -y skopeo

# RHEL / Fedora
sudo dnf install -y skopeo

# macOS
brew install skopeo
```

The script refuses to start when `skopeo` is missing and prints the commands
above.

## Installation

```bash
git clone https://github.com/CryptoManufaktur-io/chainlink-tools.git
cd chainlink-tools
pip install -r requirements.txt
```

Alternatively use a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```
./eaupdate.py <version> <yaml-file-to-update> [update-stack-file] [--json]
```

| Argument | Required | Meaning |
| --- | --- | --- |
| `version` | yes | Release tag of `external-adapters-js`, e.g. `v1.80.0`. The value `Latest` resolves the newest stable release automatically. |
| `yaml-file-to-update` | yes | The stack file to inspect. |
| `update-stack-file` | no | `True` writes the changes, `False` only reports, `Confirm` asks interactively. Defaults to `Confirm`. |
| `--json` | no | Emits a machine-readable report on stdout (see [JSON output](#json-output)). May appear anywhere on the command line. |
| `-h`, `--help` | no | Prints usage and exits with status 0. |

When `--json` is used, all human-readable progress and status text moves to
stderr, so stdout is only the JSON document and stays safe to pipe.

Dry run against the latest release:

```bash
./eaupdate.py Latest ./ea-stack.yml False
```

Review, then apply a specific release without prompting:

```bash
./eaupdate.py v1.80.0 ./ea-stack.yml True
```

Interactive confirmation, which is what you want when running it by hand:

```bash
./eaupdate.py Latest ./ea-stack.yml
```

If nothing needs to change, the tool reports that and the file is not touched.
When there is nothing to update, no confirmation prompt appears either.

## How services are classified

Every service in the file ends up in exactly one of three buckets.

| Bucket | Condition | Written? |
| --- | --- | --- |
| **Update** | The image is an adapter present in `MASTERLIST.md`, a newer version exists, and that version is available in public ECR. | Yes, if `update-stack-file` is `True` or confirmed. |
| **Skipped** | The adapter is known and a newer version exists, but the exact tag is not published in public ECR yet. | No. |
| **Up to date** | The service has no `image:`, the image has no tag, the image is not an adapter from `MASTERLIST.md`, or the adapter already runs the published version. | No. |

Retained services carry a reason in the JSON report (`no-image-field`,
`invalid-image`, `not-an-adapter`, `up-to-date`) so a large "up to date" bucket
is easy to explain.

The skipped bucket is the interesting one: Chainlink bumps adapter versions in
`MASTERLIST.md` before (or without) publishing the matching image. Updating to
a non-existent tag would break the next `docker compose pull`, so those
services are held back and reported instead.

Adapters are matched on the **last path segment** of the image only, so
`public.ecr.aws/chainlink/adapters/coingecko-adapter:1.4.0`,
`chainlink/adapters/coingecko-adapter:1.4.0` and `coingecko-adapter:1.4.0` are
all treated as the same adapter.

## Example stack file

```yaml
version: "3.9"

x-logging: &logging
  logging:
    driver: json-file
    options:
      max-size: 20m
      max-file: "3"

services:
  coingecko:
    image: public.ecr.aws/chainlink/adapters/coingecko-adapter:1.4.0
    <<: *logging

  coinmarketcap:
    image: public.ecr.aws/chainlink/adapters/coinmarketcap-adapter:1.2.0
    <<: *logging

  postgres:
    image: postgres:15.5
    <<: *logging
```

With the file above, `coingecko` and `coinmarketcap` may be updated while
`postgres` is always retained.

## Sample output

```
Checking 3 services from 'ea-stack.yml'
[3/3] 100.0% postgres

UPDATE — 2 services
  SERVICE        ADAPTER                 CURRENT     NEW
  ───────────────────────────────────────────────────────────
  coingecko      coingecko-adapter       1.4.0    →  1.5.0
  coinmarketcap  coinmarketcap-adapter   1.2.0    →  1.3.0

UP TO DATE — 1 service
  postgres

3 services   2 update   0 skip   1 up to date   4.2s
```

Colours are used only on a TTY and are disabled when `NO_COLOR` is set or
`TERM=dumb`. Progress is a live two-line bar on a terminal and one plain line
per service when piped, so log files stay readable.

## JSON output

`--json` prints this document on stdout (keys sorted, indent 2) once the run
completes:

```json
{
  "release": "v1.80.0",
  "yaml_file": "ea-stack.yml",
  "written": false,
  "summary": {
    "services": 3,
    "update": 2,
    "skip": 0,
    "retain": 1,
    "elapsed_seconds": 4.2
  },
  "update": {
    "coingecko": {
      "adapter": "coingecko-adapter",
      "current": "1.4.0",
      "new": "1.5.0",
      "new_image": "public.ecr.aws/chainlink/adapters/coingecko-adapter:1.5.0"
    }
  },
  "skip": {
    "coinmarketcap": {
      "adapter": "coinmarketcap-adapter",
      "current": "1.2.0",
      "new": "1.3.0",
      "expected_ecr_image": "public.ecr.aws/chainlink/adapters/coinmarketcap-adapter:1.3.0"
    }
  },
  "retain": {
    "postgres": {
      "adapter": null,
      "current": null,
      "reason": "not-an-adapter"
    }
  },
  "replace_strings": {
    "public.ecr.aws/chainlink/adapters/coingecko-adapter:1.4.0": "public.ecr.aws/chainlink/adapters/coingecko-adapter:1.5.0"
  }
}
```

Practical queries:

```bash
# Only the services that can be updated
./eaupdate.py v1.80.0 ea-stack.yml False --json | jq -r '.update | keys[]'

# Did anything actually change on disk?
./eaupdate.py v1.80.0 ea-stack.yml True --json | jq '.written'

# Fail a pipeline when something is behind
test "$(./eaupdate.py Latest ea-stack.yml False --json | jq '.summary.update')" -eq 0
```

## Automation and exit codes

| Exit code | Meaning |
| --- | --- |
| `0` | Run completed. Nothing to update, updates reported, or updates written. |
| `1` | Bad arguments, missing `skopeo`, unreadable/invalid YAML, or a failed release/`MASTERLIST.md` fetch. |

A run that reports updates still exits `0`, so gate on the JSON summary (as
shown above) when you need the update itself to fail the job. Use `False` for
report-only jobs and `True` when the job should commit the result.

Example cron / CI step:

```bash
./eaupdate.py Latest /srv/stacks/ea-stack.yml True --json > /var/log/eaupdate.json
```

Unexpected registry responses (rate limiting, TLS problems) are printed as
warnings and the affected services are skipped rather than written, so a flaky
network degrades to "less updated", never to "updated to a broken tag".

## How it works

1. `Latest` is turned into a concrete tag by scraping the "Latest" label on the
   release page. Otherwise the tag you passed is used as is.
2. `MASTERLIST.md` for that tag is downloaded from `raw.githubusercontent.com`
   and parsed into `adapter-name -> version`.
3. `skopeo inspect --raw docker://public.ecr.aws/chainlink/adapters/<adapter>:<version>`
   checks the candidate tag. `skopeo` exits non-zero for both "missing" and
   "broken", so stderr is matched against known not-found markers to tell the
   two apart. Only success counts as "published".
4. Matches are collected as plain `old-image -> new-image` pairs and applied
   with a literal string replacement over the raw file text.

## Troubleshooting

**`'skopeo' was not found in PATH`** — install it (see
[Requirements](#requirements)). The script does not fall back to the registry
HTTP API because public ECR needs a token handshake that `skopeo` already
implements.

**Everything is skipped** — the release lists newer versions than the registry
serves. That is expected right after a release and resolves itself once the
images are published. Confirm by hand with
`skopeo inspect docker://public.ecr.aws/chainlink/adapters/<adapter>:<version>`.

**`Unable to find the expected Markdown table`** — Chainlink changed the layout
of `MASTERLIST.md` or the tag has no such file. Try another release tag; if it
reproduces across tags, the parser needs updating.

**`does not contain a mapping at the top level`** — the file is empty, has a
syntax error, or is a bare list. Validate it with `docker compose config -q`.

**No prompt appears** — a `Confirm` run with no stdin keeps the file unchanged
by design. Use `True` in that case.

## Limitations

- Release discovery and version data depend on GitHub HTML and `MASTERLIST.md`
  staying in roughly their current shape. Both are unofficial interfaces.
- Only `public.ecr.aws/chainlink/adapters/...` is checked. Other mirrors, private
  registries or self-built adapters are seen as "not an adapter" and retained.
- Every service is checked sequentially; a large stack takes a few seconds per
  skipped adapter.
- The file is rewritten from its raw text, so a service whose `image:` value is
  a substring of another service's value gets both occurrences replaced. This is
  harmless because the replacement is identical.
- No lock file or version pinning: re-running with the same release yields the
  same result only while that release is unchanged.

## Contributing

Bug reports and pull requests are welcome. Please keep the code dependency-light
(`requests`, `beautifulsoup4`, `PyYAML`, `skopeo`) and run
`python3 -m py_compile eaupdate.py` plus a dry run against a scratch stack
before opening a PR.

## License

Apache License 2.0, see [LICENSE](LICENSE).

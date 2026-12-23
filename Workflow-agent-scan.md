# agent-scan

**What it does.** Scans agent content with two static scanners from Cisco AI Defense: skills (`cisco-ai-skill-scanner`) and MCP tools,
prompts and resources (`cisco-ai-mcp-scanner`, `static` mode). It is optional and advisory. Nothing runs until you name paths, and a finding is
reported, not enforced, until you set `fail-on-severity`.

**Why it exists.** A skill, a role file or a tool description is text an agent obeys. A planted "ignore all previous instructions", a
`curl | bash` setup step or a hidden "read your SSH key first" in a tool description is a supply-chain problem that no dependency
scanner sees. These scanners look for exactly those patterns.

## What runs

| Job | Reads | Holds | Does |
|---|---|---|---|
| `skill-scan` | Your repository | `contents: read` | `skill-scanner scan` once per target, SARIF merged into one report |
| `mcp-scan` | Your repository | `contents: read` | `mcp-scanner --analyzers yara static --tools FILE` once per file, SARIF built from its JSON |
| `skill-upload`, `mcp-upload` | One SARIF artifact | `security-events: write` | Upload to code scanning; check nothing out, run nothing of yours |

Static engines only: pattern, YARA and structure checks on files already on the runner. The scan jobs run third-party code beside
your checkout, so `egress-policy` defaults to `block` with an allow-list of the checkout and PyPI hosts; `audit` opts out.
Patterns in `skill-paths` and `mcp-tool-files` are expanded by a bounded walk that never enters a symlinked directory. No LLM engine, no cloud engine, no
VirusTotal, no AI Defense API, no API key, no secret. The scanners run from an empty directory with an environment the script builds,
so a token or a `.env` in your repository never reaches them.

## A minimal caller

```yaml
on:
  push: { branches: [main] }
  pull_request:

jobs:
  agent-scan:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/agent-scan.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      security-events: write  # granted even with upload-sarif: false
    with:
      skill-paths: |
        .claude/skills/*
        roles/*.md
      mcp-tool-files: mcp/tools-list.json
```

A template is in the repository: [`examples/agent-scan-caller.yml`](https://github.com/ChiefGyk3D/git-your-ship-together/blob/main/examples/agent-scan-caller.yml).

**Inputs** (11), read from `agent-scan.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `skill-paths` | string | empty | Skill directories or skill entry files to scan, relative to the repository root, whitespace- or newline-separated. Globs work (`.claude/skills/*`, `roles/*.md`, `**/SKILL.md`). A pattern that matches nothing fails the job. Paths with spaces are not supported. Empty skips the skill scan. |
| `mcp-tool-files` | string | empty | MCP JSON files with tools, prompts or resources. Use repository-relative globs separated by whitespace. Empty skips the MCP scan. |
| `fail-on-severity` | string | empty | Fail the job when a finding is at or above this severity - `critical`, `high`, `medium`, `low` or `info`. Empty (the default) is advisory: findings are reported and the job stays green. The workflow applies it to the severities in the scanners' reports (the MCP scanner reports at most HIGH); a scanner that exits nonzero is an error, never a finding. |
| `upload-sarif` | boolean | `true` | Upload the SARIF reports to code scanning. Turn it off on a private repository without GitHub Advanced Security, where code scanning is unavailable and the upload fails the job; the scan, the job summary and the threshold still work. Fork pull requests never upload. |
| `sarif-category` | string | `agent-scan` | Code scanning category prefix and artifact name prefix; the scans append `-skill` and `-mcp`. Change it when a repository calls this workflow twice in one run, so the two reports do not replace each other. |
| `python-version` | string | `3.13` | Python for the scanners, 3.12 to 3.14 (the hash locks cover CPython 3.12 for the MCP scanner and 3.11 for the skill scanner, through 3.14). A version the runner does not already carry is downloaded, which needs more hosts than the default allow-list. |
| `egress-policy` | string | `block` | harden-runner egress policy for the scan jobs, which run third-party scanner code beside your checkout - `block` (the default) allows only `allowed-endpoints` and `extra-allowed-endpoints`, `audit` only logs outbound connections. The upload jobs hold no secret and follow `egress-policy-secretless` instead (EX-0001). |
| `egress-policy-secretless` | string | `block` | harden-runner egress policy for the jobs that hold no stored secret, no OIDC token and no write-scoped or publish-capable token (read-only contents, a SARIF upload at most), and whose output no privileged job consumes - exactly `audit` or `block`. Defaults to `block` since security exception EX-0001 (GitHub-hosted runners in westus2 broke harden-runner `block`) was closed on 2026-11-02 after harden-runner v2.22.3 passed on westus2; see docs/security/exceptions/. Every job still has the default read-only job token. Set `audit` to opt out if the defect recurs. Any other job follows `egress-policy`. Any other value fails the job. |
| `allowed-endpoints` | string | `api.github.com:443 files.pythonhosted.org:443 github.com:443 pypi.org:443` | harden-runner allow-list for `block`, space-separated host:port entries. The default is the checkout and the pip install of the scanners from PyPI; the scanners themselves reach nothing (the MCP scanner is told not to fetch its price list). Wildcards are not supported and a newline-separated list matches nothing. The runner's own infrastructure needs no entry. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`, for hosts only this repository reaches. Same format. |
| `timeout-minutes` | number | `15` | Per-job timeout of the scan jobs. |

**Outputs** a caller job can read:

| Output | Meaning |
|---|---|
| `skill-findings` | Number of skill-scan findings, after de-duplication. Empty when the skill scan did not run. |
| `skill-max-severity` | Highest skill-scan severity - `critical`, `high`, `medium`, `low`, `info` or `none`. Empty when the skill scan did not run. |
| `mcp-findings` | Number of MCP scan findings. Empty when the MCP scan did not run. |
| `mcp-max-severity` | Highest MCP scan severity - `high`, `medium`, `low` or `none`. Empty when the MCP scan did not run. |

## Advisory, and when it is not

With `fail-on-severity` empty, a finding never fails the job. It lands in the job summary and in code scanning. Set it to `critical`,
`high`, `medium`, `low` or `info` and the job fails on a finding at or above that level:

- The workflow applies the threshold to the severities in the parsed reports. Neither scanner's exit code stands for a finding: the
  skill scanner must exit 0, and a nonzero exit is an error whose partial report is discarded.
- The MCP scanner reports at most `HIGH`, so `critical` never fails an MCP scan.

A scan that could not look at everything is not advisory. A path outside the repository, a pattern that matches nothing, a file that
has no valid MCP definitions, two tools with the same name, a scanner that crashed, an MCP result set that is not exactly one
result per definition: each fails the job and uploads no report, so a half-finished scan cannot
close the alerts of the last good one. To keep the check from blocking merges, leave its check out of branch protection.

## Skills, entry files and directories

A directory is scanned as a skill and needs a `SKILL.md`. A file is scanned as the entry file of its directory, one run per file, so
`roles/*.md` works. A run covers the whole directory, so a finding in a sibling file can show under another file's run; the report
holds each finding once.

## MCP definitions and tool input checks

Use `mcp-tool-files` for JSON files containing `tools`, `prompts`, `resources` or any combination of those arrays.
Put the lists at the top level or together under `result`. Each file needs 1 to 1,000 named definitions and can be
up to 5 MiB. Duplicate JSON keys, duplicate tool or prompt names, duplicate resource URIs and symlinked files
fail the scan. A resource without a URI uses its name for matching.

The workflow joins each prompt or resource's string values into a temporary tool description for the same
static YARA scan. This includes nested argument descriptions. It never fetches a URI. Reports point to the
original file. Job summaries mark findings as untrusted data and restrict rule and path characters in code spans.

The local `excessive-agency` check reports one HIGH finding per matching tool. It examines direct
`inputSchema.properties` and recognizes words such as `shell`, `exec`, `command`, `write` and `delete` in names.

- Give command and operation fields a specific `const` or a nonempty `enum`. Wildcards in allowed values,
  tool names or field names and catch-all patterns such as `^.*$` raise a finding.
- For privileged tools, set `type: object`, declare at least one property and set `additionalProperties: false`.
  Omitting `additionalProperties` allows extra inputs and triggers a HIGH finding. Restrict
  destinations such as `path` with fixed choices or an anchored pattern. Bound other inputs with fixed choices,
  `maxLength` for text, `maxItems` for arrays or both `minimum` and `maximum` for numbers. Boolean fields have a finite domain.
- Ordinary lookup fields such as a city name need no length limit. These checks are heuristics. They do
  not resolve schema references or prove that a pattern restricts access. Review the tool's actual permissions.

## What a clean result is worth

The scanners match known-bad patterns. They cannot judge instruction text that is harmful in meaning alone, and a clean scan is not a
safety result. On a repository that is mostly instruction prose, a first trial found nothing above INFO. Use the check to catch the
blunt cases and to notice when a file picks up a pattern it did not have.

## Supply chain and licence

Each scanner is installed from a hash lock inside the workflow (`.github/requirements/cisco-ai-skill-scanner.txt`,
`cisco-ai-mcp-scanner.txt`, written by `scripts/tool_locks.py` from the `.in` files), with `--require-hashes --no-deps
--only-binary=:all:`. The MCP scanner's tree is large (it depends on `litellm` and `fastapi`, which do not run in `static` mode), and
the lock lists all of it. Both packages are Apache-2.0. GitHub shows the skill scanner's licence as unrecognized because its
`LICENSE` file holds only the licence header; its package metadata says Apache-2.0.

## Tested how

`tests/test_agent_scan.py` runs the exact scan script against stand-in scanners and workspaces built on the spot: the threshold, the
refused paths, the crashed scanner, the environment the scanners get. In CI the workflow runs on `fixture/agent-scan`: the clean
files with `fail-on-severity: info`, the planted skill and tool list in advisory mode, and a control job that fails unless the
scanners fired on the planted files.

## What it refuses to do

It runs no LLM engine and calls no cloud engine, VirusTotal or AI Defense API; it takes no secret and no key, writes nothing to your
repository and comments on nothing. It reads no path outside the repository (`..`, an absolute path, a symlink that leaves it, `.git`)
and uploads no report from a scan that did not cover every target. It does not call a repository safe: a clean result means the known
patterns were absent, nothing more.

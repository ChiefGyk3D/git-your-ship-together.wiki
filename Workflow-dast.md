# dast

**What it does.** `security.yml` reads code; `dast.yml` is the check that talks to a running service. It starts the service your
repository serves (a dashboard, an API, a docs server) on loopback, runs an OWASP ZAP baseline scan against it (a spider plus ZAP's
passive rules, no attack traffic), and fails the job when a finding reaches `fail-on`. Findings go to the Security tab under
category `zap`; the HTML, Markdown, JSON and SARIF reports are an artifact. A repository with no service has nothing to call it for.

**Why it exists.** The stack had SAST, secrets, dependency, container and workflow scanning and nothing that looked at a service
the way a client sees it: missing security headers, cookies without flags, a server banner. Part of issue #97.

## Jobs and trust boundaries

| Job | Holds | Notes |
|---|---|---|
| `scan` | `contents: read` | Runs *your* install and start commands and the ZAP image, like a test job. No token reaches the container |
| `upload` | `security-events: write` | Checks nothing out and runs no shell. Skipped on a pull request from a fork, and with `upload-sarif: false` |

- **Loopback only.** A `target-url` that is not `127.0.0.1`, `localhost` or `[::1]` is refused before anything starts, so a typo
  cannot aim a scanner at someone else.
- **The image, not an action.** `zaproxy/action-baseline` uses the moving tag `stable`, files issues with the job's token and has
  no SARIF. The workflow runs the same image pinned by digest, with `-silent` so ZAP reaches nothing of its own: under `block` the
  allow-list is the image pull and GitHub. No action joins the allow-list for it.
- **`fail-on` is a risk level.** A page with no security headers is Medium, so the default `high` does not catch it; use `medium`
  for that. Accept a finding in `.zap/rules.tsv` (`IGNORE` plus a reason), never by raising the threshold.

Proving it can fail is part of the workflow's tests: `fixture/dast/server.py` serves one page with its security headers (must
pass) and, with `--insecure`, without them (must fail at `medium`, pass at `high`). `tests/test_dast.py` runs the job's steps
against canned reports, and this repository's `dast-live` CI job runs them against the real image.

## A minimal caller

```yaml
jobs:
  dast:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/dast.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      security-events: write   # the SARIF upload; omit with upload-sarif: false
    with:
      install-command: pip install .
      start-command: myapp serve --port 8080
      target-url: http://127.0.0.1:8080
      fail-on: medium
```

**Inputs** (15), read from `dast.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `start-command` | string | required | Shell command that starts the service under test. It may block (it is run in the background by the workflow) or start the service itself and return. It runs after `install-command`, in the repository root, and must serve on `target-url`. (required) |
| `target-url` | string | `http://127.0.0.1:8080` | Base URL of the service. Must be loopback (127.0.0.1, localhost or [::1]); any other host is refused. |
| `ready-path` | string | `/` | Path requested until the service answers 2xx or 3xx, before the scan starts. A service that never answers within `ready-timeout-seconds` fails the job. |
| `ready-timeout-seconds` | number | `60` | How long to wait for `ready-path` to answer. |
| `rules-file` | string | empty | Optional ZAP baseline rules file (tab-separated `<rule id> IGNORE\|INFO\|WARN\|FAIL <comment>`, usually `.zap/rules.tsv`) for findings the repository accepts. An IGNOREd rule is dropped from the report and the SARIF; a rule set to FAIL fails the job whatever `fail-on` says. Empty uses ZAP's defaults. |
| `fail-on` | string | `high` | Lowest risk that fails the job - `high`, `medium`, `low`, `informational` or `none` (report only). A page with no security headers is Medium (no CSP, no anti-clickjacking header), so `high` does not catch it; set `medium` to catch it. |
| `spider-minutes` | number | `1` | Longest the spider runs (zap-baseline.py -m). It stops sooner when it has followed every link. |
| `python-version` | string | empty | Python to set up before `install-command`. Empty skips the step, for a service that needs none. |
| `install-command` | string | empty | Shell command that installs the service under test (and anything it needs), run before `start-command`. Empty skips it. |
| `upload-sarif` | boolean | `true` | Upload the findings to the Security tab under category `zap`. Needs the caller to grant the `security-events` write permission, and code scanning to be available (a private repository needs GitHub Advanced Security). Never on a pull request from a fork, whose token cannot write. |
| `artifact-name` | string | `zap-reports` | Name of the artifact holding the HTML, Markdown, JSON and SARIF reports. Artifact names are unique per run, so a caller that runs this workflow twice in one workflow run names them apart. |
| `egress-policy` | string | `audit` | harden-runner egress policy - `audit` logs outbound connections, `block` allows only `allowed-endpoints` and `extra-allowed-endpoints`. |
| `allowed-endpoints` | string | `api.github.com:443 ghcr.io:443 github.com:443 pkg-containers.githubusercontent.com:443` | harden-runner allow-list for `block`, space-separated host:port entries. The default is the ZAP image pull (GHCR) and GitHub; ZAP itself reaches nothing. A host the service or its install command reaches goes in `extra-allowed-endpoints`. Wildcards are not supported and a newline-separated list matches nothing. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`, for hosts only this repository reaches, such as the package index its install command uses. Same format. |
| `timeout-minutes` | number | `20` | Timeout of the scan job, which covers the install, the service start and the scan. |

## What it refuses to do

It never scans a host that is not loopback, never gives the container a token, never lets the upload job run your code, and never
passes a finding by raising the threshold.

# dast

**What it does.** `security.yml` reads code; `dast.yml` is the check that talks to a running service. It starts the service your
repository serves (a dashboard, an API, a docs server) on loopback and runs one of [OWASP ZAP](https://www.zaproxy.org/)'s three
packaged scans against it, chosen by `scan-type`, failing the job when a finding reaches `fail-on`. Findings go to the Security
tab under category `zap` (or `sarif-category`), tagged with the scan type; the HTML, Markdown, JSON and SARIF reports are an
artifact. A repository with no service has nothing to call it for.

| `scan-type` | What ZAP does | What it finds | What it cannot find |
|---|---|---|---|
| `baseline` (default) | Spiders the service and runs the passive rules over every response. No attack traffic | Missing or weak security headers, cookies without flags, server banners, information leaking in responses | Anything the server does with its input |
| `full` | The baseline, then ZAP's active rules against every URL and parameter the spider found | Reflected and persistent cross-site scripting, SQL and command injection, path traversal, remote file inclusion and the rest of the active rules, plus everything the baseline finds | Operations no link reaches; anything behind a login |
| `api` | Imports `api-definition` (OpenAPI, SOAP or GraphQL), sends every operation with the parameters it declares, runs the active rules of the API-Minimal policy and alerts on unexpected status codes and content types | The same classes of hole in an API, including operations no page links to, since the definition is the map | Operations the definition leaves out |

**Why it exists.** The stack had SAST, secrets, dependency, container and workflow scanning and nothing that looked at a service
the way a client sees it: missing security headers, cookies without flags, a server banner. That was the baseline, part of
issue #97. The full and api scans came next because the baseline, by design, cannot see the holes that matter most: a page that
reflects its query unescaped has perfect headers and passes it. Static analysis finds some of those; the active scan finds them
by doing what an attacker does, against the running code, and is the one check here with no static substitute.

Start with `baseline` and get it to pass at `medium`; its findings are the ones a reverse proxy fixes in an afternoon. Then switch
to `full`, with `active-scan-minutes` and `timeout-minutes` set together. Give an API its own call with `scan-type: api`, a
second `artifact-name` and a second `sarif-category`, so the two uploads do not close each other's alerts.

## Jobs and trust boundaries

| Job | Holds | Notes |
|---|---|---|
| `scan` | `contents: read` | Runs *your* install and start commands and the ZAP image, like a test job. No token reaches the container |
| `upload` | `security-events: write` | Checks nothing out and runs no shell. Skipped on a pull request from a fork, and with `upload-sarif: false` |

- **Loopback only, and the active scans are why.** The `full` and `api` scans send attack payloads. A `target-url` or an
  `api-definition` URL that is not `127.0.0.1`, `localhost` or `[::1]` is refused before anything starts, so a typo cannot aim an
  attack at someone else. For `openapi` the definition's `servers` are overridden with `target-url`, so a definition that names
  production still scans the loopback service; `soap` and `graphql` take the definition's own addresses, which must be loopback.
- **The image, not an action.** `zaproxy/action-baseline`, `action-full-scan` and `action-api-scan` use the moving tag `stable`,
  file issues with the job's token and have no SARIF. The workflow runs the same image pinned by digest, with `-silent` so ZAP
  reaches nothing of its own: under `block` the allow-list is the image pull and GitHub. No action joins the allow-list for it.
- **`fail-on` is a risk level.** A page with no security headers is Medium, so the default `high` does not catch it; use `medium`
  for that. A reflected cross-site scripting hole is High, so the default catches it in a `full` or `api` scan. Accept a finding
  in `.zap/rules.tsv` (`IGNORE` plus a reason), never by raising the threshold.
- **A bounded active scan.** `active-scan-minutes` is ZAP's own maximum scan duration; `0` is no limit. A large service with
  many parameters can keep the active rules busy for a long time, so set it, and raise `timeout-minutes` to match.

Proving it can fail is part of the workflow's tests, one proof per scan type. `fixture/dast/server.py` serves a page with its
security headers (the baseline must pass), without them (`--insecure`: the baseline must fail at `medium`, pass at `high`), and
with a `/search` that echoes its query unescaped (`--vulnerable`: the baseline must pass, because nothing in the headers is
wrong, and the full scan must fail at `high` naming the cross-site scripting). It also serves a small JSON API with an OpenAPI
definition whose server is a host that does not exist, so the api scan can only find anything if the workflow redirected it to
loopback. `tests/test_dast.py` runs the job's steps against canned reports and against a fake `docker` that records which ZAP
script and flags each `scan-type` produces, and this repository's `dast-live` CI job runs all of it against the real image.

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
      scan-type: full          # baseline (default), full or api
      fail-on: medium
```

And for the API the same service exposes:

```yaml
  dast-api:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/dast.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      security-events: write
    with:
      install-command: pip install .
      start-command: myapp serve --port 8080
      target-url: http://127.0.0.1:8080
      scan-type: api
      api-definition: openapi/myapp.yaml   # or http://127.0.0.1:8080/openapi.json
      fail-on: medium
      artifact-name: zap-api-reports
      sarif-category: zap-api
```

**Inputs** (21), read from `dast.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `start-command` | string | required | Shell command that starts the service under test. It may block (it is run in the background by the workflow) or start the service itself and return. It runs after `install-command`, in the repository root, and must serve on `target-url`. (required) |
| `target-url` | string | `http://127.0.0.1:8080` | Base URL of the service. Must be loopback (127.0.0.1, localhost or [::1]); any other host is refused. |
| `ready-path` | string | `/` | Path requested until the service answers 2xx or 3xx, before the scan starts. A service that never answers within `ready-timeout-seconds` fails the job. |
| `ready-timeout-seconds` | number | `60` | How long to wait for `ready-path` to answer. |
| `rules-file` | string | empty | Optional ZAP baseline rules file (tab-separated `<rule id> IGNORE\|INFO\|WARN\|FAIL <comment>`, usually `.zap/rules.tsv`) for findings the repository accepts. An IGNOREd rule is dropped from the report and the SARIF; a rule set to FAIL fails the job whatever `fail-on` says. Empty uses ZAP's defaults. |
| `fail-on` | string | `high` | Lowest risk that fails the job - `high`, `medium`, `low`, `informational` or `none` (report only). A page with no security headers is Medium (no CSP, no anti-clickjacking header), so `high` does not catch it; set `medium` to catch it. |
| `scan-type` | string | `baseline` | Which ZAP scan runs - `baseline` (spider and passive rules, no attack traffic), `full` (baseline plus ZAP's active rules against everything the spider found) or `api` (active rules against the operations of `api-definition`; no spider). The full and api scans send attack traffic, which is why the target must be loopback. |
| `spider-minutes` | number | `1` | Longest the spider runs (-m, for `baseline` and `full`). It stops sooner when it has followed every link. Not used by `api`, which has no spider. |
| `ajax-spider` | boolean | `false` | Also run ZAP's AJAX spider (a headless browser that clicks through the page) after the traditional one, for `baseline` and `full`. A page whose links are built by JavaScript needs it; a server-rendered one does not. Slower, and not used by `api`. |
| `active-scan-minutes` | number | `0` | Longest the active scan runs (ZAP's `scanner.maxScanDurationInMins`), for `full` and `api`. `0` is no limit, which on a large service can outlast `timeout-minutes`; set both together. |
| `api-definition` | string | empty | For `scan-type` `api` only. For `openapi` and `soap`, the definition - a file in the repository (`openapi/spec.yaml`) or a loopback URL the service serves it at (`http://127.0.0.1:8080/openapi.json`). For `graphql`, the loopback URL of the endpoint, which must answer introspection. The scan refuses anything else and refuses this input with any other `scan-type`. |
| `api-format` | string | `openapi` | Format of `api-definition` - `openapi`, `soap` or `graphql`. For `openapi` the definition's `servers` are overridden with `target-url`, so a definition that names the production host still scans the loopback service; `soap` and `graphql` take the definition's own addresses, which must be loopback too. |
| `python-version` | string | empty | Python to set up before `install-command`. Empty skips the step, for a service that needs none. |
| `install-command` | string | empty | Shell command that installs the service under test (and anything it needs), run before `start-command`. Empty skips it. |
| `upload-sarif` | boolean | `true` | Upload the findings to the Security tab under `sarif-category`. Needs the caller to grant the `security-events` write permission, and code scanning to be available (a private repository needs GitHub Advanced Security). Never on a pull request from a fork, whose token cannot write. |
| `sarif-category` | string | `zap` | Code scanning category of the upload. Alerts from an earlier upload under the same category that the new one lacks are closed, so two scans in one repository (a `full` of the pages and an `api` of the API) need two categories, or each run closes the other's alerts. |
| `artifact-name` | string | `zap-reports` | Name of the artifact holding the HTML, Markdown, JSON and SARIF reports. Artifact names are unique per run, so a caller that runs this workflow twice in one workflow run names them apart. |
| `egress-policy` | string | `audit` | harden-runner egress policy - `audit` logs outbound connections, `block` allows only `allowed-endpoints` and `extra-allowed-endpoints`. |
| `allowed-endpoints` | string | `api.github.com:443 ghcr.io:443 github.com:443 pkg-containers.githubusercontent.com:443` | harden-runner allow-list for `block`, space-separated host:port entries. The default is the ZAP image pull (GHCR) and GitHub; ZAP itself reaches nothing. A host the service or its install command reaches goes in `extra-allowed-endpoints`. Wildcards are not supported and a newline-separated list matches nothing. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`, for hosts only this repository reaches, such as the package index its install command uses. Same format. |
| `timeout-minutes` | number | `20` | Timeout of the scan job, which covers the install, the service start and the scan. |

## What it refuses to do

It never scans a host that is not loopback, never gives the container a token, never lets the upload job run your code, never
reads `api-definition` for a scan type that would not use it (a silent no-op is how a check stops checking), and never passes a
finding by raising the threshold.

# repin

**What it does.** On a schedule, looks at your repository's pins of this repository's reusable workflows and, when they are
behind the latest release, opens ONE pull request that moves them all. The pull request changes the pin SHA and the `# vX.Y.Z`
comment and nothing else, links the release and the changelog, and is never merged by the job. It runs
[`scripts/repin.sh`](Script-repin), inlined byte for byte.

**Why it exists.** A release reaches a caller only when the caller re-pins, and the maintainer's rule is that a GYST bump moves
every caller. On 2026-11-07 one caller was two releases behind. The re-pin is mechanical, so a schedule does it and a human
reads the changelog and merges.

**Inputs** (10), read from `repin.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `client-id` | string | empty | The Client ID of the GitHub App that opens the pull request, from the App's settings page. An identifier, not a secret. Empty makes the run report only. |
| `dry-run` | boolean | `false` | Report where each pin stands and what would change, and open nothing, even with the App configured. |
| `egress-policy` | string | `block` | harden-runner egress policy - `audit` logs outbound connections, `block` allows only `allowed-endpoints`. |
| `allowed-endpoints` | string | `api.doppler.com:443 api.github.com:443 github.com:443` | harden-runner allow-list for `block`, space-separated host:port entries. Doppler, the GitHub API and git over HTTPS are all this job reaches. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`. Same format. |
| `doppler-project` | string | empty | Doppler project slug holding REPIN_APP_PRIVATE_KEY, the private key of the GitHub App named by `client-id`. Empty makes the run report only. |
| `doppler-config` | string | empty | Doppler config slug holding REPIN_APP_PRIVATE_KEY. |
| `doppler-identity-id` | string | empty | Doppler Service Account Identity UUID for OIDC. |
| `doppler-trusted-refs-only` | boolean | `true` | Fetch the key only on the default branch, a version tag (vN.N.N) or a schedule. Leave `true`; this job opens a pull request only from a schedule or a manual run on the default branch anyway. |
| `timeout-minutes` | number | `10` | Job timeout. |

**Secrets** a caller may pass, by name:

| Secret | Required | Meaning |
|---|---|---|
| `DOPPLER_TOKEN` | no | Doppler Service Token fallback when OIDC is not configured. Leave unset; the key is fetched over OIDC. |

## The credential

Opening this pull request takes a GitHub App, not the job's token: a branch that changes `.github/workflows/` needs the
`workflows` permission, which `GITHUB_TOKEN` can never hold, and a pull request opened with `GITHUB_TOKEN` starts no checks, so
it could never show green. The job mints a one-hour installation token with `actions/create-github-app-token`, limited to the
calling repository and to three permissions, each with its reason in the workflow:

| Permission | Why |
|---|---|
| Contents: write | push the branch `repin/gyst-<tag>` |
| Pull requests: write | open the pull request, and read whether one is already open |
| Workflows: write | the branch changes files under `.github/workflows/` |

The job's own token stays `contents: read`. The App's Client ID is passed as `client-id` (a repository variable, an identifier)
and its private key is fetched from Doppler at run time over the job's OIDC identity (the Doppler secret `REPIN_APP_PRIVATE_KEY`, the same
steps as [project-sync](Workflow-project-sync)), never a GitHub secret. The job holds `id-token: write` for that fetch and nothing else
beyond `contents: read`. No personal access token is accepted. The token reaches git through an
askpass helper that reads it from the environment, never a URL, a header or the repository's config.

Without the App, on a pull request, off the default branch, or with `dry-run: true`, the job **reports only**: it prints where
each pin stands (the same output as `repin.sh status`) and succeeds.

## Adopting it

Create the App (Contents, Pull requests and Workflows: Read and write, nothing else), install it on the repository, store its private
key in Doppler as `REPIN_APP_PRIVATE_KEY`, create a Doppler Service Account Identity trusted for the repository, then add:

```yaml
on:
  schedule:
    - cron: "17 6 * * 1"
  workflow_dispatch:

permissions: {}

jobs:
  repin:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/repin.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      id-token: write        # the Doppler OIDC fetch of the App key
    with:
      client-id: ${{ vars.REPIN_APP_CLIENT_ID }}
      doppler-project: <doppler project>
      doppler-config: <doppler config>
      doppler-identity-id: ${{ vars.REPIN_DOPPLER_IDENTITY_ID }}
```

Run it once with `dry-run: true` to see the report. A pin-only pull request that is green may be merged by the maintainer; this
job never does.

## What it checks first

For each pin that moves, it reads the called workflow at the old and the new commit and compares its inputs with the `with:`
keys you set. It stops, opens nothing and fails the job, naming them, when the new release **drops** an input you set,
**changes its type**, or **adds a required input** (no default) you do not set. A changed default of an input you do not set is
listed in the pull request body as a note, not a blocker. A definition it cannot read is a stop, not a pass. To adopt such a
release, adjust the caller by hand.

## Copies of the old pin outside the workflows

The pull request changes workflow files only. If a test, a script constant or a template in the caller also holds the old SHA, the
script lists it (`path:line`) in the pull request body, and the step exits 11 after opening the pull request, so the run is red
and the file is named. Fix it by hand on the branch, or run `scripts/repin.sh apply --also-update-literals` (or `pr
--also-update-literals`) yourself; the scheduled job does not pass that flag. `CHANGELOG*` and other release-history files are
never listed. See [repin](Script-repin).

## How it is tested

`tests/test_repin.py` holds the inlined copy identical to the script, the three permissions and their repository scope, that the App
key is never a GitHub secret, the decision step (schedule or manual run, default branch, App configured, not a dry run), and that nothing in the workflow merges.
`.github/workflows/ci.yml` runs it from this repository's own ref in report-only mode.

## What it refuses to do

- It does not merge, enable auto-merge or approve.
- It does not change an input, a job, a permission or any line that is not a pin, and it stops when the release changes an input
  you use.
- It does not open a pull request from a pull request, from a branch other than the default, or without the App.
- It does not accept a personal access token.

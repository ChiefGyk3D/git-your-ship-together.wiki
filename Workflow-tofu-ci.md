# tofu-ci

**What it does.** CI for infrastructure as code (OpenTofu or Terraform): `fmt -check`, `validate` with no backend, tflint and a
Trivy configuration scan on every push and pull request, none of which needs a cloud credential; a **plan** on the default
branch only, with credentials through the Doppler gate; the same **`CI green`** gate. **Nothing applies, ever.**

**Why it exists.** A repository with Terraform wants the checks that need no credential on every pull request and the one that
needs a credential on a trusted ref only. The first consumer's modules use the AWS provider and an `aws_region` data source,
so `plan` cannot run on a pull request even with no state; that measurement rewrote the roadmap item from "plan on pull
requests" to this shape.

## Jobs and trust boundaries

| Job | Holds | Notes |
|---|---|---|
| `fmt`, `validate`, `tflint`, `trivy`, `workflow-lint` | `contents: read` | No credential. OpenTofu and tflint are downloaded at a pinned version and sha256 |
| `plan` | `contents: read`, `id-token: write` | Runs only on a push to the default branch, a tag or a schedule; fetches the Doppler config's secrets into the environment and runs `plan-command`. The one place in this workflow a secret exists |
| `ci-green` | none | Needs all of the above |

## A minimal caller

```yaml
jobs:
  tofu:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/tofu-ci.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      id-token: write   # the plan job's Doppler fetch, off pull requests only
    secrets:
      DOPPLER_TOKEN: ${{ secrets.DOPPLER_TOKEN }}   # optional fallback; unset means OIDC only
    with:
      directories: infra/terraform/examples/ecs-fargate
      plan-command: |
        cd infra/terraform/examples/ecs-fargate
        tofu init -input=false && tofu plan -input=false
      egress-policy: block
      extra-allowed-endpoints: registry.terraform.io:443 sts.amazonaws.com:443
      doppler-project: ci
      doppler-config: ci
      doppler-identity-id: ${{ vars.DOPPLER_IDENTITY_ID }}
```

`binary: terraform` uses the Terraform the runner image ships instead of downloading OpenTofu. A provider registry or a
cloud API your plan reaches goes in `extra-allowed-endpoints`. A plan that needs a credential means the Doppler `ci`
config (or your own) holds a read-only role for it; the maintainer's first consumer still needed that role in Doppler
before `plan-command` was set.

**Inputs** (21), read from `tofu-ci.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `directories` | string | `.` | Space-separated root modules to validate, lint and scan, relative to the repository root. |
| `binary` | string | `tofu` | `tofu` (downloaded at `tofu-version`) or `terraform` (the runner image's). |
| `tofu-version` | string | `1.12.6` | OpenTofu release to download (opentofu/opentofu), without the `v`. |
| `tofu-sha256` | string | `5dc43da4f750f33873dc25e94587128709e819e544b7be9016b255316153c3a8` | SHA-256 of the OpenTofu linux_amd64 zip for that version. |
| `tflint` | boolean | `true` | Run tflint over every directory. |
| `tflint-version` | string | `0.64.0` | tflint release to download (terraform-linters/tflint), without the `v`. |
| `tflint-sha256` | string | `cca9d13e2e1d7a2c627af60ff899a3c9b74212899416aeb96ec764d2ef954537` | SHA-256 of the tflint linux_amd64 zip for that version. |
| `trivy` | boolean | `true` | Run Trivy's configuration scan over the repository. |
| `trivy-severity` | string | `CRITICAL,HIGH` | Severities the configuration scan reports. |
| `trivy-exit-code` | string | `1` | Exit code when the scan finds something; `1` fails the job, `0` reports only. A migration aid, not a resting state. |
| `plan-command` | string | empty | Shell that plans, e.g. `cd infra/live && tofu init -input=false && tofu plan -input=false`, run only on a push to the default branch with the Doppler config's secrets in the environment; empty skips the job. |
| `workflow-lint` | boolean | `true` | Run actionlint and zizmor over the caller's own workflow files. Turn off on one caller job when another already runs it. |
| `zizmor-persona` | string | `regular` | zizmor strictness - `regular`, `pedantic` or `auditor`. |
| `egress-policy` | string | `audit` | harden-runner egress policy for every job - `audit` logs outbound connections, `block` allows only `allowed-endpoints`. |
| `allowed-endpoints` | string | `api.doppler.com:443 api.github.com:443 check.trivy.dev:443 get.trivy.dev:443 ghcr.io:443 github.com:443 mirror.gcr.io:443 objects.githubusercontent.com:443 pkg-containers.githubusercontent.com:443 raw.githubusercontent.com:443 registry.npmjs.org:443 registry.opentofu.org:443 release-assets.githubusercontent.com:443` | harden-runner allow-list for `block`, space-separated host:port entries. The default is the tool downloads and Trivy's checks bundle; provider registries a real module reaches go in `extra-allowed-endpoints`. Wildcards are not supported and a newline-separated list matches nothing. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`, for hosts only this repository reaches, such as a provider registry or a cloud API the plan talks to. Same format. |
| `doppler-project` | string | empty | Doppler project slug. |
| `doppler-config` | string | empty | Doppler config slug holding the plan's credentials. |
| `doppler-identity-id` | string | empty | Doppler Service Account Identity UUID for OIDC. |
| `doppler-trusted-refs-only` | boolean | `true` | Fetch secrets only on the default branch, a tag or a schedule; never on a pull request or another branch. `false` restores fetching on every same-repository run. |
| `timeout-minutes` | number | `20` | Per-job timeout. |

**Secrets** a caller may pass, by name:

| Secret | Required | Meaning |
|---|---|---|
| `DOPPLER_TOKEN` | no | Doppler Service Token fallback when OIDC is not configured. |

## What it refuses to do

It never applies, never plans on a pull request, and never lets a pull request's code run beside the plan's credentials.

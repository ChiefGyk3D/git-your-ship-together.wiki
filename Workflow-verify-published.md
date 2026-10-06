# verify-published

**What it does.** Verifies a published image from the outside, the way an operator would: `cosign verify` for the signature,
`cosign verify-attestation --type spdxjson` for the SBOM, `gh attestation verify` for provenance, then each platform pulled and
your `test-command` run against it. Set `release-tag` and it verifies a GitHub release the same way: every asset against
`SHA256SUMS`, build provenance for every file, and (unless `verify-release-sbom` is false) the two SBOMs a Python package release
carries. A final `Verified` job is the gate. It stops at the first failure.

**Why it exists.** The producer signs, attaches an SBOM and records provenance, and nothing proved those verify from outside. A
signature nobody checks is a claim. Run it nightly and a release that stops verifying is a red job, not a surprise.

## Jobs and trust boundaries

`verify` has `contents: read` and `packages: read`. **No secret, no Doppler, no `id-token`.** A verifier that needs a credential is
trusting something. A platform that differs from the runner's (arm64 on the x86 runner) runs under QEMU, set up only then.

## A minimal caller

```yaml
on:
  schedule:
    - cron: "17 5 * * *"
  workflow_dispatch:

jobs:
  verify:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/verify-published.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      packages: read
    with:
      image: ghcr.io/OWNER/IMAGE:latest
      test-command: docker run --rm "$IMAGE" --version
```

A digest is stronger than a tag. The default `identity-regexp` matches any workflow in the maintainer's repositories and so
matches an image from [container-release](Workflow-container-release); narrow it to one workflow with a pattern like
`^https://github.com/ChiefGyk3D/git-your-ship-together/\.github/workflows/container-release\.yml@refs/tags/v`. **A fork should
change the default**, which names the maintainer. The allow-list was measured in block mode: this repository's `fixture verify`
job refused GitHub's attestation store until its blob host was added.

**Inputs** (14), read from `verify-published.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `image` | string | empty | Image reference to verify, for example `ghcr.io/chiefgyk3d/star-daemon:latest`. A digest reference is stronger than a tag. Empty skips the image checks; set this, `release-tag` or both. |
| `release-tag` | string | empty | GitHub release tag whose assets are verified (checksums, build provenance and, by default, the SBOMs). Empty skips the release checks. |
| `release-repository` | string | empty | owner/name holding the release; empty means the calling repository. |
| `verify-release-sbom` | boolean | `true` | Require `sbom.cdx.json` and `sbom.spdx.json` among the release assets, listed in SHA256SUMS and of the format they claim. Turn off for a release made by artifact-release.yml, which does not write them. |
| `identity-regexp` | string | `^https://github.com/ChiefGyk3D/` | Regular expression the cosign certificate identity must match. Both cosign commands use it. |
| `oidc-issuer` | string | `https://token.actions.githubusercontent.com` | OIDC issuer the signing certificate must name. |
| `verify-sbom` | boolean | `true` | Verify the SPDX SBOM attestation with `cosign verify-attestation --type spdxjson`. |
| `verify-provenance` | boolean | `true` | Verify the SLSA build provenance with `gh attestation verify`, for the owner in the image reference. |
| `test-command` | string | empty | Shell run once per platform against the pulled image; `$IMAGE` names it and `DOCKER_DEFAULT_PLATFORM` is set. Empty skips the check. |
| `platforms` | string | `linux/amd64,linux/arm64` | Comma-separated platforms to pull and test. A platform that differs from the runner's runs under QEMU. |
| `egress-policy` | string | `block` | harden-runner egress policy - `audit` logs outbound connections, `block` allows only `allowed-endpoints`. |
| `allowed-endpoints` | string | `api.github.com:443 auth.docker.io:443 fulcio.sigstore.dev:443 ghcr.io:443 github.com:443 index.docker.io:443 mirror.gcr.io:443 pkg-containers.githubusercontent.com:443 production.cloudfront.docker.com:443 raw.githubusercontent.com:443 registry-1.docker.io:443 rekor.sigstore.dev:443 release-assets.githubusercontent.com:443 timestamp.sigstore.dev:443 tmaproduction.blob.core.windows.net:443 tuf-repo-cdn.sigstore.dev:443` | harden-runner allow-list for `block`, space-separated host:port entries. Wildcards are not supported and a newline-separated list matches nothing. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`, for hosts only this image or test command reaches. Same format. |
| `timeout-minutes` | number | `20` | Job timeout. Pulling and running an emulated platform is slow. |

## What it refuses to do

It never holds a credential, never passes when verification failed (the `Verified` job fails unless the verification succeeded), and
never changes anything it verifies.

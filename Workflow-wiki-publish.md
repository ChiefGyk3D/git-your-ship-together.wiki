# wiki-publish

**What it does.** Runs a command that generates a wiki tree, then replaces the repository's GitHub wiki with it, as `github-actions[bot]`,
only when something changed, from the default branch only.

**Why it exists.** A wiki written by hand drifts from the code it describes. A wiki that is a generated mirror of something else, usually
the docs, cannot. Every run replaces every page, so a page the generator stops writing disappears. It came from Hammunition's `wiki.yml`,
split into two jobs so the write token is never beside the generator. This wiki is published by it; see
[Adopting GYST in your own project](Adopting-GYST-in-your-own-project).

## Jobs and trust boundaries

| Job | Holds | Notes |
|---|---|---|
| `generate` | `contents: read` | Runs `install-command` and `generate-command`, validates the generated tree, computes its canonical manifest SHA-256 digest, and uploads it under a per-run artifact name (`wiki-tree-<run_id>-<run_attempt>`). Runs on pull requests too, so a broken generator fails review |
| `publish` | `contents: write` | Checks out only the wiki, runs none of your commands, re-validates every downloaded file and its tree digest before touching the clone, and optionally checks `expected-sha` against the default branch's live head just before pushing. Default branch only, never a pull request. Fixed concurrency group `wiki`, never cancelled halfway through a push |

The wiki checkout is the one checkout in the repository that keeps its credentials, deliberately: the token reaches git through the clone's
own config, never a shell variable, an argument or a URL. The commit names the source commit; nothing is pushed when the tree is unchanged.
When `expected-sha` is set, `publish` uses the same git credential path to query the default branch's live head before mutating the clone
and again immediately after `git commit` and before `git push`, refusing to push if the branch has moved on. Because GitHub provides no
atomic cross-repository compare-and-swap between the main repository's default branch and `.wiki.git`, `expected-sha` is a best-effort
freshness guard; callers needing strict freshness should serialize or re-run on concurrent pushes. Callers that omit `expected-sha` keep
the default behavior.

## Tree validation

Both `generate` and `publish` walk the tree with `O_NOFOLLOW` descriptor-relative opens and fail closed on:

- an empty tree or an empty subdirectory;
- symlinks, FIFOs, sockets, or any other non-regular file;
- hidden files or directories (any path component starting with `.`, including `.git` and `.gitmodules`), path escapes, control characters, or case-insensitive path collisions;
- disallowed file extensions (only wiki markup/text formats and `.svg`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp` images are allowed);
- NUL bytes or invalid UTF-8 in text/markup/SVG files, or mismatched magic bytes in raster images;
- trees exceeding the depth, file-count, or byte-size limits, or any digest/count mismatch between `generate` and `publish`.

## A minimal caller

```yaml
on:
  push: { branches: [main] }
  workflow_dispatch:

jobs:
  wiki:
    uses: ChiefGyk3D/git-your-ship-together/.github/workflows/wiki-publish.yml@<sha> # vX.Y.Z
    permissions:
      contents: write   # the publish job only
    with:
      install-command: pip install -e ".[docs]"
      generate-command: python scripts/gen_wiki.py --out "$OUT_DIR" --commit "$SOURCE_SHA"
```

**The owner does one thing once, and GitHub offers it only in the UI.** A wiki's git repository does not exist until its first page is made:
open the repository's Wiki tab, choose "Create the first page", save anything, then re-run. Until then `publish` fails with exactly that
instruction. The wiki feature must also be enabled in the repository's settings.

**Inputs** (10), read from `wiki-publish.yml`:

| Input | Type | Default | Meaning |
|---|---|---|---|
| `generate-command` | string | required | Shell that writes the wiki tree (pages as files, flat, the way a wiki stores them) into `$OUT_DIR`. `$SOURCE_SHA` holds the commit being published. The tree must be non-empty and contain only allowed wiki pages or images as regular non-hidden files; anything else is refused. (required) |
| `out-dir` | string | `wiki-out` | Directory the generator writes, relative to the repository root and inside it. Exported to `generate-command` as `$OUT_DIR`. |
| `python-version` | string | `3.11` | Python used by the install and generate commands. |
| `install-command` | string | empty | Shell run before `generate-command`, e.g. the project's docs extra; empty installs nothing. |
| `publish` | boolean | `true` | Push the tree to the wiki. `false` generates and uploads it without publishing, for a repository that is trying the workflow. |
| `expected-sha` | string | empty | Optional 40-character lowercase hexadecimal commit SHA to match against the default branch's current head before modifying the clone and again immediately after commit and before pushing. Because GitHub provides no atomic cross-repository compare-and-swap between the main repository's default branch and `.wiki.git`, this is a best-effort freshness guard (callers needing strict freshness should serialize or re-run on concurrent pushes). When set, publish fails closed if the value is malformed, if the live head cannot be read, or if the default branch has moved on. Empty (the default) skips the check. |
| `egress-policy` | string | `audit` | harden-runner egress policy for every job - `audit` logs outbound connections, `block` allows only `allowed-endpoints`. |
| `allowed-endpoints` | string | `api.github.com:443 files.pythonhosted.org:443 github.com:443 pypi.org:443` | harden-runner allow-list for `block`, space-separated host:port entries. Wildcards are not supported and a newline-separated list matches nothing. The runner's own infrastructure needs no entry. |
| `extra-allowed-endpoints` | string | empty | Appended to `allowed-endpoints`, for hosts only this repository reaches. Same format. |
| `timeout-minutes` | number | `10` | Per-job timeout. |

## What it refuses to do

It never publishes from a pull request, never publishes an empty or unvalidated tree, never accepts symlinks, hidden/git metadata paths,
disguised binaries or digest mismatches, never pushes a stale commit when `expected-sha` does not match the default branch's live head,
never runs your generator beside the write token, and never writes by hand: every page that is not in the generated tree is removed.

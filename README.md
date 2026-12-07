# Homebrew tap for RunSpecimen

Installs the published RunSpecimen CLI from GitHub Release assets
(not from `main`).

## Install

```bash
brew tap darashkevich/runspecimen
brew install runspecimen
```

Or in one step:

```bash
brew install darashkevich/runspecimen/runspecimen
```

## What this installs

`Formula/runspecimen.rb` pins the published stable sdist
`runspecimen-0.2.0.tar.gz` from PyPI. The bytes are identical to the GitHub
Release `v0.2.0` asset (checksum-only provenance):

<https://files.pythonhosted.org/packages/ac/9a/02522618b1c5fd4e603a4d78b7835c37e0ab85a178c117f329bd148d8331/runspecimen-0.2.0.tar.gz>

<https://github.com/darashkevich/runspecimen/releases/download/v0.2.0/runspecimen-0.2.0.tar.gz>

sha256 `5d43b550a94cccb4b6d27e8551ceaad3adccf0a592c2f7ac34eeae9b30fafa15`

`0.2.0` is the first stable cut. It adds opt-in container / microVM isolation
adapters, Eval Integrity, reproduction receipts, the exfiltration tripwire,
human-presence receipts, MCP tool pinning, PQ-agile hybrid receipts, and
`attest` / `audit-pack` on top of opt-in isolation, policy, and retain. Default backend `none` does not confine the
process. The formula does not enable an OS sandbox. Published `0.2.0rc12`
rejects `isolation` and `policy`.

Upstream project: <https://github.com/darashkevich/runspecimen>  
Product site: <https://runspecimen.darashkevich.com/>  
License: Apache-2.0

## Updating the formula

When a new GitHub Release ships, update `url` and `sha256` in
`Formula/runspecimen.rb` to match the published sdist (and keep the in-tree copy
at `packaging/homebrew/runspecimen.rb` in the main repo in sync).

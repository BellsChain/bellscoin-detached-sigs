# Bells Core detached signatures

This repository holds the public platform signatures and notarization tickets
used to assemble signed [Bells Core](https://github.com/BellsChain/bellscoin)
packages from unsigned Guix outputs. Builder checksum attestations live in
`BellsChain/guix.sigs`.

## Release contents

- `osx/<host>/` contains the application and command line signatures for one
  Darwin target, including the matching notarization ticket where applicable.
- `win/` contains detached signatures for the Windows installer and executables
  using paths relative to the signing bundle's `unsigned/` directory.

Preserve the layout produced by the signing scripts from the matching Guix
build. Commit only public payloads for the intended release. Keep private
keys, API credentials, signing bundles and executables out of this repository.
Record the source commit, version and signed hosts with the release commit.

## Assemble signed packages

Use the signed tag with the same name as the Bells Core source tag. Verify
both tags and check that each checkout is clean. The Guix script archives
the detached repository's committed HEAD. Older releases use their own tags.

From the source checkout with the matching unsigned outputs, select only
hosts for which signatures were supplied. For example, for Apple Silicon
alone, run

```sh
export DETACHED_SIGS_REPO="$(cd ../bellscoin-detached-sigs && pwd)"
HOSTS=arm64-apple-darwin ./contrib/guix/guix-codesign
```

Verify the assembled signatures, output checksums and platform behavior
before publishing the signed packages.

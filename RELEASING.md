# Releasing

Push a new semantic-version tag from `main`. The release workflow runs vet and
unit tests, then requires approval in `production-release` before signing and
publishing with GoReleaser. Existing service acceptance gates also apply.

The environment holds `GPG_PRIVATE_KEY`, `GPG_PASSPHRASE`, and
`RELEASE_SIGNING_KEY_FINGERPRINT`. This repository has its own signing key:
`58AAD757A384C12ABFF6DF5A7D00591912B758A6`. Register [the public key](docs/release-signing-key.asc)
in the `ErikBPF` Terraform Registry namespace before indexing a release.

Verify the detached signature, all archive and manifest checksums, and an exact
version Registry install. Keep existing tags and release assets immutable.

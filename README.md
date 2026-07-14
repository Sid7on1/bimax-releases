# Bimax CLI downloads

Public, checksum-verified binaries for the Bimax CLI. The application source remains private;
this repository contains only compiled release artifacts and their integrity metadata.

## Install

```bash
curl -fsSL https://bimax-liard.vercel.app/install | bash
```

The installer detects macOS/Linux and ARM64/x64, verifies `SHA256SUMS`, and installs the
self-contained binary to `~/.local/bin/bimax`.

## Verify release provenance

Every published release asset is attested by this repository's GitHub Actions workflow:

```bash
gh attestation verify bimax-darwin-arm64.tar.gz --repo Sid7on1/bimax-releases
```

macOS binaries are currently unsigned public-beta builds, so macOS may show a first-run warning.

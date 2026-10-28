# Verifying releases

Every release carries `SHA256SUMS`, a CycloneDX SBOM (`pensec.cdx.json`) and signed build provenance and SBOM attestations. The binaries are reproducible: rebuilding the tag with the Go version from `go.mod` gives byte-identical files.

Quick check with the GitHub CLI:

```sh
gh release download v0.1.5 -R ratomirjovanovic/pensec
sha256sum -c SHA256SUMS
gh attestation verify pensec-linux-amd64 -R ratomirjovanovic/pensec
```

The plugin branches (`plugin`, `plugin-windows`) contain the same binaries with a `bin/SHA256SUMS`. On macOS and Linux the plugin's launcher checks the binary against that file before every run and refuses a mismatch.

The full procedure, including the SBOM attestation and a local rebuild, is in [docs/VERIFYING.md](https://github.com/ratomirjovanovic/pensec/blob/main/docs/VERIFYING.md).

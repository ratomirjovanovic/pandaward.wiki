# Verifying releases

Every release carries `SHA256SUMS`, a CycloneDX SBOM (`pandaward.cdx.json`) and signed build provenance and SBOM attestations. The binaries are reproducible: rebuilding the tag with the Go version from `go.mod` gives byte-identical files.

Quick check with the GitHub CLI:

```sh
gh release download v0.2.5 -R ratomirjovanovic/pandaward
sha256sum -c SHA256SUMS
gh attestation verify pandaward-linux-amd64 -R ratomirjovanovic/pandaward
```

The plugin branches (`plugin`, `plugin-windows`) contain the same binaries with a `bin/SHA256SUMS`. On macOS and Linux the plugin's launcher checks the binary against that file before every run and refuses a mismatch.

The full procedure, including the SBOM attestation and a local rebuild, is in [docs/VERIFYING.md](https://github.com/ratomirjovanovic/pandaward/blob/main/docs/VERIFYING.md).

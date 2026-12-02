# Releasing

Releases are cut by pushing a `v*` tag; `.github/workflows/release.yml` runs GoReleaser, signs the checksums with cosign and attests build provenance.

## Module path move (next two releases)

The repository moved from `kanywst/whosent` to `dyokto/whosent`, and the module path changed from `github.com/kanywst/whosent` to `github.com/dyokto/whosent`. The old path keeps resolving through the Go proxy, so users only learn about the move from a deprecation notice in the old module. To get that notice out, the next two releases go in this order.

1. **Patch release on the old path (v0.6.2).** Branch from `v0.6.1` and bring over this repository's workflow SHA pins and the GoReleaser `release.github.owner: dyokto` change (Actions in the dyokto org reject unpinned actions, so the v0.6.1 workflow would not start). Keep `module github.com/kanywst/whosent` in `go.mod` and the `-X github.com/kanywst/whosent/...` ldflags, and add the deprecation comment directly above the module line:

   ```go
   // Deprecated: moved to github.com/dyokto/whosent
   module github.com/kanywst/whosent
   ```

   Tag that commit `v0.6.2` and push the tag to `dyokto/whosent`. The Go proxy serves it under the old path, and `go get` and `go list -m -u` report the notice. The release is signed by the `dyokto/whosent` workflow.

2. **First release on the new path (v0.7.0 or the next tag from `main`).** Tag `main`, which already has `module github.com/dyokto/whosent`. Put the new install line at the top of the release notes:

   ```bash
   go install github.com/dyokto/whosent/cmd/whosent@latest
   ```

The Homebrew cask (`kanywst/tap/whosent`) and the Scoop bucket (`kanywst`) do not move; GoReleaser keeps publishing to them.

## Signing identities

Releases up to v0.6.1 are signed as `https://github.com/kanywst/whosent/.github/workflows/release.yml@refs/tags/<tag>`. Every later release is signed as `https://github.com/dyokto/whosent/.github/workflows/release.yml@refs/tags/<tag>`. The README's "Verifying releases" section shows both.

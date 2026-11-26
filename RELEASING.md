# Releasing 37.6 East products

1. Commit the version and user-facing changelog to `master`. Wait for push CI to pass on that exact commit.
2. Push one annotated tag in the form `vMAJOR.MINOR.PATCH`. A regular release can have a `0.x.y` version.
3. Actions builds the tagged commit, runs the product's release checks, and publishes the verified files as the latest regular release. Keep any existing publication approvals in place.
4. Open the public release and verify the tag, installation links, and downloadable files.

Use workflow dispatch to test a candidate. The resulting packages and logs stay in Actions. This is the path for test builds without public Preview releases.

If publication fails, preserve the tag and review the failing job or incomplete draft before retrying. Ship changes to a published version under a new tag.

## Product checks

- [Prismestra](https://github.com/376east/prismestra/blob/master/docs/releasing.md) runs its Windows Setup checks and provides matching source for bundled components.
- [Burrow](https://github.com/376east/burrow/blob/master/docs/en/releasing.md) checks packages for Windows, macOS, and Linux.
- [Kupleno](https://github.com/376east/kupleno/blob/master/RELEASE.md) checks the extension package in Chromium and publishes its Russian release notes.
- [FaceFlow](https://github.com/376east/faceflow/blob/master/docs/RELEASING.md) checks Windows installation and startup.

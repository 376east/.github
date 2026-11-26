# Releasing 37.6 East products

1. Commit the version and user-facing changelog to `master`. Wait for push CI to pass on that exact commit.
2. Push one annotated `vMAJOR.MINOR.PATCH` tag on that commit. Work on `master` can continue while Actions builds and checks the tagged revision.
3. Actions queues publication for each product. It checks that the tag still points to the tested commit, that the commit is still in `master`, and that the version is newer than every published regular version. It verifies the files in a draft before publishing them as the latest release. Existing publication approvals still apply.
4. Open the public release and verify the tag, installation links, and downloadable files.

Use workflow dispatch to test a candidate. The resulting packages and logs stay in Actions. This is the path for test builds without public Preview releases.

If publication fails, preserve the tag and review the failing job or incomplete draft before retrying. Ship fixes to published files under a new version. [GitHub Immutable Releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) locks the tag and files when the draft becomes public. Release notes remain editable.

## Product checks

- [Prismestra](https://github.com/376east/prismestra/blob/master/docs/releasing.md) runs its Windows Setup checks and provides matching source for bundled components.
- [Burrow](https://github.com/376east/burrow/blob/master/docs/en/releasing.md) checks packages for Windows, macOS, and Linux.
- [Kupleno](https://github.com/376east/kupleno/blob/master/RELEASE.md) checks the extension package in Chromium and publishes its Russian release notes.
- [FaceFlow](https://github.com/376east/faceflow/blob/master/docs/RELEASING.md) checks Windows installation and startup.

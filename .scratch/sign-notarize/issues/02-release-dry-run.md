# 02: Add a release dry run and publish from one job

**What to build:** The release workflow can be started by hand (`workflow_dispatch`) to build both architectures without publishing anything. A version tag publishes both zips and one `SHA256SUMS` from a separate job. Today both matrix jobs upload a file named `SHA256SUMS`, so one overwrites the other. Copy the structure of `.github/workflows/release.yml` in `swift-last-m8`:

- The `build` matrix uploads each zip with `actions/upload-artifact`. A `create-release` job (`needs: build`, tag pushes only) downloads them, generates the checksums and creates the release.
- Only `create-release` has `contents: write`.
- Pin actions to commit SHAs.
- Attest build provenance in `build` (the repository is public).
- Build with `ARCHS=<arch> ONLY_ACTIVE_ARCH=NO`, and fail if `lipo -archs` of the app or the extension executable isn't exactly that architecture.
- Set `MARKETING_VERSION` from the tag only; a dry run keeps the project's.

The version from the tag currently never reaches the app: both generated `Info.plist` files hardcode `CFBundleShortVersionString` to `1.0`. In `project.yml`, set it to `$(MARKETING_VERSION)` for both targets.

**Blocked by:** None (can start immediately).

**Status:** ready-for-human

- [x] A manual run keeps both zips as workflow artifacts and creates no release
- [ ] A version tag creates one release with both zips, `SHA256SUMS` and generated notes, only after both builds succeed
- [ ] The zips keep their names: `diznfo-v<version>-<arch>.zip`
- [ ] The app and the extension in a tagged build report the tag's version
- [x] Each app and extension contains only the architecture in its zip's name

## Comments

Implemented in 9a0a5cd. Checked locally: release builds for both architectures, with only that architecture in the app and extension, and `actionlint` passes. Left to do: push, run the workflow by hand, then push a version tag and tick the remaining boxes.

# 03: Sign the release build with Developer ID

**What to build:** The release workflow signs `Diznfo.app` and its QuickLook extension with the Developer ID certificate. Local builds stay ad-hoc: `Local.xcconfig` and `mise run build`/`register` don't change.

Follow `.github/workflows/release.yml` in `swift-last-m8`:

- A "Check signing secrets" step before the build fails with the name of each missing secret.
- Sign **after** the build with `codesign`, not through xcodebuild settings: a plain Xcode build adds the `get-task-allow` entitlement, which notarization rejects.
- Copy its "Sign app" step: temporary keychain with a random password, removed by a `trap`; secrets passed as `env` to that step only.
- Package with `ditto -c -k --keepParent` instead of `zip -r -9`, so the signature survives.

One difference from `swift-last-m8`: Diznfo has an embedded extension. Sign it first, then the app, without `--deep`. The extension needs its entitlements passed again, otherwise re-signing drops the sandbox and QuickLook silently never registers it:

```sh
codesign --force --options runtime --timestamp --sign "$APPLE_SIGNING_IDENTITY" \
  --entitlements Extension/DiznfoExtension.entitlements \
  "$APP/Contents/PlugIns/DiznfoExtension.appex"
codesign --force --options runtime --timestamp --sign "$APPLE_SIGNING_IDENTITY" "$APP"
```

The app itself has no entitlements (it's deliberately unsandboxed). No provisioning profile is needed.

**Blocked by:** 01 (signing secrets), 02 (release dry run).

**Status:** ready-for-human

- [ ] In a dry run, `codesign --verify --deep --strict --verbose=2` passes for both architectures
- [ ] The app and the extension both show the Developer ID authority, the hardened runtime and a secure timestamp
- [ ] The extension still has the sandbox entitlement, and neither has `get-task-allow`
- [ ] The run fails with a clear message when a signing secret is missing
- [x] The release zip is made with `ditto`
- [x] Local `mise run build` still produces an ad-hoc signed app without any secrets

## Comments

Implemented, not yet committed. Checked locally: `actionlint` passes, and the two `codesign` commands, run ad-hoc on an arm64 Release build, verify and keep the extension's entitlements. Left to do: commit, push, run the workflow by hand, then read the "Sign app" log for the first three boxes. The missing-secret message is untested.

# 04: Notarize and staple the release zip

**What to build:** A downloaded release of Diznfo opens without a Gatekeeper block, also offline. Copy the "Notarize app" step from `.github/workflows/release.yml` in `swift-last-m8`, between signing and packaging: it zips the app with `ditto`, submits it with `notarytool`, fails unless the status is `Accepted` (printing Apple's log), then staples and validates the app. The final zip and its checksum are made afterwards, so they cover the stapled app. Stapling the app is enough; the extension inside it needs no ticket of its own.

**Blocked by:** 03 (Developer ID signing).

**Status:** ready-for-human

- [ ] In a dry run, both builds log notarization as accepted and staple the app
- [ ] The run fails with a clear message when Apple rejects the app
- [ ] `spctl -a -vv` on the app from each zip reports `source=Notarized Developer ID`, and `xcrun stapler validate` succeeds
- [ ] A dry-run zip downloaded through a browser (so it's quarantined) opens with only the "downloaded from the internet" prompt, and a `.nfo` file previews in Finder

## Comments

Implemented, not yet committed. `actionlint` passes; the step itself has not run. Left to do: commit, push, run the workflow by hand, then check the "Notarize app" log, run `spctl -a -vv` and `xcrun stapler validate` on the app from each zip, and test a browser download. The rejection path is untested.

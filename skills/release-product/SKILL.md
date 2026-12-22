---
name: release-product
description: How to sign, notarize, publish and update the Mac apps and CLIs a project releases (Developer ID, notarytool, DMG and zip, auto-update, GitHub releases, Apple credentials in CI). Use whenever you set up or change a release workflow, sign or package a macOS app or binary, add auto-update, prepare a first public release, cut a version, consider Homebrew, or hit a Gatekeeper, quarantine, "damaged app" or "cannot be verified" problem.
---

# Release a product

What a user downloads opens without a warning, comes from a tag, and can be
traced to the commit it was built from. The installer itself is the
`install-script` skill; this one is everything around it.

## Defaults

| | Mac app | CLI |
|---|---|---|
| macOS signature | Developer ID, hardened runtime, secure timestamp | The same, with the same certificate |
| Notarized | Yes, ticket stapled to the app and the DMG | Yes; a bare binary cannot be stapled, macOS looks the ticket up online |
| Assets, per arch | `<name>-darwin-<arch>.dmg` for people, `.zip` for the updater | `<name>-<os>-<arch>`, a bare binary |
| Installed by | The DMG | `install.sh` |
| Updated by | Itself, from the first release | Running `install.sh` again |

Both go on a GitHub release with `SHA256SUMS` and build provenance.

- **Ad hoc signing is for local and pull request builds only.** They need no
  secrets. A release tag without the Apple credentials fails; it never falls
  back to ad hoc.
- **No Homebrew by default.** Add it when users ask: a tap of your own works
  at any size, the official repositories have a notability bar, and their
  casks must pass Gatekeeper.
- **Never tell users to run `xattr` or click Open Anyway** for a release.
  Needing it means the release is broken.

## Before the first release

Only the user can do these. Ask for what is missing, never for a secret in
chat:

1. An Apple Developer Program membership ($99 a year). An individual
   account puts the person's legal name in every signature: say so first.
2. A **Developer ID Application** certificate (the Account Holder creates
   it), exported as a password-protected `.p12`. One certificate serves
   every project. Keep a backup, and never revoke it to tidy up: revoking
   stops installed apps from launching. Expiry does not.
3. An App Store Connect API key (`.p8`, key ID, issuer ID) for `notarytool`,
   rather than an Apple ID and app password.

They go in a GitHub environment named `release`, limited to `v*` tags:
`APPLE_CERTIFICATE_P12` (base64), `APPLE_CERTIFICATE_PASSWORD`,
`APPLE_API_KEY_P8` (base64), `APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`.
A private repository on GitHub's free plan has no environments: use
repository secrets there, and say that the tag limit is lost.

## The release workflow

A tag `vX.Y.Z` that equals the version in `package.json` runs these jobs in
order. Each gets only the permissions it needs, and actions are pinned by
commit SHA.

1. **verify**: the full CI.
2. **build**: installs dependencies, builds every target, flips Electron's
   fuses. No secrets.
3. **sign**, on macOS, in the `release` environment: signs, notarizes,
   staples, makes the DMG and zip, and only then writes `SHA256SUMS` and the
   update feed. This job installs no dependencies and builds nothing: it
   treats the build's output as data, so a compromised package never runs
   next to the certificate.
4. **smoke**: runs each file on its own platform; on macOS also the checks
   below.
5. **attest**: `actions/attest-build-provenance` over every file (public
   repositories; private ones need GitHub Enterprise Cloud).
6. **release**: a **draft** GitHub release. The user reads it and publishes.
   Never publish, tag or push a version without being asked.

A bad release is fixed by a new version. Never replace the files of a
published one: checksums, provenance and the updater all point at them.

## Signing on macOS

Import the certificate into a temporary keychain with a random password, and
delete the keychain and key files even when the job fails.

```sh
codesign --force --timestamp --options runtime \
  --entitlements <file>.plist --sign "$IDENTITY" <path>
```

- **Sign an app from the inside out**: libraries and bundled binaries, then
  frameworks and helper apps, then the app. Not `--deep`, which gives
  everything the same entitlements. Any change after signing (fuses, icons,
  `Info.plist`, licences) breaks the signature.
- **Entitlements are the fewest that work.** Electron needs `allow-jit`. A
  `bun build --compile` binary needs `allow-jit` and
  `allow-unsigned-executable-memory`, also when it is bundled in an app. Do
  not add `get-task-allow` (notarization refuses it),
  `allow-dyld-environment-variables` or `disable-library-validation`
  without a stated reason.
- **Strip Bun's own signature** from a compiled binary first
  (`codesign --remove-signature`): it does not cover our code.

Then notarize. `notarytool` takes a zip, DMG or pkg, never a bare binary:

```sh
ditto -c -k --keepParent <path> submit.zip
xcrun notarytool submit submit.zip --key key.p8 --key-id "$APPLE_API_KEY_ID" \
  --issuer "$APPLE_API_ISSUER_ID" --wait --timeout 30m --output-format json
```

- **Read `status` from the JSON** and require `Accepted`; the exit code
  alone is not enough. On anything else print `notarytool log <id>` and fail.
- **CLI:** submit a zip holding the signed binary, publish the bare binary.
  The ticket is tied to its signature, not to the zip.
- **App:** notarize, `xcrun stapler staple` the `.app`, and only then make
  the zip (`ditto`, which keeps symbolic links) and the DMG from it. Sign,
  notarize and staple the DMG too.

Check the final files, as a user would download them:

```sh
codesign --verify --deep --strict --verbose=2 <path>
codesign --verify -R="notarized" --check-notarization --verbose=2 <binary>
xcrun stapler validate <app or dmg>
spctl --assess --type execute --verbose=2 <app>
```

## App updates

Electron's built-in `autoUpdater`, no extra dependency. It needs a signed
app, and refuses an update signed by a different identity.

- The feed is a `releases-darwin-<arch>.json` asset on every release, read
  with `serverType: "json"` from
  `https://github.com/<owner>/<repo>/releases/latest/download/`. It names
  the version and, in `updateTo`, the zip's URL under its tag, `sha256` and
  `size`. "Latest" skips drafts, so publishing the release is what ships the
  update.
- Check on start and a few times a day. The download is automatic; the user
  picks when to restart. Never check in a development build.
- It cannot replace an app that runs from the DMG: ask to move it to
  Applications first.
- **Ship it in the first release**, or those users never get the second.
  Before that release goes out, install a signed build and let it update to
  a newer signed one.
- **Private repository:** its assets are not public, so the feed and zip
  need another host. Never put a GitHub token in the app. Raise this before
  building the updater.

A CLI never updates itself in the background. It may mention a new version
in an interactive terminal, on stderr.

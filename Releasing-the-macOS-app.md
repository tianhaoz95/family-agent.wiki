# Releasing the macOS app

The runbook. For *why* any of it is shaped this way, see
[`desktop/RELEASE.md`](https://github.com/tianhaoz95/family-agent/blob/main/desktop/RELEASE.md)
in the repo — that's the source of truth and this page deliberately doesn't
duplicate its reasoning.

```bash
./scripts/release-mac.sh --check            # ~1s, verifies the whole setup
./scripts/release-mac.sh --version 1.0.0    # build, sign, notarize, publish
```

**Always run `--check` first.** A release run is 20+ minutes of build followed by
a notarization wait that has taken 45 minutes; discovering a missing credential
at the end of that is miserable, and every failure below was found that way at
least once.

---

## One-time setup

| | |
|---|---|
| **Developer ID Application certificate** | Xcode → Settings → Accounts → HEJI TECHNOLOGY LLC → Manage Certificates → **+**. Only the **Account Holder** can create one. Back the private key up (`.p12` from Keychain Access) — every future release needs it. |
| **App Store Connect API key** | App Store Connect → Users and Access → Integrations → Team Key, **Developer** role. The `.p8` downloads **once**. Put it at `~/.appstoreconnect/private_keys/AuthKey_<KEY_ID>.p8`. |
| **Updater signing key** | Already generated at `~/.tauri/family-agent-updater.key`. **Back this up.** Lose it and no installed copy can ever accept another update — every user reinstalls by hand. |
| **GitHub credential** | `gh auth login`, or a token with `contents:write` in `FA_GITHUB_TOKEN`. |

Environment:

```bash
export FA_ASC_ISSUER_ID=<uuid from App Store Connect>
export FA_KEY_LOCATION=~/.appstoreconnect/private_keys/AuthKey_XXXXXXXXXX.p8
export FA_GITHUB_TOKEN=<token>          # or use gh
```

The `.p8` location matters: `altool` (iOS uploads) finds it **by key id in a
well-known directory**, `notarytool` (macOS) wants an **explicit path**. Keeping
it there satisfies both, and the same key serves both platforms.

---

## What the run does

1. **Preflight** — certificate, notarization credentials, updater key (by
   *signing a throwaway file*, not by checking one exists), GitHub auth, version,
   and that the tag isn't already on the remote.
2. **Build** — `tauri build`, ~20 min.
3. **Sign** — every Mach-O innermost-first: 7 native addons, then the bundled
   `node`, then the app. Hardened runtime, secure timestamp.
4. **Notarize** — submits the DMG, waits, staples both the DMG and the app.
5. **Package** — rebuilds the DMG and the updater tarball **from the stapled
   app**, signs the tarball, writes `latest.json`.
6. **Publish** — creates a **draft** release, uploads four assets, *then*
   publishes, then fetches the two URLs clients use and asserts 200.

Other flags: `--no-upload` (stop after notarizing), `--draft` (upload without
publishing), `--skip-build` (reuse the bundle on disk — use this when a later
step fails and you don't want to wait 20 minutes again).

---

## Things that have actually gone wrong

Each of these cost a real cycle. They're all guarded now, but if you change the
pipeline, these are the tripwires.

**`A public key has been found, but no private key`**
`tauri build` signs an updater artifact during bundling and reads **only**
`TAURI_SIGNING_PRIVATE_KEY` — the key's *contents*. It does not fall back to
`TAURI_SIGNING_PRIVATE_KEY_PATH`. Fails *after* the compile.

**`failed to decode base64 secret key`**
The same variable from the other side: a *path* in the contents variable.
`_PATH` takes a path, `TAURI_SIGNING_PRIVATE_KEY` takes contents. `release-mac.sh`
resolves to contents once, up front, so both the build and the later signing get
a form they accept. Building by hand:

```bash
export TAURI_SIGNING_PRIVATE_KEY="$(cat ~/.tauri/family-agent-updater.key)"
export TAURI_SIGNING_PRIVATE_KEY_PASSWORD=""
```

**Notarization rejecting the bundled `node`**
The official Node.js build ships with `com.apple.security.get-task-allow`, and
Apple rejects any binary carrying it. It arrives inside a third-party binary
rather than anything we wrote, which is what makes it easy to miss.
`sign-desktop.sh` walks every Mach-O and refuses to build the DMG if it survives
re-signing.

**Shipping an unsigned app to everyone via the updater**
`tauri build` emits its *own* updater tarball during bundling — from the
**unsigned** app, before any signing. Attaching that one would push an unsigned
app to every installed copy on the next update. `sign-desktop.sh` deletes it, so
only the tarball built from the signed and stapled app survives.

**The updater 404ing mid-publish**
`/releases/latest` resolves the instant a release goes public. Publishing before
assets finish uploading leaves a window where a client fetches a `latest.json`
whose tarball isn't there. Hence draft → upload → publish, in that order.

**`node` dying silently under the hardened runtime**
The app spawns `node` as a child process, so it carries its *own* signature and
entitlements — the app's don't extend to it. Unentitled, it dies the moment V8
allocates executable memory, which from the UI looks like the sidecar simply
never starting. `src-tauri/NodeEntitlements.plist` covers it.

---

## Verifying a release

```bash
spctl -a -vvv -t exec "desktop/src-tauri/target/release/bundle/macos/Family Agent.app"
xcrun stapler validate "desktop/src-tauri/target/release/bundle/macos/Family Agent.app"
```

What a good result looks like — this is the actual output from **v1.0.0**:

```
accepted
source=Notarized Developer ID
origin=Developer ID Application: HEJI TECHNOLOGY LLC (68CTFST8W2)
The validate action worked!
```

Anything other than `source=Notarized Developer ID` means Gatekeeper will warn
or refuse on someone else's Mac.

For the updater, the two URLs that have to return 200:

```
https://github.com/tianhaoz95/family-agent/releases/latest/download/latest.json
https://github.com/tianhaoz95/family-agent/releases/latest/download/Family.Agent.app.tar.gz
```

`release-mac.sh` checks both after publishing. GitHub rewrites spaces in asset
names to dots, which is why the tarball is uploaded as `Family.Agent.app.tar.gz`
and `latest.json` is generated to match.

---

## After the first release

Flip the landing page CTAs from "Build it from source" back to the download
link — `site/index.html` has a comment marking exactly what to change — and drop
the `.cta-note` line beneath them.

---

## Notes

- **arm64 only.** A universal build needs `node`, `sharp` and `canvas` for x64
  too; the bundle already carries x64 `onnxruntime` but nothing else.
- **Every update is a full ~260 MB download.** Tauri has no delta updates, so
  batch changes into fewer releases.
- **Bump the version.** `--version X.Y.Z` writes it into
  `desktop/src-tauri/tauri.conf.json`. The updater compares against that value,
  so an unbumped version means installed copies are never offered the update.

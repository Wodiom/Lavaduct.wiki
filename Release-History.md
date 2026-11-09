# Release History

lavaduct ships to npm as [`@magicelk235/lavaduct`](https://www.npmjs.com/package/@magicelk235/lavaduct) from git tags on [magicelk235/Lavaduct](https://github.com/magicelk235/Lavaduct). This page maps each release to the commits that went into it, newest release first, with the short hash after each line.

See also: [[Architecture]] · [[Conversion Pipeline]] · [[Firefox Quirks]] · [[Testing and Debugging]]

---

## Unreleased

Nothing yet. `main` is at the `v0.1.1` tag (`5fb6d96`).

---

## v0.1.1, 2026-11-09

A fix for `--logs` with Firefox 162 and later, plus the fixes that got CI passing on Windows and Linux.

- Read structured clones whose header carries the format version, so `--logs` works with Firefox 162 and later (`c48ff2e`). See [[Firefox Quirks]] O4.
- Check out every file with LF line endings, so the shim's splices work in a Windows checkout (`c772cab`).
- Fixed the tests that failed or hung on the Windows and Linux CI runners (`126bd63`, `a4dfb3b`, `bc8064b`, `3482e01`), and stopped a stuck CI job after 30 minutes (`d7a8966`). See [[Testing and Debugging]].
- Bumped the version (`5fb6d96`).

This was the first release published by `publish.yml`. Its first attempt failed with `E404` because the package had no trusted publisher on npm yet. After one was added (GitHub Actions, `magicelk235/Lavaduct`, `publish.yml`, no environment, `npm publish` allowed), the failed job was rerun and published 0.1.1 with a provenance attestation.

---

## v0.1.0, 2026-11-06

The first public release. lavaduct converts a Chrome extension into a Firefox add-on and installs it signed through addons.mozilla.org, unsigned, or as a temporary add-on, on macOS, Windows and Linux.

The tag points at `7b8cd0c`, committed 2026-11-05. The GitHub release and the npm package both went out on 2026-11-06. History starts on 2026-10-27, so every commit in the repository is part of this release. The first day's work was built on parallel `slice/*` branches, merged in `f9d0004`, `96cc7da`, `e087391`, `ca2dfbe`, `46bbb3d` and `dd7e1de`.

### Converting

- Set up the package and copied viaduct-cli's input, manifest, analyze and runtime modules, which still targeted Safari at that point (`18321aa`).
- Dropped the analyzer's iOS checks (`e4aad3e`) and adapted the analyzer and report for Firefox (`27a71a2`).
- Added a zip reader and a deterministic zip writer in place of macOS's `ditto` and `unzip`, and ported input handling (`bf53fd0`). See [[Input Handling]].
- Generated the Firefox compatibility table from `@mdn/browser-compat-data` (`fda9450`).
- Analyze and transform manifests for Firefox (`5ef7a71`). See [[Manifest Transform]].
- Adapt DNR rulesets to Firefox's rule format and limits (`df9b28b`).
- Report a permission the transform moves between lists as moved, not removed (`04ae2d4`).
- Stop reporting API version gates the minimum Firefox already meets (`64632d6`). See [[Analyzer]].
- Load a service worker as Firefox background scripts, with `importScripts` targets hoisted ahead of it (`80cda35`).
- Wire the conversion pipeline and the command line (`7420683`). See [[Conversion Pipeline]] and [[CLI Reference]].

### The shim and the bridges

- Add the compat shim for `chrome.sidePanel`, `chrome.offscreen`, `identity.getAuthToken` and favicon URLs (`d8947c5`). See [[Runtime Shim]].
- Bridge `externally_connectable` pages to `runtime.onMessageExternal` (`4964200`). See [[OAuth Bridge]].
- Emulate `chrome.debugger`, and send the add-on's Chrome origin to its own backends (`c372485`).
- Declare a sidebar for a panel set only through `chrome.sidePanel.setOptions`, and answer `ServiceWorkerGlobalScope` in the background (`3207f90`).
- Let the add-on's own pages frame sites that allow its Chrome origin (`c9265c8`).
- Define the declarativeNetRequest enum objects Chrome has and Firefox lacks (`5fa69a9`).
- Keep a tab's side panel in Firefox's sidebar, and give a tab without one its panel (`332d83b`).
- Stop temporary loads from reporting a fresh install on every load (`2c96733`).

### Fixes from the 46-extension round

These came out of converting 46 Chrome Web Store extensions and running each one in Firefox 159. The round is written up in [[Tested Extensions]].

- Rewrite a worker's `self.window = self` and `Function("return this")()`, which break outside a service worker (`eeb2c63`).
- Fix manifest values that make Firefox refuse the whole add-on, and give MV3 add-ons that ask for `webRequest` the `webRequestBlocking` permission (`a9d5aeb`).
- Serve DNR `data:` redirects from files in the add-on, bracket IPv6 domains, and raise the profile's static rule limit when an add-on needs more than 30,000 rules (`09b12c0`).
- Emulate service worker messaging, and fill gaps in runtime DNR rules, `getContexts`, `storage.session`, `storage.managed`, enum objects, `window.chrome` and user scripts (`4473416`).

### Signing and installing

- Add AMO's JWT, derived add-on IDs and credential lookup (`1167358`).
- Sign through AMO with a signed-file cache, fourth-component version bumps and resume (`5c345ab`). See [[AMO Signing]].
- Find Firefox installs, their build constants and profiles on each OS (`9cb841b`).
- Launch, quit and drive Firefox, and keep install records (`872b4b4`). Install records can be removed (`6ac1c4f`).
- Keep the dedicated profile where snap and Flatpak Firefox can reach it (`cfeb7e4`).
- Let a WebDriver BiDi session attach to a Firefox an earlier run left running (`8c38a89`).
- Let `--headless` pick the temporary route on its own (`47bb614`).
- Register converted add-ons in the Firefox host manifests of the native apps they talk to (`b57f22f`).
- Add a client for Firefox's devtools protocol (`e070759`) and load temporary add-ons through the devtools server instead of WebDriver BiDi, so pages no longer see `navigator.webdriver` as true (`2f42a38`). See [[Install and Profiles]].
- Wait until a just-started Firefox is five seconds old before asking it to quit (`4dae03b`).
- Let the devtools client wait for events, start Firefox headless or in the background, and emit type declarations from the build (`e40b4fd`).

### Debug logs

- Decode Firefox's IndexedDB keys, Snappy data and structured clones (`02452dd`).
- Read the `--debug` log straight from a Firefox profile, with Firefox still running (`f4af135`). See [[Testing and Debugging]].

### Packaging, docs and CI

- Design document (`34b1991`), with every name-carrying identifier from one module (`78ae9b9`), corrected against current Firefox and AMO behaviour (`4174af7`). Later design updates: `aaf9de3`, `e8cf512`, `8f3334a`, `ad28064`, `e6539d7`, `7b8cd0c`.
- License (`e261805`), README (`c812a98`), privacy policy (`6f2a5b9`).
- Test on macOS, Windows and Linux with Firefox Nightly, and publish GitHub releases to npm (`f9b5a22`). A test that a temporary install joins the Firefox an earlier one started (`0e99e3a`).
- Point the package metadata at the GitHub repository (`b51ce39`).
- Make the package publishable and document what the Viaduct app relies on (`abfb944`).

### Known at release

- npm received 0.1.0 at 17:32 UTC on 2026-11-06, about five minutes before the GitHub release was published. The release's *Publish to npm* run was cancelled, and the tarball on npm carries no provenance attestation. The registry also lists a `0.0.0-stage` placeholder version.
- The *Test* workflow run for the tagged commit passed on macOS. It failed two Firefox tests on Linux, failed four tests on Windows and then hung until GitHub's six-hour job limit. Details are in [[Testing and Debugging]].
- AMO answers 404 when a client polls an unlisted version for its signing status ([web-ext#3913](https://github.com/mozilla/web-ext/issues/3913)), so the amo route can fail to fetch a file AMO did sign. See [[AMO Signing]] and [[Limitations and FAQ]].

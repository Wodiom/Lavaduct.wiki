# Release History

lavaduct ships to npm as [`@magicelk235/lavaduct`](https://www.npmjs.com/package/@magicelk235/lavaduct) from git tags on [magicelk235/Lavaduct](https://github.com/magicelk235/Lavaduct). This page maps each release to the commits that went into it, newest release first, with the short hash after each line.

See also: [[Architecture]] · [[Conversion Pipeline]] · [[Firefox Quirks]] · [[Testing and Debugging]]

---

## Unreleased

Nothing yet. `main` is at the `v0.1.2` tag.

---

## v0.1.2, 2026-11-11

A bug hunt on 2026-11-11 split the source into nine slices, each searched on its own `hunt/*` branch in a git worktree and merged back with `--no-ff`, plus a round converting 18 Chrome Web Store extensions in headless Firefox 159.0.1 whose findings were fixed on the same branches. Every fix has its own regression test, checked to fail without it. CI then caught a Windows-only crash: concurrent runs renaming onto the same state file got `EPERM`, now retried (`da089b4`); and a test that relies on `HOME` was skipped on Windows (`279a6c2`).

### Converting

- Remove manifest values Firefox refuses the whole add-on over: `chrome_url_overrides` other than `newtab` (`053f6e1`), a `web_accessible_resources` entry left with only `use_dynamic_url` (`55bb262`) and Chrome IDs in `extension_ids` (`405f4d2`), an empty `exclude_matches` (`dbf93b5`) and an empty `rule_resources` (`1caf389`). Block on an `http` search engine URL (`6046f96`). See [[Firefox Quirks]] B1, B8 to B10.
- Drop Chrome's port wildcard from match patterns instead of blocking on them or losing the host access (`1d3fc44`, and for the page bridge `4eac6af`, `320218b`). See C4.
- Move an optional `declarativeNetRequest` to `permissions` (`e719c3b`), lower-case DNR domains in static and runtime rules (`f5e012f`, `d873092`), and sort Nightly and Beta versions before their release (`d99ce9a`).
- Give sandbox pages Chrome's default sandbox CSP, so `eval` runs in them (`4ab5141`). See B11.
- Give MV3 scripts with a non-JavaScript file name a `.js` name (`7bc4f18`). See J5.
- Stage files the extension's pages and scripts load even when their names match an exclusion (`4272f98`); find the extension inside a GitHub repo zip (`4b6bf8e`); stage a symlinked extension folder (`a75f720`); keep valid remote and root-relative source map references (`a655a31`); stop placeholder icons overwriting the extension's files (`731da1a`); stop the `ancestorOrigins` guard producing a syntax error (`bd349f7`).
- Read zip64 archives with bytes prepended (`7e71dc2`) and CP437 names (`6edea6d`), and refuse an archive that uses one path as a file and a folder before writing anything (`67aef37`).
- Report getContexts for offscreen documents as shimmed (`bcd1f15`, `831c314`), and name a missing version in the report (`c68fc82`).

### The shim and the bridges

- Answer `permissions.contains`, `request`, `remove` and `getAll` for permissions the transform removed instead of letting Firefox throw (`d809d50`). See F8.
- Drop `"extraHeaders"` from webRequest listeners and leave out a spec `onErrorOccurred` refuses (`2156217`, `82860d9`). See F9.
- Send messages Firefox can't structured-clone as JSON, as Chrome does (`39a4079`). See F10.
- Give `runtime.ContextType` its `OFFSCREEN_DOCUMENT` member (`13ab7b0`), answer getContexts in add-ons without the `storage` permission (`6b34341`) and match a boolean filter exactly (`90cb8dd`). See F6.
- Define an empty `chrome` in sandbox pages (`07b88a6`). See F11.
- Start an interactive `getAuthToken` flow instead of joining a silent one (`81463d2`).
- Keep non-UTF-8 extension pages' bytes (`23b7d31`) and a leading byte order mark (`101f9bb`) when the shim's tag goes in, and leave HTML fragments alone (`e6b2a9e`).
- Never read or write a background worker, `importScripts` target or bridge receiver path outside the staged add-on (`71a7015`, `e5f3c9b`).
- Page bridge: answer the page as JSON (`3c66dfd`), keep the relay's ports from the extension's `onConnect` listeners (`449b3aa`), keep a worker strict when a comment follows its `"use strict"` (`319a6ea`). See E8, E9.
- Debug log: cap an entry at 4,000 characters (`ea67172`), and stop recording a web page's errors as a content script's (`9c9dcdf`). See J4.
- `chrome.debugger`: await through a native promise on pages that replace `window.Promise` (`2025f66`), answer `Page.navigate` to a fragment (`d96466f`), see past Firefox's aborted-and-reloaded navigation (`eb55221`), unhook every frame on detach (`25e8f32`) without wiping the page's own wrappers (`2ba7c78`), remove Network listeners when a closed tab ends the last session (`a4e735a`), refuse `Fetch.enable` (`4784c3e`), let Enter click a focused input button (`0363123`), report exception positions 0-based (`adda4fd`) and describe a node's children by default (`0d79572`). Test harness: `d77521c`. See H2, H3, H5, H8.

### Signing and installing

- Linux: keep the XDG profile root when `~/.mozilla` holds only native messaging hosts (`4f5d178`), ignore a relative `XDG_CONFIG_HOME` when listing profile roots (`4e91cc4`), and see a profile locked by the symlink alone (`2fb75dc`). See L5, L6.
- Set prefs that `user.js` only mentions inside a block comment (`1a21bc5`).
- Native hosts: keep a machine-wide manifest's relative program path working in its per-user copy (`74096eb`), and remove a shared manifest when the last add-on using it goes (`1c4993b`).
- AMO: stop concurrent first runs reading the salt half-written (`f3ad732`) and concurrent runs overwriting each other's records (`8c5b600`); name AMO when it drops a connection mid-response (`3a9c10d`); say when Mozilla disabled the add-on (`8f31d17`).

### Debug logs

- Stop `--logs` hanging when SQLite truncates the `-wal` during the copy (`047e5da`). See O2.

### Command line

- Refuse output that would overwrite or `--clean` away the input archive (`4385a22`), catch an output inside the input through a symlink or another case (`40c5b0d`), and give batch inputs that share a name their own folders (`1dddeff`).
- Let a typed host or shim flag override the opposite config key (`461702d`), answer `--version` and `--help` despite a broken config (`96d2c4d`), answer `--analyze --json` in JSON for a missing input (`a2faf5b`), and fail `--analyze` when `--report` can't be written (`983eadd`).
- Keep combining marks in output names (`62c5f30`) and keep them off Windows device names (`9385bda`).
- Point the corpus extraction tests at aqueduct's current location (`2e8fc53`).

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

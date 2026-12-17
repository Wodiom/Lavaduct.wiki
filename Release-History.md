# Release History

lavaduct ships to npm as [`@wodiom/lavaduct`](https://www.npmjs.com/package/@wodiom/lavaduct) from git tags on [Wodiom/Lavaduct](https://github.com/Wodiom/Lavaduct). Releases up to v0.1.6 were published as [`@magicelk235/lavaduct`](https://www.npmjs.com/package/@magicelk235/lavaduct). This page maps each release to the commits that went into it, newest release first, with the short hash after each line.

See also: [[Architecture]] · [[Conversion Pipeline]] · [[Firefox Quirks]] · [[Testing and Debugging]]

---

## v0.1.7, 2026-12-17

The first `@wodiom/lavaduct` version published by `publish.yml`; 0.1.6 went up by hand. The package's first trusted publisher had expired unused and was replaced on npmjs.com; the publish job was cancelled twice because GitHub had no macOS runner to give it and went through on the third attempt, after which `publish.yml` moved to `ubuntu-latest` (`14cf383`). See [[Testing and Debugging#ci]].

The fixes come from the round of 2026-12-16, which converted 16 Web Store extensions, loaded each into a headless Firefox 161 and read their errors back, alongside a review of every area of the source:

- `webNavigation` filters without a url list, a port's error as `lastError` in `onDisconnect`, and `lastError` read as `undefined` without an error (`0f36797`). Acrobat's background and LastPass's privacy check ran into them. See [[Firefox Quirks]] E13, F34 and F35.
- The `runtime.onMessage` wrapper lets go of listeners the add-on removes (`bce08e4`).
- The webpack chunk check no longer backtracks exponentially on a file with many comments ahead of real code (`1f3e506`).
- A BiDi start (`--headless`, `--uninstall`) gives up a WebSocket handshake that never finishes at its deadline instead of hanging (`2b8a890`).
- `CONVERSION_REPORT.md` escapes the extension's strings (`30ec8df`).
- The unused `moveInto` helper is gone (`560aa51`), and the extract tests remove their temp folders (`8a40bd8`).
- Version bump (`29a7126`).

---

## `@wodiom/lavaduct` 0.1.6, 2026-12-11

The npm package moved from `@magicelk235/lavaduct` to `@wodiom/lavaduct`, and the README presented lavaduct on its own and as the Lavaduct app's engine rather than as viaduct's Firefox engine (`4f8cd5c`). `@magicelk235/lavaduct` stays at 0.1.6 for Viaduct for Mac up to 1.5, whose `@magicelk235/viaduct` 2.x installs the newest `@magicelk235/lavaduct` 0.1.x.

---

## v0.1.6, 2026-11-20

A fix for the snap Firefox on Linux. `/snap/bin/firefox` links to `/usr/bin/snap`, so following the link mapped the `--firefox /snap/bin/firefox` that Viaduct for Linux (now the Lavaduct app) passed to no install, and conversion on Ubuntu failed with `No Firefox matches`.

- Match `--firefox` against each found install's launcher path, unresolved, before following symlinks (`3c5edb7`). See [[Install and Profiles]].

---

## v0.1.5, 2026-11-19

A fix for lavaduct-persist's bundle. In 0.1.4, `input/stage.ts` imported the JS scanner from `runtime/shim.ts`, so `firefox/native-hosts.js → input/stage.js → runtime/shim.js → paths.js` brought `import.meta` into the modules persist bundles, and persist's build failed against it.

- Move the JS scanner into the import-free `src/runtime/js-scan.ts`, which also ends the stage↔shim import cycle, and test that no module persist imports reaches `paths.js` (`147ccf8`). See [[Architecture]].

---

## v0.1.4, 2026-11-18

The hunt of 2026-11-14, merged into `main` the same day from `hunt3/*` branches (`main` at `204f624`, from v0.1.3 at `324ac86`). Four slices took on gaps the earlier hunts had left open: self URLs built from the add-on's ID, indirect `importScripts`, ad blockers' counts of blocked requests, and the user-script world. Three more converted 50 Web Store extensions no round had run, in headless Firefox 160.0 ([[Tested Extensions]]). Each fix has a regression test. One finding needed no code: Google refuses every redirect Firefox can intercept for a Chrome extension's OAuth client, so Google sign-in through `getAuthToken` doesn't work, and the wiki said it did ([[Firefox Quirks]] F2).

### Converting

- Hoist the scripts a worker loads through `importScripts.call`, `.apply` or a function forwarding to it, such as Closure's safe importScripts, which loads Google Dictionary's mustache.js (`10f7338`). See [[Firefox Quirks]] A2.
- List a worker's webpack chunks that start with Sentry's debug-ID snippet (`e574bca`), and only the chunks the worker can reach when its pages' build shares the chunk global and file names (`1986b1d`). Bardeen's engine loads. See A3.
- Guard a worker's `window` assignment through a bundler's name for the global, in its hoisted scripts too (`b396dba`). BlockSite's and NaturalReader's backgrounds start. See A5.
- Accept the event page's path where a bundle compares a location's pathname with its worker script's (`c42d4e4`), and answer yes to the worker test an MV3 branch picks, in a module worker's imports too (`ca799b8`). Magical's background runs, and StayFocusd's stops messaging itself. See A9.
- Resolve `chrome-extension://${…}` URLs whose host turns out at runtime to be the add-on's own ID, wherever they sit in a template (`9c4dd64`), and URLs built from its own Chrome ID that name a packaged file (`7bc5062`). Loom's fonts and Monica's and Compose AI's images load. See D3.
- Stage the manifest the extension shipped with as `lavaduct-chrome-manifest.json`, for code that reads it back (`3570e02`). See D10.

### Analysis

- Classify `importScripts` calls with the converter's own classifier, so calls through `call`, `apply` and forwarders count as hoisted when their URLs are literals (`10f7338`).
- Report `declarativeNetRequest.setExtensionActionOptions` as shimmed (`c5272d0`).

### The shim and the bridges

- Name a blocked request's error `net::ERR_BLOCKED_BY_CLIENT` and an aborted one `net::ERR_ABORTED` in `webRequest.onErrorOccurred`, as Chrome does, for bundles that check for them (`f04756a`), and keep Firefox's name for a sign-in flow's stopped redirect (`82f0329`). Ghostery's "Trackers blocked" count and AdGuard's statistics count Firefox's blocks. See F24.
- Send messages addressed to the add-on's own Chrome ID to itself (`d2bf45a`), and serve its own files at its Chrome origin and its manifest as shipped (`3570e02`). Compose AI's popup and McAfee WebAdvisor's background start. See E12, D10.
- Answer `tabs.query`'s `frozen` condition (`e9426e0`), give events `hasListeners()` (`70ab179`), give downloads an `onDeterminingFilename` that never fires (`6f4a845`), give a Web Store add-on its store page as `management`'s `homepageUrl` (`4e4a005`), and settle `declarativeNetRequest.setExtensionActionOptions` (`c5272d0`). See F26, F28 to F30, I13.
- Inject files and stylesheets from the add-on's root, where Firefox resolves them against the calling page (`d5cc3b4`). See F27.
- Content scripts: keep console methods assignable (`ddd4019`; StayFocusd's parallel fix `afacb5d` gave way to it in the merge), and DOM prototype and window methods too (`ad78774`), make the script's own globals readable off `window` (`36b195b`), give `window` the script's own built-ins where code writes onto one, never in Firefox-aware code (`4628565`, `8a23ee6`), and run window methods called without the window (`c5a65ce`). Liner, Avast Online Security, StayFocusd, Brisk Teaching and Magical's content scripts run. See J11 to J15.
- User scripts: clone CustomEvent details across the USER_SCRIPT world and hide its `cloneInto` (`b1520e4`), and deliver `tabs.sendMessage` to the world's `onMessage` (`adb3adf`). Violentmonkey's `GM_xmlhttpRequest` answers. See F31, F32.

### Tests

- Run `getAuthToken`'s loopback flow end to end in Firefox against a stand-in provider (`59baf42`), and say in its comment that Google refuses both redirects for a Chrome extension client (`c866e4f`).
- Wait for the injected-paths test's site tab to load instead of assuming it exists (`e16cb5d`), and for both probes' reports in the console and prototype tests, which a retried tab can send twice (`301fdf8`, `204f624`).

---

## v0.1.3, 2026-11-12

The overnight half of the 2026-11-11 hunt, merged on 2026-11-12 from `hunt2/*` branches. Its slices converted about a hundred Chrome Web Store and corpus extensions in headless Firefox 160, drove Claude in Chrome's browser tools, ran every install route on Nightly, Developer Edition, Beta and ESR, and fuzzed the manifest transform with 664 manifests ([[Tested Extensions]]). Each fix has a regression test. CI then caught a Windows-only hang: `taskkill` can't close the headless Firefox the first-window test starts, so the test now kills the profile's lock holder instead (`3521f0b`).

### Converting

- Write the default port after a CSP wildcard host that a path follows (`0ef0348`), Chrome's MV3 `extension_pages` default when a manifest has none (`84661ba`), and remove localhost script sources an installed Firefox drops the whole policy over (`3a32c9e`). See [[Firefox Quirks]] K5, B12, B13.
- Rewrite an omnibox keyword with whitespace or a colon (`d66251f`), remove reserved commands Chrome ignores (`850e636`), and drop a `strict_max_version` below the minimum (`8fbfd2e`). See B14 to B16.
- Rewrite locale catalogs Firefox can't parse as plain JSON (`2b15e7c`), leave out locale folders without a catalog (`eb3cb66`), and spell manifest paths the way the files are named (`31559d6`). See B17, B18, B20.
- Give the page action and the sidebar the add-on's icons (`91fc132`), and claim placeholder icons only when they are written (`b1e5190`). See B19.
- Leave out static DNR domains that are no host name (`0ab7cf8`). See I12.
- Leave keys, `.env` files, npm credentials and editor folders out of the staged add-on (`7246548`), and a signed `.xpi`'s `META-INF` and `mozilla-recommendation.json` (`8ded232`).
- Refuse archives that declare more than 2 GiB, more than 65,535 entries, or entries sharing their data (`9e57b04`).
- Correct a worker's background checks in its hoisted scripts and chunks (`b945d78`), also inside function bodies with blocks of their own (`5474479`); drop `self.window = self` from a module worker's imports (`5a74ca5`); list only the webpack chunks the worker's filename function names (`805c18f`). See A3, A5, A9.
- Send a `runtime.id` referer header as the Chrome origin (`f7b0a2b`). See D8.
- Name the reasons when every address of a download host refuses the connection (`d825fff`).

### Analysis

- Put the DNR rules Firefox won't take and the files staging missed into the analysis and the report (`a550013`), and flag text files of 5 MiB or more (`acc9489`).
- Stop reporting features as shimmed in a build without the shim or the page bridge (`27702cd`), warning about timers in an MV2 persistent background (`f0d3fc8`), and following symlinks out of the input (`a431c47`).
- Warn about `importScripts` called through `apply`, `call` or an alias (`3f95131`).
- Stop warning that any add-on may message one whose `externally_connectable` lists IDs, which the shim now enforces; the old warning stays for `--no-shim` (`1c577a3`).

### The shim and the bridges

- Service worker emulation: fire `install` and `activate` and give the worker `skipWaiting` (`e88cb75`); give pages the worker as their `controller` (`197b19b`); give a minified worker its activated state even with web push code (`e19fe9c`); give `getManifest()` the worker's `service_worker` (`63b1c54`); let the worker assign its own `localStorage` (`78b1480`). See A7, A8, A12 to A14.
- Emulate Chrome's `proxy.settings` on `proxy.onRequest` (`d41cded`), refuse a PAC config a Firefox before 154 can't run (`e55925e`), and resolve a page's `set()` only once the background routes with it (`6d28b49`). See F13.
- Emulate `chrome.declarativeContent` (`e3ea558`), and define `chrome.sidePanel` only for add-ons that asked for a side panel (`2e552c1`). See F20, G2.
- Give content scripts and framed pages the session area once the add-on opens it (`28fdbcd`). See F5.
- Store functions and URLs the way Chrome's `storage.set` does (`b058e85`), and values held in getters (`6639665`). See F12, F22.
- Answer Chrome's callback on promise-only methods (`45d8ff5`), resolve a relative `import()` in registered user-script code against the add-on (`6b80f0b`), leave out a listener filter passed as `false` (`6cb88a9`), give an MV3 add-on's Firefox branch `browserAction` (`c87e1db`), map the `browser_action` menu context to `action` (`8dc99c2`), and open tabs in the default cookie store without the `cookies` permission (`37529a8`). See F14 to F18, F21.
- Put the shim first in content scripts injected or registered at runtime (`839aea3`). See F19.
- Parse `json()` bodies in a content script's own realm (`e92b14c`), and clone a content script's `CustomEvent` detail for the page (`d0515d8`). See J6, J7.
- Retry selectors that hold `runtime.id` unquoted, which Firefox's add-on ID breaks (`aaea09f`). `839aea3` exposed it: the shim in Hypothesis's injected `boot.js` sent it down the path that builds such a selector, and its sidebar stopped injecting on every page until a sweep against v0.1.2 and a bisect found it. See D9.
- Open Firefox's shortcuts page for `chrome://extensions/shortcuts` and the add-on's own new tab page for `chrome://newtab` (`3bc0921`); add `CHROME_UPDATE` to `runtime.OnInstalledReason` (`d483d9f`). See D6, F4.
- DNR at runtime: give rules that name the add-on's own ID its pages' host (`fadaefb`), leave out domains that are no host name (`50da451`), and keep lavaduct's own session rules out of `getSessionRules` and `removeRuleIds` (`d6817fb`). See I11, I12.
- Give every request the add-on makes where it has host access its Chrome origin, not just its CSP hosts (`a2ec0f7`). See D4.
- Page bridge: keep extensions `externally_connectable` doesn't list away from `onMessageExternal` (`b6b4b0c`), and wait for a page's answer as long as the listener holds it (`a6f7155`). See E10, E11.
- `chrome.debugger`: hold an attached tab's documents until the hooks are in, so dialogs and console calls during load are reported (`fc77f0c`). See H5.
- Debug log: keep the console tee working after LavaMoat scuttles `console` (`c805fe6`).

### Signing and installing

- Stop the amo route before uploading a text file AMO refuses (`acc9489`).
- Restart a Firefox that started before signature checks were turned off (`ce7a304`), refuse a profile a newer Firefox ran last before starting Firefox on it (`a8fefad`), start the Firefox `--firefox` picks instead of joining another install's (`f565322`), and wait for Firefox's first window before installing temporarily (`81b1ae3`). See L12, L15, M5, M8.

### Tests

- Select the sidebar test's tabs by ID (`dabda14`), and wait for the proxy and CustomEvent tests' pages to load instead of sleeping or polling a fixed number of times (`583975e`, `f29cef2`).
- Stop the first-window test's headless Firefox on Windows by its lock holder (`3521f0b`).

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

# Firefox Quirks

Firefox implements most of `chrome.*` itself, so lavaduct's shim is much smaller than the Safari engine's. The gaps that remain are specific, and each one forced a workaround somewhere in the converter, the shim or the installer. This page lists them by Firefox behavior rather than by source file. The subsystem pages ([[Manifest Transform]], [[Runtime Shim]], [[OAuth Bridge]], [[Install and Profiles]], [[AMO Signing]]) describe how each piece works; this page records why it has to exist.

Every entry gives the same five things: what Firefox does and how Chrome differs, what breaks without the workaround, what lavaduct does and where (file and symbol), the commit that introduced it, and the test that pins it.

A few ground rules for reading it:

- Observations come from release Firefox 158 and 159 on macOS in October 2026 unless an entry says otherwise. The fixture profile under `test/fixtures/storage/` was captured from a headless Firefox 158 (`02452dd`).
- Extensions named in a symptom are ones the behavior was seen on: Claude in Chrome, which the converter was built against, or the 46-extension round written up in [[Tested Extensions]].
- Some comments in `src/input/stage.ts` name extensions (Tampermonkey, Cloaked, Grammarly, MetaMask, Salesforce Inspector) that misbehaved in **Safari**, when the code belonged to viaduct-cli. The cause carries over to Firefox, but nobody has recorded those failures in Firefox. Entries built on them say so.
- Line numbers drift, so entries name symbols. `git log -S '<symbol>'` finds the commit.

---

## Contents

- [A. Background: no extension service worker](#a-background-no-extension-service-worker)
- [B. Manifest values Firefox refuses](#b-manifest-values-firefox-refuses)
- [C. Permissions](#c-permissions)
- [D. Origins and IDs](#d-origins-and-ids)
- [E. Messaging](#e-messaging)
- [F. APIs Firefox lacks or answers differently](#f-apis-firefox-lacks-or-answers-differently)
- [G. Side panel to sidebar](#g-side-panel-to-sidebar)
- [H. chrome.debugger](#h-chromedebugger)
- [I. declarativeNetRequest](#i-declarativenetrequest)
- [J. Content scripts and Xrays](#j-content-scripts-and-xrays)
- [K. Framed sites and CSP](#k-framed-sites-and-csp)
- [L. Finding, launching and quitting Firefox](#l-finding-launching-and-quitting-firefox)
- [M. Temporary installs: devtools server and WebDriver BiDi](#m-temporary-installs-devtools-server-and-webdriver-bidi)
- [N. Native messaging](#n-native-messaging)
- [O. Reading storage.local for --logs](#o-reading-storagelocal-for---logs)
- [P. AMO](#p-amo)

---

## A. Background: no extension service worker

Chrome runs an MV3 background as a service worker. Firefox runs it as an event page: a real document, with a DOM and a `window`, that Firefox unloads when it's idle. Most entries in this section follow from that one difference. See [[Conversion Pipeline]] for where `wireBackground` runs.

### A1. Firefox won't load a service-worker background

**Firefox.** An add-on whose manifest has only `background.service_worker` doesn't load. Firefox's message, quoted at the top of `test/background-wire.test.js`, is "background.service_worker is currently disabled. Add background.scripts." When both keys are present, Firefox uses `scripts`.

**Symptom.** The add-on is refused outright.

**Workaround.** `wireBackground` replaces the worker with `background.scripts`, in this order: the shim, the scripts the worker imports, any webpack chunks (A3), then the worker itself. A manifest that already lists `scripts` was written with Firefox in mind, so it keeps them and only loses `service_worker`. `background.type: "module"` stays, because Firefox runs module background scripts from 112.

**Source.** `src/runtime/shim.ts` `wireBackground`, called from `buildAddon` in `src/convert.ts`. Commit `80cda35`. The viaduct-cli code copied in `18321aa` generated a Safari background page instead.

**Tests.** `test/background-wire.test.js`: "an SW's importScripts targets load ahead of it from background.scripts, and the call is neutralised", "a module service worker keeps type: module and nothing is hoisted", "a manifest that already lists scripts for Firefox keeps them and drops service_worker". `test/cli-convert.test.js`: "an offline conversion writes an .xpi Firefox can load as an event page".

### A2. `importScripts()` doesn't exist in an event page

**Firefox.** `importScripts` is a worker global. The event page has none.

**Symptom.** The first call throws, and the background stops before it registers its listeners.

**Workaround.** Literal targets are hoisted into `background.scripts` ahead of the worker, depth first, so a hoisted file's own imports load before it. `importScripts(chrome.runtime.getURL("x"))` counts as the literal `/x`, and a loop over a literal array of names is expanded. Every call is then replaced with `void 0`. No stub is defined, so code that checks `typeof importScripts` still sees that it isn't in a worker. A call with a computed argument can't be hoisted; the analyzer warns about it. Module workers are left alone.

**Source.** `src/runtime/shim.ts` `hoistImportScripts`, `neutralizeImportScripts`, `importScriptsTargets`, `importsFromLiteralList`, `rootLiteralsFromGetURL`; the analyzer side is in `src/analyze/analyze.ts`. Commit `80cda35`, which pointed viaduct-cli's hoisting logic (copied in `18321aa`) at `background.scripts`.

**Tests.** `test/background-wire.test.js`: "a root-absolute target in a worker that lives in a subdirectory resolves from the extension root", "a loop over a literal list hoists every listed script in order, and a hoisted file's own imports come first". `test/analyze-scan.test.js`: "importScripts in a classic worker is auto-hoisted, in a module worker it is not claimed".

### A3. A webpack chunk arrives after the code that needs it

**Firefox.** In Chrome, `importScripts` runs a chunk synchronously, so a webpack worker can ask for a chunk and `require` it a microtask later. Without `importScripts` the chunk can't be fetched on demand at all.

**Symptom.** Startup code finds the chunk's modules missing. Bitwarden's SDK and IPC setup failed this way in the October round (`a[e] is undefined`).

**Workaround.** The files that only register modules into the worker's own `webpackChunk*` array are listed in `background.scripts` ahead of the worker. Each pushes its registration before webpack's runtime exists. The shim then puts a getter and setter on that array's `push`; when webpack's runtime installs its own `push`, the queued registrations are replayed through it. Without the shim (`--no-shim`) the chunks go after the worker instead.

**Source.** `src/runtime/shim.ts` `collectWebpackChunks`, `workerChunkGlobal`; `src/runtime/firefox-compat-shim.js` `installWorkerChunks`. Commit `4473416`. Chunk detection came from viaduct-cli in `18321aa`; `80cda35` first listed the chunks after the worker.

**Tests.** `test/background-wire.test.js`: "a webpack worker's async chunks are listed ahead of it, for the shim to hand to its chunk loader". `test/shim-firefox-gaps.test.js`: "webpack chunks loaded ahead of a worker's runtime are installed when it takes over the chunk array".

### A4. The event page has a `window`

**Firefox.** The converted worker runs in a page, so `typeof window !== "undefined"` there.

**Symptom.** Bundles that decide "no `window`, so I'm the background" conclude they're a content script, and misroute their messages without an error. The comment in `stage.ts` describes Cloaked's login button doing nothing for this reason. That was observed in Safari, whose converted background is also a page.

**Workaround.** In files the manifest lists as background scripts, the check is replaced with `true`.

**Source.** `src/input/stage.ts` `rewriteBackgroundContextChecks`. Inherited from viaduct-cli (`18321aa`) and reworded for Firefox in `bf53fd0`.

**Tests.** `test/input-stage.test.js`: "the background's own window check answers 'background'".

### A5. `self.window = self` throws in the event page

**Firefox.** `window` on the event page's global is a getter-only accessor, so assigning to it throws in strict code.

**Symptom.** The background script ends at that line. Google Docs Offline hit it in the October round.

**Workaround.** The assignment is dropped from the background scripts, only when the Chrome background was a worker.

**Source.** `src/input/stage.ts` `rewriteWorkerWindowAlias`. Commit `eeb2c63`.

**Tests.** `test/input-stage.test.js`: "a worker's self.window alias goes, since an event page's window can't be assigned".

### A6. `ServiceWorkerGlobalScope` doesn't exist

**Firefox.** The event page isn't a worker scope.

**Symptom.** Code shared between the worker and its pages asks `"ServiceWorkerGlobalScope" in globalThis` to decide where it runs. In the background it gets the pages' answer and sends `runtime.sendMessage` to itself, which nothing receives. Claude in Chrome routes its token refresh this way.

**Workaround.** In a background that was a service worker, the shim defines `ServiceWorkerGlobalScope` (whose `instanceof` is true only for the global) and a no-op `skipWaiting`. The add-on's other pages keep answering no. It's emitted only for a bundle that names `ServiceWorkerGlobalScope`.

**Source.** `src/runtime/firefox-compat-shim.js` `installServiceWorkerScope`; gate `SW_SCOPE_REF_RE` in `src/runtime/shim.ts`. The shim code arrived in `c372485`; it took effect in `3207f90`, which passed `serviceWorker` from `convert.ts`.

**Tests.** `test/shim-sw-scope.test.js`: "the converted background is a service worker scope; the add-on's pages and content scripts aren't", "a background that never was a worker, or code that never asks, is left alone".

### A7. No `navigator.serviceWorker` in pages, no `clients` in the background

**Firefox.** An add-on has no service worker, so its pages have no `navigator.serviceWorker`, and the event page has no `clients` and no worker-style `message` event.

**Symptom.** Page code reading `navigator.serviceWorker.ready` throws, and so does background code calling `clients.matchAll()`. In the October round Stylus's pages couldn't reach their background, and 1Password's background threw on `clients`.

**Workaround.** Both ends are emulated over `window.postMessage` between the add-on's pages and the event page. Pages get a container whose `ready`, `getRegistration()` and `register()` (of the worker's own script) give its registration; `active.postMessage()` wakes a suspended event page first. The background gets `clients` (`matchAll`, `get`, `openWindow`, `claim`) built on `extension.getViews()`, so the offscreen frame shows up too, and a `message` event with `source` and `waitUntil`. `controller` stays null, because nothing can answer a page's fetches the way a worker's fetch handler does.

**Source.** `src/runtime/firefox-compat-shim.js` `installServiceWorkerContainer`, `installServiceWorkerClients`; gate `SW_CLIENTS_REF_RE`. Commit `4473416`.

**Tests.** `test/shim-firefox-gaps.test.js`: "the add-on's pages find its worker through navigator.serviceWorker". `test/shim-offscreen.test.js`: "clients.matchAll() in a background that was a service worker reports the offscreen document".

### A8. No `self.registration` or `self.serviceWorker`

**Firefox.** The event page has neither.

**Symptom.** `self.registration.addEventListener(...)` throws, and code waiting for `self.serviceWorker?.state === "activated"` never runs. Momentum's request queue never activated in the October round.

**Workaround.** The shim defines an already-activated worker and its registration. `update` and `unregister` do nothing, and no events fire. The stand-in is withheld from a bundle that touches `pushManager`: Firefox gives add-ons no Push API, and a bundle that found a registration would pick web push.

**Source.** `src/runtime/firefox-compat-shim.js` `installServiceWorkerRegistration`; gates `SW_REGISTRATION_REF_RE` and `PUSH_MANAGER_REF_RE`. Commit `4473416`.

**Tests.** `test/shim-firefox-gaps.test.js`: "a background that was a service worker has the registration its bundle reads, unless the bundle would take it for web push".

### A9. The background's `location` is `/_generated_background_page.html`

**Firefox.** Chrome's background `location` is its worker script (`/sw.js`). Firefox's is the page it generates for `background.scripts`.

**Symptom.** A worker that holds a Web Lock named after its own `location.pathname` for as long as it runs takes the lock under a name no page waits on. Pages that watch that lock to learn the worker stopped never notice Firefox suspending the event page. Stylus reconnects this way.

**Workaround.** A lock name equal to the event page's path or URL is rewritten to the worker script's.

**Source.** `src/runtime/firefox-compat-shim.js` `installServiceWorkerLocks`; gate `LOCKS_REF_RE`. Commit `4473416`. `detectBackground` in the same file also relies on the generated path to tell the background from the add-on's other pages (`d8947c5`).

**Tests.** `test/shim-firefox-gaps.test.js`: "a lock the event page takes under its own location is taken under the worker script's".

### A10. An idle event page is suspended after 30 seconds

**Firefox.** The event page unloads after about 30 seconds without extension API activity. Chrome keeps an offscreen document until it is closed, keeps a worker alive while a `waitUntil` promise is pending, and owns `chrome.debugger` sessions itself.

**Symptom.** An offscreen document (audio playback, say) dies with its page, long work started from a page message is cut off, and emulated debugger sessions vanish.

**Workaround.** Anything that has to outlive the timeout calls `runtime.getPlatformInfo()` every 20 seconds, which resets the idle timer: the offscreen frame while it's open, a pending `waitUntil` promise, and any attached debugger session. Debugger sessions are also saved to `storage.session` and restored when the page wakes (H7).

**Source.** `src/runtime/firefox-compat-shim.js` `installOffscreen` (keep-alive timer, `d8947c5`) and `keepAliveUntil` (`4473416`); `src/runtime/cdp-emulation.js` `updateKeepAlive`, `CDP_KEEPALIVE_MS` (`c372485`).

**Tests.** `test/shim-offscreen.test.js`: "while a document is open the event page is kept from going idle". `test/shim-debugger.test.js`: "sessions survive the event page being suspended". The `waitUntil` keep-alive has no test.

### A11. `runtime.onInstalled` says `install` on every temporary load

**Firefox.** A temporary add-on gets `onInstalled` with `reason: "install"` and `temporary: true` each time it's loaded.

**Symptom.** An add-on loaded temporarily at every Firefox start opens its welcome page at every start.

**Workaround.** The background records the last version it was told about in its `localStorage` under `__viaduct_installed_version__`. On a temporary load, a repeat of the same version reaches listeners as `reason: "chrome_update"` (Chrome's reason for a browser update, after which extensions redo setup but welcome nobody), and a different version as `"update"` with `previousVersion`. Events without `temporary` pass unchanged. `removeListener` and `hasListener` still work through a `WeakMap` of wrappers.

The record only survives between loads when the profile keeps a removed add-on's storage and UUID (`extensions.webextensions.keepStorageOnUninstall` and `keepUuidOnUninstall`). lavaduct never sets those prefs itself. The Viaduct app relies on this behavior (see "Used by the Viaduct app" in `docs/design.md`).

**Source.** `src/runtime/firefox-compat-shim.js` `installOnInstalledRepeats`. Commit `2c96733`.

**Tests.** `test/shim-oninstalled.test.js`: "the first temporary load is an install, and later ones of the same version look like a browser update", "a temporary load of a new version is an update from the version before", "events of an add-on that isn't loaded temporarily pass unchanged", "a listener removed by the function it was added with stops getting the event".

---

## B. Manifest values Firefox refuses

Chrome ignores a lot of what it doesn't like in a manifest. Firefox validates against a schema and, for some keys, refuses the whole add-on over one bad value. See [[Manifest Transform]].

### B1. A `chrome-extension://` pattern in `web_accessible_resources`

**Firefox.** A `matches` entry such as `chrome-extension://<id>/*` fails the schema, and Firefox refuses the manifest. So does an `extension_ids` entry that isn't a `{GUID}` or `name@domain` (every Chrome ID), and an entry with neither `matches` nor `extension_ids`, which a Chrome entry carrying only `use_dynamic_url` becomes once that key is removed.

**Symptom.** DeepL wouldn't install in the October round.

**Workaround.** Such patterns and IDs are dropped, and an entry left matching nothing goes too. The add-on's own pages reach its files without being listed.

**Source.** `src/manifest/manifest.ts` `invalidResourceMatches`, `transformManifest`. Commits `a9d5aeb`, `405f4d2`, `55bb262`.

**Tests.** `test/manifest-transform.test.js`: "web_accessible_resources patterns Firefox refuses go, and so does an entry left matching nothing". `test/manifest-war-chrome-extension-ids.test.js`, `test/manifest-war-dynamic-url-only.test.js`.

### B2. An MV3 search engine's `favicon_url` given as a web address

**Firefox.** In MV3, `chrome_settings_overrides.search_provider.favicon_url` must be a file in the add-on (a strict relative URL). A web address makes Firefox refuse the manifest.

**Symptom.** DuckDuckGo Privacy Essentials wouldn't install in the October round.

**Workaround.** The key is removed for MV3; Firefox then uses the add-on's icon. MV2 and packaged icons are left alone.

**Source.** `src/manifest/manifest.ts` `remoteSearchFavicon`. Commit `a9d5aeb`.

**Tests.** `test/manifest-transform.test.js`: "an MV3 search engine's remote icon is removed, a packaged one and MV2's stay".

### B3. `author` written as an object

**Firefox.** Chrome accepts `"author": {"email": "..."}`. Firefox's schema wants a string and logs a manifest error. The add-ons that had one in the October round (Google Translate, Google Docs Offline, Google Keep, Privacy Badger) installed anyway.

**Symptom.** A manifest error on every load, and an author field Firefox can't show.

**Workaround.** `{email}` becomes that string; any other object is deleted.

**Source.** `src/manifest/manifest.ts` `transformManifest`. Commit `a9d5aeb`.

**Tests.** `test/manifest-transform.test.js`: "an author object becomes the string Firefox reads".

### B4. A content-script match pattern Firefox can't parse

**Firefox.** Its pattern grammar allows the schemes `http`, `https`, `ws`, `wss`, `ftp`, `file` and `*`, a `*` host only whole or as a leading `*.`, and requires a path. One bad pattern in `content_scripts` refuses the whole manifest; a bad host permission is only dropped with a warning.

**Symptom.** The add-on doesn't install, or a host permission silently grants nothing.

**Workaround.** `matchPatternError` checks every pattern. A bad content-script pattern is a blocking error (the run stops unless `--force`); bad host and API-permission patterns are removed. The page bridge copies `externally_connectable.matches` into `content_scripts`, and Chrome parses those with every scheme allowed and a port wildcard (`http://localhost:*/*`), so `bridgedMatches` drops a wildcard port and leaves out any other pattern Firefox refuses, with a note.

**Source.** `src/manifest/manifest.ts` `matchPatternError`, `analyzeManifest`, `transformManifest`; `src/runtime/oauth-bridge.ts` `bridgedMatches`. Commits `5ef7a71`, `4eac6af`.

**Tests.** `test/manifest-analysis.test.js`: "a content-script pattern Firefox can't parse blocks the conversion", "ws:// host permissions are valid in Firefox". `test/oauth-bridge-firefox-match-patterns.test.js`.

### B5. A `suggested_key` Firefox's shortcut rules reject

**Firefox.** Firefox validates shortcuts its own way (`ShortcutUtils.validate`): Ctrl and Command are one modifier, at most two modifiers, Shift alone isn't enough, F13 to F19 are user-only, and media keys may be bare. An invalid chord refuses the manifest.

**Symptom.** A command shortcut that Chrome accepted stops the add-on from loading.

**Workaround.** Only the invalid chord is dropped; the command stays, so the user can still bind it in about:addons.

**Source.** `src/manifest/manifest.ts` `shortcutError`, `invalidShortcuts`, `analyzeCommands`. Commit `5ef7a71`.

**Tests.** None.

### B6. A `sidebar_action` without a page

**Firefox.** `sidebar_action` requires `default_panel`.

**Symptom.** A Chrome `side_panel` with no `default_path` would produce a `sidebar_action` that Firefox rejects.

**Workaround.** No `sidebar_action` is written in that case.

**Source.** `src/manifest/manifest.ts` `transformManifest`. Commit `5ef7a71`.

**Tests.** `test/manifest-transform.test.js`: "a side_panel without a page gives no sidebar_action, which Firefox would reject".

### B7. Versions are one to four plain integers

**Firefox.** Firefox and AMO take a version of one to four integers, each at most nine digits, without leading zeros. Chrome tolerates `2.0-rc1`, `1.0.0.0.1` or `01.2`.

**Symptom.** A refused manifest, or a version AMO won't sign. A pre-release suffix turned into a fourth number would also sort above the release that follows it.

**Workaround.** `toFirefoxVersion` keeps the leading digits of each part, stops at the first part with a suffix, clamps parts to `999999999`, and falls back to `0.0.0`. The analyzer reports the replacement. `--addon-version` is checked against the same rules.

**Source.** `src/manifest/manifest.ts` `toFirefoxVersion`. Commit `5ef7a71`.

**Tests.** `test/manifest-version.test.js` (all six). `test/manifest-analysis.test.js`: "a version Firefox can't sign is reported with its replacement".

### B8. Empty lists Chrome accepts

**Firefox.** Its schema gives some lists `minItems: 1`, so `content_scripts[].exclude_matches: []` and `declarative_net_request.rule_resources: []` refuse the whole manifest ("Array requires at least 1 items"). Chrome accepts both.

**Symptom.** An add-on that wouldn't install over a key that does nothing.

**Workaround.** An empty `exclude_matches` is deleted, and an empty `rule_resources` deletes `declarative_net_request`; the permission alone still gives the API.

**Source.** `src/manifest/manifest.ts` `transformManifest`. Commits `dbf93b5`, `1caf389`.

**Tests.** `test/manifest-empty-exclude-matches.test.js`, `test/dnr-empty-rule-resources.test.js`.

### B9. Only the new tab page can be overridden

**Firefox.** Firefox's schema marks every `chrome_url_overrides` key but `newtab` unsupported, and an unsupported property refuses the whole manifest ("Property "history" is unsupported by Firefox").

**Symptom.** An add-on overriding `history` or `bookmarks` wouldn't install.

**Workaround.** Every other key is removed and reported as auto-fixed.

**Source.** `src/manifest/manifest.ts` `transformManifest`, `analyzeManifest`. Commit `053f6e1`.

**Tests.** `test/manifest-url-overrides-unsupported.test.js`.

### B10. A search engine URL must be https

**Firefox.** `chrome_settings_overrides.search_provider.search_url` and `suggest_url` must be `https` (or localhost), checked on the localized value; an `http` URL refuses the whole add-on. Chrome accepts `http`.

**Symptom.** The add-on doesn't install.

**Workaround.** The analyzer blocks with an error. Nothing rewrites the URL, since lavaduct can't know whether the server speaks https.

**Source.** `src/manifest/manifest.ts` `analyzeManifest`. Commit `6046f96`.

**Tests.** `test/manifest-search-provider-http.test.js`.

### B11. Sandbox pages get no `eval` without a sandbox policy

**Firefox.** Without a sandbox CSP in the manifest, Firefox applies `script-src 'self'` to `sandbox.pages`, so `eval` and inline scripts fail there. Chrome's default sandbox policy allows both. Measured in Firefox 159 for MV3 and MV2; Firefox takes Chrome's default in MV3 `content_security_policy.sandbox` and MV2 `sandbox.content_security_policy` without a warning.

**Symptom.** Zotero's translators failed with CSP `eval` refusals at `sandboxManager.js:73`.

**Workaround.** When sandbox pages are listed and no sandbox policy is, the transform writes Chrome's default in the place Firefox reads for the manifest version. An explicit policy is kept.

**Source.** `src/manifest/manifest.ts` `lacksSandboxCsp`, `CHROME_SANDBOX_CSP`, `transformManifest`. Commit `4ab5141`.

**Tests.** `test/manifest-sandbox-default-csp.test.js`, including live `eval` in Firefox for MV3 and MV2.

---

## C. Permissions

### C1. Permissions Firefox doesn't have

**Firefox.** `debugger`, `offscreen`, `sidePanel`, `favicon`, `identity.email`, `background` and the ChromeOS-only permissions don't exist in Firefox. Some others arrived late (`userScripts` in 136, `tabGroups` in 139, `publicSuffix` in 153).

**Symptom.** Firefox warns about unknown permissions, and the API behind them is missing.

**Workaround.** The analyzer removes permissions Firefox lacks: with a warning, or with an info note tagged shimmed when the shim covers the API (`SHIMMED_PERMISSIONS`: `debugger`, `favicon`, `identity.email`, `offscreen`, `sidePanel`). A permission newer than `--min-firefox` is kept and reported. The support data comes from `@mdn/browser-compat-data`; the shim and strip decisions are kept by hand.

**Source.** `src/manifest/manifest.ts` `analyzeManifest`; `src/manifest/compat-data.ts`; `scripts/gen-compat.mjs` writes `src/manifest/compat-generated.ts`. Commits `fda9450` (table), `5ef7a71` (transform), `c372485` (`debugger` becomes shimmed).

**Tests.** `test/manifest-analysis.test.js`: "a permission Firefox lacks is removed with a warning, a shimmed one is only noted", "a permission newer than --min-firefox is kept but reported". `test/manifest-compat-table.test.js`: "permissions Firefox lacks are stripped; ones it has are kept".

### C2. Some permissions belong in only one list

**Firefox.** Permissions Firefox grants without a prompt (`alarms`, `contextMenus`, `declarativeNetRequestWithHostAccess`, `dns`, `identity`, `storage`, `unlimitedStorage`) are ignored in `optional_permissions`, and `permissions.request()` for them throws. `declarativeNetRequest` is read from `permissions` only too, with a prompt at install. `userScripts` is the reverse: Firefox only grants it at runtime, so it is ignored in `permissions`.

**Symptom.** An optional `contextMenus` is silently missing, an optional `declarativeNetRequest` leaves `chrome.declarativeNetRequest` undefined, or a required `userScripts` is never granted.

**Workaround.** Each is moved to the list Firefox reads, and the report says "Moved" rather than "Removed".

**Source.** `INSTALL_TIME_PERMISSIONS`, `OPTIONAL_ONLY_PERMISSIONS` in `src/manifest/compat-data.ts`; the move in `transformManifest`; report wording in `summarizeManifestChanges` (`src/analyze/report.ts`). Commits `fda9450`, `5ef7a71`, `04ae2d4`, `e719c3b`.

**Tests.** `test/manifest-transform.test.js`: "permissions land where Firefox accepts them", "an optional list emptied by the move is removed". `test/manifest-analysis.test.js`: "optional permissions Firefox only grants at install are reported as moved". `test/report-summary.test.js`: "a permission the transform moves between lists is reported as moved, not removed". `test/manifest-optional-dnr-permission.test.js`.

### C3. A blocking `webRequest` listener needs `webRequestBlocking`

**Firefox.** Firefox still gives MV3 add-ons blocking `webRequest`, without a prompt, but throws when a `"blocking"` listener is registered without the `webRequestBlocking` permission. Chrome reserves blocking webRequest for policy-installed MV3 extensions, so store manifests never declare it.

**Symptom.** Code on a Firefox-only path registers a blocking listener and the exception stops the whole background script. LastPass's background died this way in the October round, on a branch that only runs on a `moz-extension://` origin.

**Workaround.** An MV3 add-on that declares `webRequest` also gets `webRequestBlocking`, in the same list.

**Source.** `src/manifest/manifest.ts` `transformManifest`. Commit `a9d5aeb`. Because Firefox honors blocking webRequest, `27a71a2` also dropped viaduct-cli's Safari error for blocking-webRequest ad blockers.

**Tests.** `test/manifest-transform.test.js`: "MV3 webRequest comes with webRequestBlocking, in the list webRequest is in". `test/analyze-scan.test.js`: "a blocking-webRequest ad blocker converts without a blocking issue".

### C4. A match pattern with a port never matches

**Firefox.** Firefox accepts `http://localhost:3000/*` but compares the port as part of the host name, so the pattern matches nothing. It has no port wildcard either: Chrome's `http://localhost:*/*` fails its grammar, while a pattern without a port matches every port.

**Symptom.** A content script or host grant silently never applies. A port wildcard blocked the conversion in a content script, and removed the host permission it was in.

**Workaround.** A concrete port gets a warning that suggests the pattern without its port; the conversion doesn't drop it. A port wildcard is dropped everywhere patterns appear (`withoutPortWildcard`), which keeps its meaning.

**Source.** `src/manifest/manifest.ts` `portIssue`, `withoutPortWildcard`. Commits `5ef7a71`, `1d3fc44`.

**Tests.** `test/manifest-analysis.test.js`: "a pattern with a port is called out, since Firefox never matches it". `test/manifest-port-wildcard.test.js`.

### C5. `incognito: "split"`

**Firefox.** Firefox has one background for normal and private windows and doesn't support `split`. It falls back to `not_allowed`.

**Symptom.** The add-on would never run in private windows.

**Workaround.** The key is deleted (giving `spanning`), with a warning.

**Source.** `src/manifest/manifest.ts` `analyzeManifest`, `transformManifest`. Commit `5ef7a71`.

**Tests.** `test/manifest-analysis.test.js`: "incognito split is reported as removed".

---

## D. Origins and IDs

A Firefox add-on's pages live at `moz-extension://<uuid>`, where the UUID is random per install. `runtime.id` is the gecko ID from the manifest, which looks like `<chromeId>.<salt>@lavaduct` for a converted add-on. Neither matches anything a Chrome extension hardcodes.

### D1. `chrome-extension:` literals never match a Firefox page

**Firefox.** Every extension page is `moz-extension:`.

**Symptom.** Checks like `sender.url.startsWith("chrome-extension://")` are always false, so "is this message from my own page?" refuses every popup or options request. The code comment cites Tampermonkey's blank popup, which was observed in Safari.

**Workaround.** The scheme token is swapped to `moz-extension:` in staged scripts. A URL with a concrete host (`chrome-extension://<id>/...`, or `chrome-extension://${id}/...`) is left alone, because those are usually OAuth redirect URIs registered verbatim with a provider; rewriting one turns a working login into "redirect URI not supported". Wildcard hosts are still rewritten.

**Source.** `src/input/stage.ts` `rewriteChromeSchemeLiterals`. Inherited from viaduct-cli, retargeted from `safari-web-extension:` in `bf53fd0`.

**Tests.** `test/input-stage.test.js`: "chrome-extension: scheme literals become moz-extension:", "a concrete-host OAuth redirect URI is left alone".

### D2. `__MSG_@@extension_id__` URLs keep the Chrome scheme

**Firefox.** Firefox substitutes the add-on's UUID for the placeholder, but a CSS URL written as `chrome-extension://__MSG_@@extension_id__/font.woff2` keeps a scheme Firefox can't load.

**Symptom.** Web fonts and images behind such URLs fail. The comment counts Cloaked losing 18 fonts on each page, a Safari measurement.

**Workaround.** The scheme in front of the placeholder becomes `moz-extension:` in `.js`, `.mjs`, `.css` and `.html` files.

**Source.** `src/input/stage.ts` `rewriteExtensionIdPlaceholderUrls`. Inherited, retargeted in `bf53fd0`.

**Tests.** `test/input-stage.test.js`: "chrome-extension: scheme literals become moz-extension:" (its `content.css` case).

### D3. `runtime.id` isn't the host in the add-on's URLs

**Firefox.** In Chrome, `chrome-extension://${chrome.runtime.id}/` is the extension's origin. In Firefox, `runtime.id` is the gecko ID, which isn't the UUID in the page URL and even contains regex metacharacters.

**Symptom.** Three idioms break. A port router matching `new RegExp(runtime.id + "/popup")` never matches. An origin rebuilt from `runtime.id` never equals the sender's, so a background that only initializes "its own" UI ignores the popup. A tab opened at `chrome-extension://${id}/page.html` is dead. The comments name Grammarly, MetaMask ("Background initialization timeout") and Salesforce Inspector; all three were observed in Safari.

**Workaround.** The RegExp prefix is dropped, the origin becomes `new URL(runtime.getURL("/")).origin`, and the self-page URL becomes `runtime.getURL(path)`.

**Source.** `src/input/stage.ts` `rewriteRuntimeIdUrlMatchers`, `rewriteExtensionOriginFromRuntimeId`, `rewriteSelfPageExtensionUrls`. Inherited from viaduct-cli; reworded for Firefox in `bf53fd0`.

**Tests.** `test/input-stage.test.js`: "self-page URLs built from runtime.id go through runtime.getURL". The other two rewrites have no test.

### D4. Backends that allow the extension by its Chrome origin

**Firefox.** Requests from the add-on carry `Origin: moz-extension://<uuid>`. Some servers allow an extension by its `chrome-extension://<id>` origin and refuse anything else.

**Symptom.** Claude in Chrome's bridge WebSocket (`wss://bridge.claudeusercontent.com`) answered the Firefox handshake with 403.

**Workaround.** When the Chrome ID is known, the background adds a session DNR rule that sets `Origin` to `chrome-extension://<chromeId>` on the add-on's own requests (`initiatorDomains` is its own host) to the hosts its CSP `connect-src` names, for WebSocket, XHR and "other" requests.

**Source.** `src/runtime/firefox-compat-shim.js` `installBackendOrigin`, `BACKEND_ORIGIN_RULE_ID`; hosts from `backendHosts` in `src/runtime/shim.ts`. Commit `c372485`.

**Tests.** `test/shim-backend-origin.test.js`: "the backends are the hosts the add-on's CSP lets its pages connect to", "the background sets the Chrome origin on the add-on's own requests to them".

### D5. Hardcoded `chrome-extension://<id>/` URLs

**Firefox.** The host is a random UUID per install, so a Chrome ID in a URL host never resolves.

**Symptom.** A `fetch` or link to `chrome-extension://<32 letters>/...` fails.

**Workaround.** A warning, once per extension. These can't be rewritten safely (see D1 on OAuth redirect URIs).

**Source.** `src/analyze/analyze.ts` `HARDCODED_EXT_URL_RE`. Inherited from viaduct-cli; reworded for Firefox in `27a71a2`.

**Tests.** `test/analyze-scan.test.js`: "hardcoded extension ids and chrome:// pages are flagged, bare chrome:// prefix checks are not".

### D6. `tabs.create` refuses `chrome://` URLs

**Firefox.** `tabs.create`, `tabs.update` and `windows.create` reject a `chrome://` URL with "Illegal URL". Firefox's own pages live under `about:`.

**Symptom.** "Open a new tab" through `chrome://newtab` fails and nothing opens. Links to `chrome://extensions/shortcuts` or `chrome://settings` fail too.

**Workaround.** For a bundle that names `chrome://newtab`, the shim removes that URL from the call, and Firefox opens its own new tab page. Other `chrome://` pages get an analyzer warning; for the shortcuts page it suggests `commands.openShortcutSettings()` (Firefox 137 and later).

**Source.** `src/runtime/firefox-compat-shim.js` `installNewTabUrls`, gate `NEW_TAB_REF_RE` (`c372485`); analyzer checks in `src/analyze/analyze.ts` (`27a71a2`, new-tab note in `64632d6`).

**Tests.** `test/analyze-scan.test.js`: "hardcoded extension ids and chrome:// pages are flagged, bare chrome:// prefix checks are not". The shim's new-tab rewrite has no test.

### D7. Firefox's user agent has no `Chrome/` token

**Firefox.** The UA string has no `Chrome/NN`.

**Symptom.** Code that parses the Chrome version out of the UA gets null, and whatever it builds from the number breaks.

**Workaround.** An analyzer warning. The shim doesn't spoof the UA.

**Source.** `src/analyze/analyze.ts` `UA_CHROME_SNIFF_RE`. Inherited; reworded in `27a71a2`.

**Tests.** None.

---

## E. Messaging

### E1. `externally_connectable` doesn't exist in Firefox

**Firefox.** Firefox ignores the key (it only warns). A web page gets no `chrome.runtime`, so `chrome.runtime.sendMessage(<id>, msg)` from a listed site is undefined.

**Symptom.** Sites the extension cooperates with can't reach it: sign-in hand-offs, site integrations, claude.ai talking to Claude in Chrome.

**Workaround.** A page-world script on the listed sites defines `chrome.runtime.sendMessage` in both call shapes, with `runtime.lastError` set only while a callback runs. It runs in every frame, as Chrome's does. `runtime.connect` from those pages returns a port that never connects. With the Chrome ID known, a message addressed to another extension's ID fails the way Chrome's does when no such extension is installed. `--no-oauth-bridge` turns it all off.

**Source.** `src/runtime/oauth-bridge.ts` `applyOAuthBridge`; `src/templates/page-bridge.js`. Commit `4964200`; every frame and the foreign-ID failure in `c9265c8`.

**Tests.** `test/oauth-bridge.test.js`: "bridging a service-worker extension: relay and page scripts in every frame of the matched pages, receiver ahead of the worker", "a matched page messages the extension's onMessageExternal listener and gets its answer", "a message for another extension fails the way Chrome's does when none is installed".

### E2. `runtime.onMessageExternal` only fires for other add-ons

**Firefox.** Firefox delivers `onMessageExternal` for messages from other add-ons, never from web pages.

**Symptom.** Even a relayed message wouldn't reach the extension's `onMessageExternal` handler.

**Workaround.** A receiver loads ahead of the extension's background code and records `onMessageExternal` listeners as they're added, while leaving them registered natively. Page messages arrive on a dedicated `__pageBridge` port; the receiver calls the recorded listeners with a Chrome-shaped web-page sender (`url`, `origin`, `tab`, `frameId`, no `id`) and honors Chrome's `sendResponse`, `return true` and promise conventions.

**Source.** `src/templates/page-bridge-bg.js`; load order in `wireReceiver` (`src/runtime/oauth-bridge.ts`). Commit `4964200`.

**Tests.** `test/oauth-bridge.test.js`: "promise-returning listeners answer the page's promise", "the receiver leaves the extension's own ports alone", "a background page gets the receiver as its first script".

### E3. Two things that rule out the obvious relay

**Firefox.** A `window.postMessage` sent by a content script arrives with no `source` and an empty `origin`, so the receiving side can't check it. And when several `runtime.onMessage` listeners exist, the first one to return a promise answers, and an extension's `async` listeners return a promise for every message.

**Symptom.** A `postMessage` relay would accept spoofed messages from any frame. A `runtime.sendMessage` relay would usually get `undefined` back from the extension's own async `onMessage` listener instead of the real answer.

**Workaround.** Page and relay exchange JSON strings through `CustomEvent`s on a channel name derived per add-on, and the relay opens its own `runtime.connect` port for each request.

**Source.** `src/templates/page-bridge.js`, `src/templates/page-bridge-cs.js`. Commit `4964200`.

**Tests.** `test/oauth-bridge.test.js`: "an async onMessage listener in the extension can't swallow the page's answer".

### E4. Every page of the add-on hears every runtime message

**Firefox.** The shim's own pieces (the sidebar page, the debugger client) talk to the background over runtime messages, and every page of the add-on, the extension's listeners included, hears them.

**Symptom.** The extension's `onMessage` handlers would receive, and might answer, the shim's internal traffic.

**Workaround.** `onMessage.addListener`, `removeListener` and `hasListener` are wrapped so the extension's listeners never see a message carrying one of the shim's keys. The shim's own listener sits underneath on the native event.

**Source.** `src/runtime/firefox-compat-shim.js` `hideInternalMessages`, `wrapMessageEvent`, `isInternalMessage`. Commit `332d83b`, which moved it out of `cdp-emulation.js` for the whole shim.

**Tests.** `test/shim-sidepanel.test.js`: "the background answers with what a click on the toolbar button does, unseen by the add-on's own listeners". `test/shim-debugger.test.js`: "a side panel drives the background's sessions and hears their events".

### E5. `chrome` and `browser` are separate objects in MV2 pages

**Firefox.** In MV2 extension pages `chrome` (callbacks) and `browser` (promises) are different objects; everywhere else they're one. A listener on either namespace's `onMessage` hears every message.

**Symptom.** A member defined on one namespace would be missing from the other, and an internal listener added to both would handle each message twice.

**Workaround.** Every shim target goes through a `namespaces` list, and `hideInternalMessages` adds its listener to one namespace only.

**Source.** `src/runtime/firefox-compat-shim.js` (`namespaces`, `d8947c5`; single listener, `332d83b`).

**Tests.** None with separate objects; `test/shim-sandbox.js` passes one object as both.

### E6. `runtime.lastError` can't be assigned

**Firefox.** `runtime.lastError` is a getter with no setter.

**Symptom.** The shim's emulated APIs couldn't report failures to callback-style callers the way Chrome does.

**Workaround.** `withLastError` redefines the property only while the callback runs, then restores Firefox's descriptor.

**Source.** `src/runtime/firefox-compat-shim.js` `withLastError`, `respond`. Commit `d8947c5`.

**Tests.** `test/shim-identity.test.js`: "a refused grant rejects, and a callback sees runtime.lastError only while it runs". `test/shim-debugger.test.js`: "callback callers get runtime.lastError with Chrome's messages, and it is cleared afterwards".

### E7. Content scripts share one sandbox per add-on

**Firefox.** The shim is listed first in every `content_scripts` entry, and each matching entry evaluates it again in the same sandbox.

**Symptom.** Wrappers would be installed twice: `fetch` wrapped in its own wrapper, `onMessage` filtered twice.

**Workaround.** An install-once flag on the global (`__firefoxCompatShim`).

**Source.** `src/runtime/firefox-compat-shim.js`. Commit `d8947c5`.

**Tests.** None.

### E8. `port.postMessage` throws on a function

**Firefox.** Ports structured-clone their messages, and a function in the message throws `DataCloneError: Function object could not be cloned.` Chrome serializes a web page's answer as JSON, so a function simply drops out.

**Symptom.** An `onMessageExternal` listener answering `{ ok: true, f() {} }` never reached the page; the receiver swallowed the error and the page got "No response from the extension." after 30 seconds.

**Workaround.** The page bridge's receiver sends the answer through `JSON.stringify`, and an answer JSON can't hold fails at once with an error.

**Source.** `src/templates/page-bridge-bg.js`, `src/templates/page-bridge-cs.js`. Commit `3c66dfd`.

**Tests.** `test/page-bridge-json-response.test.js`.

### E9. A relay's port reaches the extension's `onConnect` listeners

**Firefox.** The page bridge relays a web page's message over a `runtime.connect` port, and every `runtime.onConnect` listener in the background hears that port. In Chrome a web page's message never reaches `onConnect`, so an extension's listener may keep one port per tab or disconnect names it doesn't know.

**Symptom.** A listener that disconnected unknown ports cost the page its answer ("The extension closed the connection without answering."); one keyed by tab replaced its content script's port with the relay's.

**Workaround.** The receiver wraps `onConnect.addListener` so the extension's listeners skip `__pageBridge` ports, with `removeListener` and `hasListener` mapped to the extension's own functions.

**Source.** `src/templates/page-bridge-bg.js` `hideRelayPorts`. Commit `449b3aa`.

**Tests.** `test/firefox-page-bridge-onconnect.test.js`.

---

## F. APIs Firefox lacks or answers differently

See [[Runtime Shim]] for how each part is gated. Most parts are only emitted for an add-on whose code uses the API.

### F1. No `chrome.offscreen`

**Firefox.** No offscreen API. Firefox's event page is a document with a DOM, though, which a worker isn't.

**Symptom.** `chrome.offscreen.createDocument` throws.

**Workaround.** The offscreen document becomes a hidden `<iframe>` in the background page, one at a time. It's an extension page in its own right, so it has the API and receives runtime messages natively. Its URL is recorded in `storage.session` so that any page can answer `runtime.getContexts` (F6).

**Source.** `src/runtime/firefox-compat-shim.js` `installOffscreen` (`d8947c5`), `recordOffscreen` (`4473416`).

**Tests.** `test/shim-offscreen.test.js`: "createDocument loads the page in a hidden iframe and resolves once it has loaded", "only one offscreen document at a time, and closing removes it", "offscreen exists only in the background page".

### F2. `identity` has only `getRedirectURL` and `launchWebAuthFlow`

**Firefox.** No `getAuthToken`, `removeCachedAuthToken`, `clearAllCachedAuthTokens`, `getProfileUserInfo` or `onSignInChanged`, and no signed-in browser account. Separately, `runtime.getManifest()` leaves out keys Firefox doesn't know, `oauth2` among them.

**Symptom.** Google sign-in through `getAuthToken` throws; the client ID can't be found even with a polyfill.

**Workaround.** `getAuthToken` runs Google's OAuth flow through `launchWebAuthFlow` with Firefox's loopback redirect (`http://127.0.0.1/mozoauth2/<id>`), sending `prompt=none` when the call isn't interactive. Tokens are cached in `storage.session`, so the cache survives the event page being suspended. The client ID and scopes come from fetching the packaged `manifest.json`. `onSignInChanged` exists and never fires.

**Source.** `src/runtime/firefox-compat-shim.js` `installIdentity`, `loopbackRedirect`, `oauthConfig`. Commit `d8947c5`.

**Tests.** `test/shim-identity.test.js`: all eight, including "getAuthToken runs Google's flow through the loopback redirect with the manifest's client and scopes" and "the token cache survives the event page being suspended".

### F3. Favicon URLs

**Firefox.** `chrome://favicon/<url>` (MV2, and `favicon2`) is blocked, and `<extension>/_favicon/?pageUrl=` (MV3) is a missing file.

**Symptom.** Broken icons in tab and bookmark managers, and failing `fetch` calls.

**Workaround.** For an add-on that uses these URLs, `fetch` is wrapped to answer with the open tab's `favIconUrl`, then the site's `/favicon.ico`, then a built-in globe. `<img>` elements get the globe at once and the first real icon that loads; a `MutationObserver` covers extension pages and an `error` listener covers images a content script put into a web page.

**Source.** `src/runtime/firefox-compat-shim.js` `installFavicon`, `faviconPage`, `fixImage`; gate `FAVICON_REF_RE`. Commit `d8947c5`.

**Tests.** `test/shim-favicon.test.js`: all nine.

### F4. Chrome's enum objects

**Firefox.** Firefox builds enum objects only for the types its schemas name, keyed by the upper-cased value. Its `declarativeNetRequest` has no `RuleActionType`, `HeaderOperation`, `RequestMethod` or `DomainType`, and spells `UnsupportedRegexReason` keys `SYNTAXERROR` where Chrome has `SYNTAX_ERROR`. `identity.AccountStatus` and `storage.AccessLevel` are missing too.

**Symptom.** `{ type: chrome.declarativeNetRequest.RuleActionType.MODIFY_HEADERS }` throws before the rule gets anywhere. Claude in Chrome builds rules this way while answering its side panel's claude.ai frame, which then showed "Can't reach the Claude extension". Google Keep failed on `identity.AccountStatus` in the October round.

**Workaround.** Missing objects are defined from a table of Chrome's values; existing ones keep Firefox's keys and gain Chrome's spellings.

**Source.** `src/runtime/firefox-compat-shim.js` `CHROME_ENUMS`, `chromeEnumKey`, `installEnums`. Commit `5fa69a9`; the identity and storage enums in `4473416`.

**Tests.** `test/shim-enums.test.js`: all three. `test/shim-firefox-gaps.test.js`: "identity.AccountStatus exists where Firefox has identity". Live: `test/firefox-framed-site.test.js` builds its rule from the enums.

### F5. `storage.session.setAccessLevel` and `storage.managed`

**Firefox.** The session area has no `setAccessLevel` and is never open to content scripts. `storage.managed.get()` with no enterprise policy rejects with "Managed storage manifest not found", where Chrome answers like an empty area.

**Symptom.** Code that waits on `setAccessLevel`'s callback waits forever; Grammarly's background hung on it in the October round. Code reading an optional managed setting takes its error path.

**Workaround.** `setAccessLevel` settles (content scripts still get no session storage). `storage.managed.get()` turns that one error into `{}` or the defaults it was passed; other errors still reject. The defaults part was a fix in the same round, after Auto Tab Discard read an undefined setting from a bare `{}`.

**Source.** `src/runtime/firefox-compat-shim.js` `installSessionAccessLevel`, `installManagedStorage`. Commit `4473416`.

**Tests.** `test/shim-firefox-gaps.test.js`: "storage.session.setAccessLevel settles, so code waiting on it carries on", "storage.managed.get() without a policy answers like an empty area, as Chrome's does; other failures still fail".

### F6. `runtime.getContexts` refuses `OFFSCREEN_DOCUMENT`

**Firefox.** Firefox's context types are `BACKGROUND`, `POPUP`, `SIDE_PANEL` and `TAB`, and a filter that names `OFFSCREEN_DOCUMENT` is refused. Its `runtime.ContextType` object has no `OFFSCREEN_DOCUMENT` member either, so a filter built from Chrome's enum reaches Firefox as `[undefined]` ("Expected string instead of undefined"). `storage.session` exists only for an add-on with the `storage` permission.

**Symptom.** Code asking whether its offscreen document exists throws. Volume Master did in the October round, and Speechify in the November one, through `ContextType.OFFSCREEN_DOCUMENT`. In an add-on without the `storage` permission the shim's own answer threw too.

**Workaround.** The type is taken out of the filter before Firefox sees it, and a matching context is added back from the URL the offscreen emulation recorded (F1): in `storage.session`, or in `localStorage` without the permission, while the background answers from memory. The wrapper also gives `runtime.ContextType` the member it lacks.

**Source.** `src/runtime/firefox-compat-shim.js` `installGetContexts`, `recordedOffscreen`. Commits `4473416`, `6b34341`, `13ab7b0`.

**Tests.** `test/shim-firefox-gaps.test.js`: "runtime.getContexts answers OFFSCREEN_DOCUMENT from the offscreen emulation", "the offscreen emulation records its document for the add-on's other pages". `test/shim-offscreen-without-storage.test.js`, `test/shim-getcontexts-offscreen-enum.test.js`, `test/shim-getcontexts-incognito.test.js`.

### F7. User scripts: a runtime-only grant and a reduced world

**Firefox.** Firefox grants `userScripts` only at runtime (in about:addons, or through `permissions.request`), and only then defines `runtime.onUserScriptMessage` and `onUserScriptConnect`. Chrome grants it at install, so those events exist from the background's first line. Firefox's `USER_SCRIPT` world also gets only `runtime.sendMessage` and `runtime.connect`, where Chrome's has `id`, `lastError`, `onMessage` and `onConnect` too.

**Symptom.** A background that adds user-script listeners at startup throws or misses them for the session. Tampermonkey's `content.js` reads `chrome.runtime.id` as it loads and failed there.

**Workaround.** Stand-in events collect listeners until `permissions.onAdded` reports `userScripts`, then move them onto Firefox's events. Every script registered for the `USER_SCRIPT` world gets a first code entry that gives its `chrome.runtime` Chrome's `id` and inert `onMessage` and `onConnect`; `getScripts` leaves that entry out. The user still has to grant the permission once (see [[Limitations and FAQ]]).

**Source.** `src/runtime/firefox-compat-shim.js` `installUserScriptEvents`, `userScriptWorldPrelude`, `wrapUserScripts`. Commit `4473416`.

**Tests.** `test/shim-firefox-gaps.test.js`: "user script events wait for Firefox's runtime grant, and keep the listeners added before it", "user scripts get Chrome's runtime.id in their world, and getScripts hides how", "an add-on that never asks for userScripts gets no stand-in events".

### F8. `permissions.*` throws on a permission name Firefox doesn't know

**Firefox.** `permissions.contains`, `request` and `remove` throw synchronously, in promise and callback form, when the list names a permission Firefox lacks (`offscreen`, `sidePanel`, `debugger` and the rest of C1). Chrome answers `true` for a permission its manifest granted.

**Symptom.** Speechify checks `permissions.contains({ permissions: ["offscreen"] })` before creating its offscreen document; the throw meant the document was never created, and every message to it failed with "Receiving end does not exist", about 2,000 in seconds.

**Workaround.** The shim answers for every permission the transform removed: `true` when the Chrome manifest asked for it and the shim emulates it, else `false`. Other names go to Firefox, and `getAll` lists the emulated ones.

**Source.** `src/runtime/firefox-compat-shim.js` `installPermissions`; `src/runtime/shim.ts` `permissionAnswers`; `declaredPermissions` from `src/convert.ts`. Commit `d809d50`.

**Tests.** `test/shim-permissions-removed.test.js`.

### F9. webRequest refuses `"extraHeaders"`, and `onErrorOccurred` any third argument

**Firefox.** Firefox shows every header without asking, has no `"extraHeaders"` value, and refuses a listener whose extra-info spec names it (`Invalid enumeration value "extraHeaders"`). Chrome needs it for headers such as `Cookie` and `Referer`. Separately, `onErrorOccurred.addListener` refuses any third argument, even `undefined` or `[]`, where `onCompleted` takes `[]`. Measured in Firefox 159.

**Symptom.** AdGuard's filtering engine never started ("Cannot be started"): it adds `"extraHeaders"` unconditionally for `onResponseStarted`, and registers every event through one helper that passes a spec, `undefined` for `onErrorOccurred`.

**Workaround.** The shim drops `"extraHeaders"` from the spec and leaves out a spec that is missing or empty.

**Source.** `src/runtime/firefox-compat-shim.js` `installWebRequestExtraHeaders`. Commits `2156217`, `82860d9`.

**Tests.** `test/shim-webrequest-extraheaders.test.js`, `test/shim-webrequest-empty-spec.test.js`.

### F10. Messages are structured-cloned, not sent as JSON

**Firefox.** Extension messages go through structured clone, which fails on a `URL` or a function. Chrome serializes them as JSON (a `URL` becomes its string, a function drops out). Per entry point, in Firefox 159: `runtime.sendMessage` and `tabs.sendMessage` reject with `DataCloneError`, or call back with it as `lastError`; `Port.postMessage` throws it; an answer through `sendResponse` or a listener's promise fails silently, and the sender gets "Receiving end does not exist." The page bridge's port hits the same (E8).

**Symptom.** Speechify's `tabs.sendMessage` with a `URL` in the message failed with "URL object could not be cloned".

**Workaround.** The shim keeps Firefox's clone for anything it can clone and, on a clone error, sends the message's JSON copy instead. Answers are checked with `structuredClone` before they go. Native messaging is left alone.

**Source.** `src/runtime/firefox-compat-shim.js` `installMessageJsonFallback`. Commit `39a4079`.

**Tests.** `test/shim-message-json-fallback.test.js`.

### F11. Sandbox pages have no `chrome` at all

**Firefox.** A manifest sandbox page gets no extension API and no `chrome` global. Chrome defines `window.chrome` on every page; in a sandbox page it holds no extension APIs.

**Symptom.** Zotero's sandbox page runs `browser-polyfill.js`, which threw `ReferenceError: chrome is not defined`.

**Workaround.** In a `moz-extension:` page with neither `chrome` nor `browser`, the shim defines an empty `chrome` object.

**Source.** `src/runtime/firefox-compat-shim.js`. Commit `07b88a6`.

**Tests.** `test/shim-sandbox-page-chrome.test.js`.

---

## G. Side panel to sidebar

Firefox has no side panel. It has a sidebar: one per window, opened by the user or from a user action, and shown across every tab of that window. See [[Runtime Shim]].

### G1. The sidebar opens at install, and has to be declared

**Firefox.** A `sidebar_action` opens the sidebar when the add-on is installed, which Chrome's side panel never does. The sidebar page has to be in the manifest.

**Symptom.** The sidebar pops open on install. An extension that never declares `side_panel` and sets its page only through `chrome.sidePanel.setOptions({ path })`, as Claude in Chrome does, would get no sidebar at all.

**Workaround.** The page from `side_panel.default_path`, or the one a bundle passes to `setOptions`, becomes `sidebar_action.default_panel` with `open_at_install: false`. An author's own `sidebar_action` is kept as written.

**Source.** `src/manifest/manifest.ts` `transformManifest` (`5ef7a71`); `src/runtime/shim.ts` `derivePanelPage` (`c372485`), wired into the manifest in `3207f90`.

**Tests.** `test/manifest-transform.test.js`: "an MV3 side-panel extension gets a gecko block and a sidebar that stays closed at install", "a panel the code opens through chrome.sidePanel gets a sidebar even without side_panel", "an existing sidebar_action is kept as the author wrote it". `test/shim-panel-query.test.js`: "the page a bundle passes to sidePanel.setOptions becomes the sidebar page".

### G2. No `chrome.sidePanel`, no enable switch

**Firefox.** Only `sidebarAction` exists. It has no `enabled` flag and no per-tab options, and without a `sidebar_action` there's no sidebar to show.

**Symptom.** `chrome.sidePanel.*` is undefined.

**Workaround.** The shim defines `sidePanel` on extension pages. The enabled flag, default path and behavior live in `localStorage`; per-tab options in memory. Without a `sidebar_action` the panel opens in a popup window.

**Source.** `src/runtime/firefox-compat-shim.js` `installSidePanel`. Commit `d8947c5`.

**Tests.** `test/shim-sidepanel.test.js`: "a panel disabled for a tab refuses to open there", "without a sidebar_action the panel opens as a popup window", "content scripts get no sidePanel", "members Firefox already provides are never replaced".

### G3. `sidebarAction.open()` needs a user action

**Firefox.** `open()` only works inside a user-input handler ("sidebarAction.open may only be called from a user input handler"). Outside one it's refused even when the sidebar is already open, where Chrome's `open()` succeeds.

**Symptom.** Any `await` before the call loses the user action, so the sidebar never opens. Code that calls `open()` while the panel is showing gets an error.

**Workaround.** `showPanel` calls `sidebarAction.open()` before anything is awaited. If Firefox refuses, it asks `sidebarAction.isOpen` for the window and succeeds when the sidebar is already open.

**Source.** `src/runtime/firefox-compat-shim.js` `showPanel`, `isOpenIn`. Commits `d8947c5` (synchronous call), `332d83b` (fallback).

**Tests.** `test/shim-sidepanel.test.js`: "sidePanel.open() calls sidebarAction.open before returning", "open() succeeds outside a user action when the sidebar is already open, as in Chrome".

### G4. No `openPanelOnActionClick`

**Firefox.** `sidebarAction` has nothing like `setPanelBehavior`, and an event page woken by a toolbar click doesn't run the extension's `setPanelBehavior` call again.

**Symptom.** After the background has been suspended once, the toolbar button stops opening the panel.

**Workaround.** The behavior is saved in `localStorage`, and a startup listener on `action.onClicked` toggles the sidebar synchronously whenever it's on.

**Source.** `src/runtime/firefox-compat-shim.js` `listenForActionClicks`, `toggleOnClick`. Commit `d8947c5`.

**Tests.** `test/shim-sidepanel.test.js`: "openPanelOnActionClick toggles the sidebar on an action click, also after the background restarts".

### G5. The sidebar shows the default page on tabs without a panel

**Firefox.** The sidebar stays open across a window's tabs. On a tab without a panel of its own it shows the `sidebar_action` page: after a tab switch, and when the user opens it from Firefox's sidebar menu. A per-tab panel set with `setPanel({ tabId })` is also swapped out on a tab switch, which reloads the page. Chrome shows nothing on tabs the extension gave no panel.

**Symptom.** Claude in Chrome gives each tab its own panel (`setOptions({ tabId, path: "sidepanel.html?tabId=..." })`) and the page reads its tab from the URL. In the sidebar's default page it found no tab, and its browser tools answered "No tab available".

**Workaround.** Only for an add-on that declares no default panel: the panel each tab was given is recorded in `storage.session`. When the sidebar page loads on a tab that has one, it is pinned for the whole window (`setPanel({ windowId })`) so it stays put across tab switches. On a tab without one, the page asks the background, which runs the extension's own `action.onClicked` listeners for that tab, exactly what a toolbar click would do. The request travels as an internal message the extension never sees (E4). The pin waits on two lookups, the window's active tab and then its record, so a tab switch in the first moments after the page loads still shows the default page, and that page asks for a panel for the new tab.

**Source.** `src/runtime/firefox-compat-shim.js` `settleSidebar`, `rememberTabPanel`, `tabPanel`, `recordActionListeners`; `noDefaultPanel` from `src/convert.ts`. Commit `332d83b`.

**Tests.** `test/shim-sidepanel.test.js`: "a tab's panel stays in the sidebar for the window's other tabs", "a sidebar that comes up on a tab without a panel asks the background to give it one", "an add-on with a panel for all tabs keeps Firefox's behaviour". In a real Firefox: `test/firefox-sidebar-tab.test.js` "the sidebar's page keeps the tab its panel belongs to, wherever Firefox opens it".

### G6. The panel's docked form, and `getPanel` URLs

**Firefox.** `sidebarAction.getPanel` answers with an absolute `moz-extension://` URL, including whatever query the converter put on `default_panel`. Some panels have a docked form that embeds something only Chrome can frame, plus a window form (chosen by a query such as `mode=window`) that works in Firefox's sidebar.

**Symptom.** Without the query, the sidebar shows the docked form. `getOptions` would report URLs and queries the extension never set.

**Workaround.** The window-mode query is derived from the `windows.create({ url })` calls the extension makes for its own panel page, only when they all agree (`--panel-query` overrides it). It goes on `default_panel`, and on panel paths set at runtime that don't set those keys themselves. `getOptions` answers with the path the extension set.

**Source.** `src/runtime/shim.ts` `derivePanelWindowQuery` (inherited from viaduct-cli; Firefox wording in `80cda35`); `src/runtime/firefox-compat-shim.js` `withPanelQuery`, `reportedPath` (`c372485`, passed in from `convert.ts` by `3207f90`).

**Tests.** `test/shim-panel-query.test.js`: "the window-mode head is derived; dynamic tails and a permission popup are not" and five more. `test/shim-sidepanel.test.js`: "a panel path set at runtime carries the window-mode query, without overriding a key the path sets".

### G7. No sidebar open or close events

**Firefox.** `sidebarAction` reports neither, and has no way to read which side the sidebar is on.

**Symptom.** `sidePanel.onOpened`, `onClosed` and `getLayout` would be undefined.

**Workaround.** The sidebar page announces itself through a `localStorage` key on load and on `pagehide`, and the add-on's other pages turn the `storage` event into `onOpened` and `onClosed`. A suspended background misses them. `getLayout` always answers `{ side: "left" }`.

**Source.** `src/runtime/firefox-compat-shim.js` `installSidePanel`. Commit `d8947c5`.

**Tests.** None.

---

## H. chrome.debugger

Firefox gives add-ons no DevTools protocol. Claude in Chrome drives tabs entirely through `chrome.debugger`, so lavaduct emulates the commands extensions use on top of `scripting`, `tabs`, `webNavigation` and `webRequest`. The emulation lives in `src/runtime/cdp-emulation.js` and is spliced into the shim only for an add-on that needs it. Everything here arrived in `c372485`, with the manifest side in `3207f90`.

### H1. No `chrome.debugger`, and no permission for it

**Firefox.** No API and no `debugger` permission. In Chrome the permission alone reaches every tab.

**Symptom.** `chrome.debugger` is undefined; Claude in Chrome's background crashed on `chrome.debugger.onEvent` at startup.

**Workaround.** `usesDebugger` turns the emulation on when the manifest declares `debugger` or the code calls the API. The transform then adds `scripting`, `tabs`, `webNavigation` and `webRequest` (optional ones become required), adds `<all_urls>` site access, and removes `debugger`; the report says so. The API is defined only on extension pages; errors use Chrome's wording.

**Source.** `src/runtime/shim.ts` `usesDebugger`, `DEBUGGER_CALL_RE`; `src/runtime/cdp-emulation.js` `installDebugger`, `debuggerApi` (`c372485`). `src/manifest/manifest.ts` `DEBUGGER_EMULATION_PERMISSIONS` and the `convert.ts` wiring (`3207f90`).

**Tests.** `test/manifest-transform.test.js`: "the debugger emulation gets the APIs it runs on and access to every page, and the report says so". `test/shim-debugger.test.js`: "content scripts get no chrome.debugger". In a real Firefox: `test/firefox-debugger.test.js` "a converted extension drives a tab through chrome.debugger in Firefox".

### H2. SpiderMonkey isn't V8, and page CSP applies

**Firefox.** Evaluation runs in the page through `scripting.executeScript({ world: "MAIN" })`. SpiderMonkey has no REPL mode, words errors differently ("return not in function" where V8 says "Illegal return statement"), formats stacks differently, and counts error lines and columns from 1 where DevTools counts from 0. Main-world code is page script, so the page's CSP governs `eval`, and Firefox has nothing like `Page.setBypassCSP`. `executeScript` awaits a result only when it is a native promise and tries to clone anything else, and a page may replace `window.Promise` (Angular's zone.js does).

**Symptom.** Clients built for V8 misread results. Claude in Chrome's JavaScript tool evaluates in REPL mode and retries inside an async function only on a compile-time "Illegal return statement" without a stack. On a page with its own `Promise`, every awaited evaluation failed with "result is non-structured-clonable data".

**Workaround.** `evaluate` compiles the code inside a branch that never runs, to tell compile errors from runtime ones; a REPL-mode await error is retried as an async function that returns the last expression. Firefox's messages are rewritten into V8's, stacks into V8's `at` lines, and results into V8-style remote objects so `callFunctionOn`, `getProperties` and `awaitPromise` work. Awaited results go through an async function, which always returns a native promise (`2025f66`). Exception details report lines and columns 0-based, and a compile error drops the extra line the compile check adds (`adda4fd`). On a page whose CSP forbids eval, evaluation fails; there's no workaround.

**Source.** `src/runtime/cdp-emulation.js` `cdpMain`, `evaluate`, `settle`, `replFunction`, `v8SyntaxMessage`, `errorDescription`, `exceptionDetails`, `remote`. Commits `c372485`, `2025f66`, `adda4fd`.

**Tests.** `test/shim-debugger.test.js`: "a top-level return gets V8's compile error, and the async retry it triggers returns the value", "REPL mode awaits at the top level and returns the last expression", "a runtime error carries a stack, so it isn't taken for a compile error", "results are DevTools remote objects". `test/shim-debugger-page-promise.test.js`, `test/shim-debugger-exception-position.test.js`. The CSP case has no test. `test/debugger-sandbox.js` runs page scripts the way Firefox's `executeScript` does: native promises only, clone failures fail the call, several frames per tab.

### H3. Input can only be synthetic

**Firefox.** Without `Input.dispatchMouseEvent`, input is DOM events dispatched by script: `isTrusted` is false, the browser performs no default actions, and there's no user activation.

**Symptom.** A "click" would fire listeners and do nothing else: no focus, no caret, no typing, no form submission, no scrolling.

**Workaround.** The content-script side fires the full pointer and mouse sequence and performs the defaults itself: hover chains, focus and caret placement (`caretPositionFromPoint`), double- and triple-click selection, wheel scrolling, Tab focus moves, Enter's implicit form submission, and text entry through `execCommand("insertText")` so undo works. Enter on a focused `<input>` of type `submit`, `reset`, `button` or `image` clicks that input, as a browser does, instead of submitting the form through its first button (`0363123`). A link click that would open a new tab is cancelled in the page and opened by the background. It uses Firefox's `openOrClosedShadowRoot()` to hit-test inside closed shadow roots. `window.open` from a click handler is still blocked, and a page can still see `isTrusted === false`.

**Source.** `src/runtime/cdp-emulation.js` `cdpIsolated`, `mouse`, `key`, `interceptNewTab`, `submitImplicitly`. Commits `c372485`, `0363123`.

**Tests.** `test/firefox-debugger.test.js` exercises a click and typing (insertText, Backspace, Enter) in a real Firefox, and `test/firefox-debugger-enter-on-input-button.test.js` checks Enter on input buttons there. No unit test covers `Input.*`.

### H4. Screenshots: `captureTab` scales by the tab's zoom

**Firefox.** No `Page.captureScreenshot`. `tabs.captureTab` works on background tabs, but its `scale` is multiplied by the tab's zoom, while Chrome returns device pixels.

**Symptom.** Screenshots at the wrong size. Clients that map screenshot pixels back to click coordinates, Claude in Chrome among them, click in the wrong place.

**Workaround.** `scale = devicePixelRatio x clip.scale / zoom`, with the clip passed as `rect`. WebP is re-encoded from PNG with `OffscreenCanvas`.

**Source.** `src/runtime/cdp-emulation.js` `captureScreenshot`, `zoomOf`, `webp`. Commit `c372485`.

**Tests.** `test/shim-debugger.test.js`: "a screenshot clip becomes a captureTab rectangle at the page's device pixel ratio". `test/firefox-debugger.test.js` checks a clip in a real Firefox.

### H5. Events come from other APIs

**Firefox.** No `Page.*`, `Network.*` or `Runtime.consoleAPICalled` events, and a real `alert`, `confirm` or `prompt` would block the page and every later injected command. `webNavigation` reports a fragment or history navigation through `onReferenceFragmentUpdated` or `onHistoryStateUpdated` and never fires `onCommitted` for it. Many ordinary navigations start with a load Firefox cancels with `NS_BINDING_ABORTED` (error code 2152398850) and then loads again, even with no debugger attached.

**Symptom.** Clients see no navigation, no network traffic and no console, and the first dialog hangs the session. `Page.navigate` to a fragment waited out its 30-second timeout, and a navigation that loaded fine came back with `errorText: "Error code 2152398850"`.

**Workaround.** Navigation and lifecycle events are built from `webNavigation`, network events from `webRequest` (only while a session has Network on), and console calls and uncaught errors from a hook in the page, relayed through the content script. A same-document navigation to the requested URL answers `Page.navigate` at once, without a `loaderId`, as Chrome does (`d96466f`). The abort counts as a failure only when no navigation follows and the tab has stopped loading (`eb55221`). Dialogs are answered in the page (`confirm` returns true, `prompt` its default) and reported as `Page.javascriptDialogOpening`; `handleJavaScriptDialog` can't change an answer the page already got. Unhooking, on detach or `Runtime.disable`, reaches every frame and restores only methods the hook still owns, so a wrapper the page added later survives (`25e8f32`, `2ba7c78`). The `webRequest` listeners go when the last session with Network on ends for any reason, a closed tab included (`a4e735a`). Response bodies aren't available. The hooks go in when a navigation commits, after the page's inline scripts ran, so a dialog or console call during page load is missed.

**Source.** `src/runtime/cdp-emulation.js` `hookLifecycle`, `waitForCommit`, `hookNetwork`, `hookConsole`, `hookDialogs`, `everyFrame`, `unhook`, `ended`, `onReports`. Commit `c372485`; the internal messages hidden through the shared `hideInternalMessages` since `332d83b`.

**Tests.** `test/shim-debugger.test.js`: "navigation, console, dialog and network events reach onEvent listeners", "closing the tab detaches it with target_closed, a deliberate detach doesn't". `test/shim-debugger-navigate-same-document.test.js`, `test/shim-debugger-navigate-abort-restart.test.js`, `test/shim-debugger-detach-unhooks-frames.test.js`, `test/shim-debugger-console-unhook-keeps-page-wrappers.test.js`, `test/shim-debugger-closed-tab-network.test.js`.

### H6. Frames by frame ID, and pages no add-on may script

**Firefox.** A content script can't run code in a cross-origin child frame, but `runtime.getFrameId(element)` and `scripting.executeScript({ frameIds })` reach it. Pages on `extensions.webextensions.restrictedDomains` (AMO among them) and non-web schemes can't be scripted by any add-on.

**Symptom.** Input aimed at an iframe would land on the `<iframe>` element itself, and every command would fail after attaching to a restricted page.

**Workaround.** Input follows into child frames through their frame IDs, up to ten levels. `Page.getFrameTree` comes from `webNavigation.getAllFrames`. Attaching to a page Firefox won't let add-ons script is refused with that reason, and a session whose tab navigates to one ends with `target_closed`. `Runtime.*`, `DOM.*` and the console hook stay in the top frame.

**Source.** `src/runtime/cdp-emulation.js` `childFrame`, `inFrames`, `frameTree`, `cdpRestricted`, `CDP_RESTRICTED_HOSTS`. Commit `c372485`.

**Tests.** `test/shim-debugger.test.js`: "pages the add-on can't script refuse an attach". Frame-following has no test.

### H7. Sessions live in the background, which Firefox suspends

**Firefox.** Chrome owns debugger sessions, so a side panel and the background agree on what's attached. In the converted add-on each page has its own shim, and the background is an event page that can be suspended (A10).

**Symptom.** A side panel and the background would disagree about attachments, and a suspended background would lose its sessions.

**Workaround.** Only the background owns sessions; other pages forward their calls over runtime messages and hear events on a `BroadcastChannel`. Sessions are saved to `storage.session` and restored, with their hooks, when the page wakes; tabs that are gone get `target_closed`. A keep-alive runs while any session exists.

**Source.** `src/runtime/cdp-emulation.js` `debuggerHost`, `debuggerClient`, `persist`, `updateKeepAlive`. Commit `c372485`.

**Tests.** `test/shim-debugger.test.js`: "a side panel drives the background's sessions and hears their events", "sessions survive the event page being suspended".

### H8. Commands Firefox has no counterpart for

Some commands succeed as no-ops (any `X.enable` or `X.disable` without a real implementation, most `Emulation.set*`, `Network.setCacheDisabled`, `Target.setAutoAttach` and others, listed in `CDP_NOOP_RE`). These are refused, with the reason the code gives:

| Command | Reason given |
|---|---|
| `Network.getResponseBody` | response bodies aren't available to add-ons in Firefox |
| `Network.getRequestPostData` | request bodies are only reported in Network.requestWillBeSent |
| `Network.getCookies`, `Network.getAllCookies` | use the cookies API instead |
| `Network.setExtraHTTPHeaders` | use declarativeNetRequest instead |
| `Page.printToPDF` | Firefox can only save a tab as PDF to a file (tabs.saveAsPDF) |
| `Page.addScriptToEvaluateOnNewDocument` | Firefox can't register script source at runtime |
| `Page.setBypassCSP` | Firefox can't lift a page's content security policy for add-ons |
| `Fetch.enable` | use webRequest instead |

The refused list is checked before the no-op pattern, so `Fetch.enable` is refused rather than answered `{}` (`4784c3e`). Only tabs are targets, and `Target.attachToTarget` isn't implemented.

**Source.** `src/runtime/cdp-emulation.js` `CDP_UNSUPPORTED`, `CDP_NOOP_RE`, `sendCommand`. Commits `c372485`, `4784c3e`.

**Tests.** `test/shim-debugger.test.js` covers an unknown method ("'Foo.bar' wasn't found"); `test/shim-debugger-unsupported-enable.test.js` covers `Fetch.enable`.

---

## I. declarativeNetRequest

Static rulesets are rewritten at conversion (`src/manifest/dnr.ts`, see [[Manifest Transform]]); rules the code adds at runtime get the same treatment in the shim. The shim's copy (`firefoxRule`) is separate code and has to be kept in step by hand.

### I1. Condition keys Firefox doesn't have

**Firefox.** No `responseHeaders`, `excludedResponseHeaders`, `topDomains` or `excludedTopDomains`. Firefox ignores unknown keys in a static rule, so the rule matches more than it does in Chrome.

**Symptom.** Over-broad blocking.

**Workaround.** Such rules are removed, and the conversion names them in a warning.

**Source.** `src/manifest/dnr.ts` `MISSING_CONDITIONS`, `adaptRule`. Commit `df9b28b`.

**Tests.** `test/dnr-firefox-rules.test.js`: "a rule conditioned on response headers is removed and named".

### I2. Chrome's deprecated domain conditions

**Firefox.** Only `initiatorDomains` and `excludedInitiatorDomains` exist, not Chrome's older `domains` and `excludedDomains`.

**Symptom.** The rule loses its scope.

**Workaround.** The old names are renamed; a rule that uses both spellings is removed.

**Source.** `src/manifest/dnr.ts` `RENAMED_CONDITIONS`. Commit `df9b28b`.

**Tests.** `test/dnr-firefox-rules.test.js`: "the deprecated domains conditions are renamed so the rule keeps its scope".

### I3. `webbundle` and `webtransport` resource types

**Firefox.** Firefox never reports those request types and rejects a rule that names one. For a runtime update call, that means the whole call.

**Symptom.** Ghostery's dynamic rules failed with an invalid enumeration value in the October round.

**Workaround.** The types are removed from the rule; a rule left with an empty `resourceTypes` is dropped.

**Source.** `src/manifest/dnr.ts` `MISSING_RESOURCE_TYPES` (`df9b28b`); the runtime copy in `firefoxRule` (`4473416`).

**Tests.** `test/dnr-firefox-rules.test.js`: "resource types Firefox never sees are taken out of rules, and a rule left with none is removed".

### I4. `regexFilter`: RE2 against JavaScript RegExp

**Firefox.** Chrome compiles `regexFilter` with RE2, Firefox with JavaScript's RegExp, and silently drops a rule whose pattern doesn't compile (an inline `(?i)`, for one).

**Symptom.** Rules disappear without a word.

**Workaround.** Each pattern is compiled with `new RegExp` at conversion; failures are removed with a note.

**Source.** `src/manifest/dnr.ts` `adaptRule`. Commit `df9b28b`.

**Tests.** `test/dnr-firefox-rules.test.js`: "a regexFilter only RE2 understands is removed instead of silently skipped".

### I5. Rule files are strict JSON, and `/` means the extension root

**Firefox.** Firefox parses rule files strictly, and reads a leading `/` in `rule_resources.path` as the root of the add-on.

**Symptom.** A rules file with comments or trailing commas doesn't load.

**Workaround.** Non-strict files are rewritten as JSON; paths resolve from the root and are kept inside the staged folder.

**Source.** `src/manifest/dnr.ts` `applyDnr`, `resolveInside`. Commit `df9b28b`.

**Tests.** `test/dnr-firefox-rules.test.js`: "a rules file with comments is rewritten as JSON Firefox can read", "a leading slash in the ruleset path means the extension root", "a ruleset path outside the extension is never written".

### I6. Firefox's static limits skip whole rulesets

**Firefox.** 20 enabled static rulesets, 30,000 static rules and 1,000 regex rules per add-on (the defaults in `ExtensionDNRLimits.sys.mjs`). A ruleset that would cross a limit is skipped whole; later ones can still load.

**Symptom.** Blocking that silently stops at an arbitrary list.

**Workaround.** The conversion replays Firefox's startup and names every ruleset that wouldn't load.

**Source.** `src/manifest/dnr.ts` `applyDnr`. Commit `df9b28b`.

**Tests.** `test/dnr-firefox-rules.test.js`: "enabled rulesets past Firefox's twenty are named", "a ruleset that would overflow the static rule quota is named; later ones still count", "a ruleset that would overflow the regex quota is named".

### I7. No shared rule pool

**Firefox.** Chrome guarantees each extension 30,000 static rules and lets it draw on a pool of 300,000 shared by all extensions. Firefox has no pool; the per-add-on quota is the `extensions.dnr.guaranteed_minimum_static_rules` pref, read at startup.

**Symptom.** Ad blockers' default lists don't fit. Adblock Plus enables about 56,000 rules by default, so in Firefox it enabled none of EasyList and reset its settings; AdBlock and Ghostery hit the same limit in the October round.

**Workaround.** When the add-on's rulesets hold more than 30,000 rules, every install route writes the pref as 330,000 to the profile's `user.js` and says so. A higher value the profile already has stays, and the CLI warns when an open Firefox needs a restart to read it. The pref applies to every add-on in the profile.

**Source.** `src/firefox/install.ts` `raiseStaticRuleLimitInProfile`; `src/convert.ts` `raiseRuleLimit`; constants in `src/manifest/dnr.ts`. Commit `09b12c0`.

**Tests.** `test/firefox-install.test.js`: "raiseStaticRuleLimitInProfile gives add-ons Chrome's static rule room, and never lowers what the profile has".

### I8. `data:` URLs as redirect targets

**Firefox.** Firefox refuses a `data:` redirect target ([bug 1622986](https://bugzilla.mozilla.org/show_bug.cgi?id=1622986)) and drops the rule when it loads the ruleset. Ad blockers use them for stand-in scripts, images and videos.

**Symptom.** AdBlock and Adblock Plus lost 69 rules each in the October round; Firefox's install warnings read "Access denied for URL data:...".

**Workaround.** Each distinct `data:` URL is decoded into `lavaduct-dnr-redirects/<hash>.<ext>`, with the extension chosen from the MIME type because Firefox types a packaged file by its extension, and the rule redirects there with `extensionPath`. The folder is web-accessible to every site, as the `data:` URL was. At runtime no file can be written, so a runtime rule with a `data:` redirect is left out.

**Source.** `src/manifest/dnr.ts` `redirectToFile`, `exposeRedirectFiles`. Commit `09b12c0`.

**Tests.** `test/dnr-firefox-rules.test.js`: "a redirect to a data: URL points at a web-accessible file with the same bytes".

### I9. IPv6 domains need brackets

**Firefox.** Firefox's domain format is the URL hostname form, so it refuses `::1` and wants `[::1]`.

**Symptom.** DuckDuckGo Privacy Essentials' `updateDynamicRules` call failed on "Invalid domain ::1" in the October round.

**Workaround.** Addresses in the four domain conditions get brackets, in static and runtime rules.

**Source.** `firefoxDomain` in `src/manifest/dnr.ts` (`09b12c0`) and in `src/runtime/firefox-compat-shim.js` (`4473416`).

**Tests.** `test/dnr-firefox-rules.test.js`: "an IPv6 address in a static rule's domains gets the brackets Firefox wants". `test/shim-firefox-gaps.test.js`: "an IPv6 address in a runtime rule's domains gets the brackets Firefox wants".

### I10. One bad runtime rule sinks the whole update call

**Firefox.** `updateDynamicRules` and `updateSessionRules` reject the entire call over one rule they can't take, including the `removeRuleIds` part.

**Symptom.** Every rule in the call is lost. Stylus's startup died on a `responseHeaders` rule in the October round, and Ghostery and DuckDuckGo lost whole batches.

**Workaround.** The shim adapts each runtime rule the way `dnr.ts` adapts static ones, leaves out the ones that still can't work (logging them in a `--debug` build), and passes the rest on.

**Source.** `src/runtime/firefox-compat-shim.js` `firefoxRule`, `installRuleFilter`. Commit `4473416`.

**Tests.** `test/shim-firefox-gaps.test.js`: "dynamic rules Firefox would refuse are left out, and the rest reach Firefox adapted".

---

## J. Content scripts and Xrays

A Firefox content script runs in a sandbox whose `window` and `self` are Xray wrappers around the page's window, not its own global.

### J1. `window.chrome` is undefined in content scripts

**Firefox.** The bare name `chrome` resolves, but `window.chrome` doesn't, because `window` is the page's.

**Symptom.** Content scripts that read `window.chrome.runtime` throw. Grammarly's did in the October round.

**Workaround.** `chrome` is defined on the Xray `window`, where only this add-on's content scripts see it; the page can't.

**Source.** `src/runtime/firefox-compat-shim.js` `installWindowChrome`. Commit `4473416`.

**Tests.** `test/shim-firefox-gaps.test.js`: "a content script finds the API on window.chrome as well as on chrome".

### J2. lodash's global lookup ends in `Function()`, which the CSP refuses

**Firefox.** lodash finds the global with `freeGlobal || freeSelf || Function("return this")()`. In a content script `self.Object !== Object`, so the `self` test fails and the lookup reaches `Function()`, which the content-script CSP refuses. Chrome's isolated world passes the `self` test.

**Symptom.** The library throws while it initializes. 1Password's in-page autofill module died on it.

**Workaround.** `Function("return this")()` (with or without `new`) becomes `globalThis` in staged scripts.

**Source.** `src/input/stage.ts` `rewriteFunctionGlobalLookups`. Commit `eeb2c63`.

**Tests.** `test/input-stage.test.js`: 'Function("return this")() global lookups become globalThis, which content-script CSP allows'.

### J3. `ancestorOrigins` is empty in a top-level page

**Firefox.** From Firefox 148, popup and options pages have a `location.ancestorOrigins` that is an empty list, so `[0]` is undefined.

**Symptom.** `location.ancestorOrigins?.[0].includes(...)` throws at the top of a module and leaves the popup blank. The comment names Salesforce Inspector Reloaded, observed in Safari.

**Workaround.** The read becomes `(...[0] || "")`.

**Source.** `src/input/stage.ts` `guardAncestorOriginsAccess`. Inherited from viaduct-cli; "Firefox 148+" added in `bf53fd0`.

**Tests.** `test/stage-ancestor-origins-complex-receiver.test.js` covers receivers the guard must leave alone.

### J4. A content script's global hears the page's errors, never its own

**Firefox.** In a content script `self` is the web page's window, so `error` and `unhandledrejection` listeners on it receive the page's own errors and rejections. A content script's own uncaught error or rejection is never dispatched there. Measured in Firefox 159.

**Symptom.** A `--debug` build filled the content script's log with every error the visited site threw, filed under the add-on, and still missed the content script's own.

**Workaround.** The debug ring tees uncaught errors and rejections only in the background and extension pages.

**Source.** `src/runtime/debug-ring.js`. Commit `9c9dcdf`.

**Tests.** `test/shim-debug-content-page-errors.test.js`.

### J5. An MV3 add-on's scripts must have a JavaScript file name

**Firefox.** In an MV3 add-on Firefox runs a `moz-extension:` file as a script only when its name ends in an extension its MIME table maps to JavaScript (`.js`, `.mjs`, `.jsm`, any case). Anything else, no extension included, is refused: "Loading script with URI … was blocked because the file extension is not allowed" (`CheckAllowExtensionProtocolScriptLoad` in `nsContentSecurityManager.cpp`). It covers `<script src>`, `content_scripts`, background scripts, `importScripts`, `Worker`, `import` and `scripting.executeScript` files; a refused file in a `content_scripts` entry stops the entry's other scripts too. MV2 add-ons are exempt from the check. Chrome runs any name. Measured in Firefox 159.

**Symptom.** Save to Google Drive's options page loads `js/rpc.js.compiled`; in Firefox it was refused and the page had no `gapi`.

**Workaround.** For MV3, staging gives each such script a `<name>.js` copy and rewrites the references it can find (see [[Input Handling]], pass 0). `executeScript` file lists and paths built at runtime are left alone.

**Source.** `src/input/stage.ts` `renameNonJsScripts`. Commit `7bc4f18`.

**Tests.** `test/stage-script-file-extension.test.js`, including a real-Firefox run.

---

## K. Framed sites and CSP

Claude in Chrome's side panel is claude.ai in an iframe, and claude.ai only lets the extension's Chrome origin frame it. See [[OAuth Bridge]] for the full design and "What the converter relaxes" in the README for the security trade-off.

### K1. `frame-ancestors` names the Chrome origin

**Firefox.** The add-on's pages are `moz-extension://<random uuid>`, which a site's `frame-ancestors 'self' chrome-extension://<id>` doesn't list and can't list, since the UUID differs per install.

**Symptom.** The frame is refused and the panel is empty. claude.ai's `/cic/new` sends such a policy.

**Workaround.** When the Chrome ID is known and the add-on's own pages frame a site listed in `externally_connectable`, the converter adds `webRequest`, `webRequestBlocking`, `declarativeNetRequestWithHostAccess` and access to that site if missing. At runtime it acts only on sub-frame loads started by the add-on's own page, with only its own pages above the frame, and only when every `frame-ancestors` in the response lists `chrome-extension://<chromeId>`. Then the add-on's origin is let in alongside it (K2 explains how).

**Source.** `src/runtime/oauth-bridge.ts` `framedSites`, `grantFramePermissions`; `src/templates/frame-grants-bg.js`. Commit `c9265c8`.

**Tests.** `test/frame-grants.test.js`: "every other frame and every other policy is left alone". `test/oauth-bridge.test.js`: "frames of a bridged site are only looked after with a known Chrome ID, from the add-on's own pages, on a listed site". In a real Firefox: `test/firefox-framed-site.test.js`.

### K2. An MV3 add-on can replace a CSP, not edit it

**Firefox.** For MV3, a `webRequest` header change can only add policies (Firefox merges CSP headers), and an added policy can only tighten. A DNR `modifyHeaders` rule can only set a fixed value, and it applies before any webRequest listener sees the response. A fixed copy of the policy can't carry a per-response script nonce.

**Symptom.** Appending the origin through webRequest does nothing, and a static DNR copy would carry a stale nonce that blocks every script on the page.

**Workaround.** The first response is only read. If the site grants the Chrome origin, the add-on adds a one-off session rule for that exact URL, scoped to its own pages as initiator, `sub_frame` and that tab, which sets the site's own `frame-ancestors` plus the add-on's origin, `object-src` and `base-uri`, and drops the rest of the policy (`script-src` included) for that frame only. The listener redirects the frame to the same URL, and the rule is removed with the second response, on error, or after 60 seconds. `X-Frame-Options` needs nothing, because Firefox ignores it once `frame-ancestors` is present.

**Source.** `src/templates/frame-grants-bg.js` `grantedPolicy`, `onHeadersReceived` handler. Commit `c9265c8`; the design write-up in `ad28064`.

**Tests.** `test/frame-grants.test.js`: "a frame the site lets the Chrome origin embed loads again with the add-on's origin let in, and only that once". The live test frames the site in a tab; a frame in the sidebar has no tab (`tabId` -1), and that path has no test.

### K3. The framed page sees `moz-extension://` everywhere Chrome shows the Chrome origin

**Firefox.** Inside the frame, `MessageEvent.origin` of the parent's messages and `location.ancestorOrigins[0]` are the add-on's real origin, and `location.ancestorOrigins` can't be redefined. A `postMessage` to the parent with `chrome-extension://<id>` as target origin is dropped silently.

**Symptom.** The site can't find its host. claude.ai checks `location.ancestorOrigins[0]` against `/^chrome-extension:\/\/([a-p]{32})$/`, compares `e.origin`, and posts back to the Chrome origin.

**Workaround.** An isolated-world relay checks the real `ancestorOrigins[0]` and hands the add-on's origin to a page-world script through `window.wrappedJSObject` before the site's own scripts run. That script makes `MessageEvent.prototype.origin` report the Chrome origin for the parent's messages, translates a Chrome-origin `targetOrigin` in `postMessage` to the real one, and answers `String.prototype.match` and `RegExp.prototype.test` for the Chrome origin when the subject is the add-on's origin and the pattern mentions `chrome-extension`.

**Source.** `src/templates/frame-view-cs.js`, `src/templates/frame-view-page.js`. Commit `c9265c8`.

**Tests.** `test/frame-grants.test.js`: "a page framed by the add-on sees its parent as the extension's Chrome origin", "a page framed by anyone else, or not framed, sees what Firefox reports".

### K4. Cookies in the frame need nothing

**Firefox.** Measured in Firefox 153: a frame under an extension page with access to the site gets the site's first-party cookies, `SameSite=Strict` included, unpartitioned.

**Symptom.** None. It's recorded so nobody adds cookie handling.

**Source.** `docs/design.md`, "What the converter relaxes". Commit `ad28064`.

**Tests.** None.

---

## L. Finding, launching and quitting Firefox

See [[Install and Profiles]].

### L1. Release and Beta ignore `xpinstall.signatures.required`

**Firefox.** Release and Beta are built with `MOZ_REQUIRE_SIGNING`, so the pref has no effect there. Nightly, Developer Edition, ESR and unbranded builds honor it.

**Symptom.** An unsigned install into release Firefox fails however the profile is set up.

**Workaround.** The flag is read from the install itself, and `--sign auto` picks AMO when credentials are set, unsigned only when the build allows it, and temporary otherwise. A forced `--sign unsigned` on a signing build stops with the reason. `--doctor` shows each install's answer.

**Source.** `src/firefox/appconstants.ts` `readAppConstants`, `parseAppConstants` (`9cb841b`); `src/convert.ts` `chooseRoute` (`7420683`).

**Tests.** `test/cli-route.test.js`: all four. `test/firefox-locate.test.js`: "the local release Firefox requires signing" (needs `/Applications/Firefox.app`).

### L2. Build constants live in `omni.ja`, whose central directory comes first

**Firefox.** The channel, version and signing flag are in `modules/AppConstants.sys.mjs` inside `omni.ja` (`Contents/Resources` on macOS; macOS builds don't ship `channel-prefs.js`). The preprocessor can leave `//@line` comments between a key and its value. `omni.ja` is an optimized jar whose end record points at a central directory at the start of the file.

**Symptom.** A standard zip reader can't open it, and a naive parse gets the wrong channel.

**Workaround.** The zip reader trusts the written central-directory offset before trying a shift for prepended bytes; the AppConstants parser skips `//@line` lines.

**Source.** `src/zip/read.ts` `readCentralDirectory` (`bf53fd0`); `src/firefox/appconstants.ts` (`9cb841b`).

**Tests.** `test/zip-read.test.js`: "reads AppConstants out of Firefox's omni.ja" (macOS with Firefox only), "an archive with bytes prepended still reads". `test/firefox-locate.test.js`: "signing and channel come from AppConstants, including preprocessor-split values".

### L3. Where installs hide on each OS

**Firefox.** On Windows the installer writes `PathToExe` under `SOFTWARE\Mozilla\<brand>` in both hives and both registry views, the keys outlive uninstalled copies, and Thunderbird shares the tree. Linux distributions ship wrapper scripts and symlinks (Fedora's builds the path from `MOZ_LIB_DIR`; Ubuntu's forwards to the snap), and snap and Flatpak live elsewhere. On macOS, Release, Beta and ESR share one bundle ID.

**Symptom.** Missed installs, or a stale or non-Firefox binary picked.

**Workaround.** Per-OS discovery that checks each candidate's `omni.ja`, resolves wrapper scripts, and skips other Mozilla products and stale keys.

**Source.** `src/firefox/platform/win32.ts`, `linux.ts`, `darwin.ts`; `src/firefox/locate.ts`. Commits `9cb841b`, `cfeb7e4` (sandbox tagging).

**Tests.** `test/firefox-platform.test.js`: "Windows: registry lookup finds every Firefox brand and skips other Mozilla products", "Linux: launchers on PATH lead to their install, through symlinks and wrapper scripts", "Linux: snap and Flatpak installs are found next to the ones on PATH".

### L4. Each install has its own default profile

**Firefox.** Since Firefox 67 the default profile is per install, in `[Install<hash>] Default=` in `profiles.ini`. The hash is CityHash64 of the UTF-16LE install directory, as unpadded uppercase hex. Flatpak hashes its in-sandbox path `/app/lib/firefox`. The snap writes no install sections and uses the legacy `Default=1`. A Firefox older than 67 rewrites `profiles.ini` without the install sections, which Firefox later restores from `installs.ini`.

**Symptom.** The wrong profile treated as the default.

**Workaround.** A CityHash64 port, the snap's legacy rule, and the `installs.ini` fallback. Profiles created only in Firefox's newer profile manager are kept in a database, not `profiles.ini`, and aren't listed; `--profile <path>` still works for them.

**Source.** `src/firefox/cityhash.ts` `cityHash64`, `installHash`; `src/firefox/profiles.ts` `parseProfilesIni`, `pickDefaultProfile`. Commit `9cb841b`.

**Tests.** `test/firefox-cityhash.test.js`: "cityHash64 matches the C++ reference on every length class", "installHash names the [Install…] section Firefox writes for each install directory". `test/firefox-profiles.test.js`: "an install's default profile comes from its [Install<hash>] section, not Default=1", "snap Firefox, which writes no [Install…] sections, defaults to the Default=1 profile", "install defaults come back from installs.ini after an old Firefox rewrote profiles.ini".

### L5. Linux moved the profile root in Firefox 147

**Firefox.** From 147, Firefox on Linux keeps profiles in `$XDG_CONFIG_HOME/mozilla/firefox` unless `~/.mozilla/firefox` (or `~/mozilla`, its `MOZ_USER_DIR`) already exists or `MOZ_LEGACY_HOME=1`, and ignores a relative `XDG_CONFIG_HOME`. A bare `~/.mozilla` doesn't count: native messaging apps create `~/.mozilla/native-messaging-hosts`, which Firefox still reads from there, on XDG machines too. The snap keeps its own layout, and the Flatpak switches to the old one only when `~/.var/app/org.mozilla.firefox/.mozilla/firefox` exists.

**Symptom.** No profiles found on a new Linux install. Before `4f5d178`, any `~/.mozilla` (one `--native-hosts` run was enough to create it) sent lavaduct to the empty legacy root, and the default profile was never found.

**Workaround.** `linuxProfileRoot` follows the same rule for each kind of install, and `profileRoots` ignores a relative `XDG_CONFIG_HOME` too.

**Source.** `src/firefox/platform/linux.ts` `linuxProfileRoot`, `profileRoots`, `xdgConfigHome`. Commits `9cb841b`, `cfeb7e4`, `4f5d178`, `4e91cc4`.

**Tests.** `test/firefox-platform.test.js`: "Linux: each kind of install reads its own profile root". `test/firefox-linux-xdg-legacy-root.test.js`, `test/firefox-linux-relative-xdg-profile-roots.test.js`.

### L6. Telling whether Firefox holds a profile

**Firefox.** On macOS and Linux Firefox holds an fcntl lock on `.parentlock`. On Linux it also writes a `lock` symlink, `<ip>:+<pid>` beside a working fcntl lock; where fcntl locks fail (NFS without lockd), it locks with the symlink alone, `<ip>:<pid>` without the `+`. On Windows it keeps `parent.lock` open without sharing and never deletes it, so the file existing means nothing.

**Symptom.** A running Firefox missed, or a stale lock believed. A profile locked by the symlink alone looked free, and lavaduct started a second Firefox on it.

**Workaround.** `lsof` on macOS (write access only, so Spotlight readers don't count), `/proc/locks` compared by inode on Linux, then a live `lock` symlink without the `+` when `/proc/locks` has no holder, and an open-for-EBUSY test on Windows.

**Source.** `src/firefox/platform/darwin.ts` `lockHolders`; `linux.ts` `procLocksHolder`, `lockState`; `win32.ts` `profileLocked`; `shared.ts` `symlinkLockHolder`. Commits `9cb841b`, `2fb75dc`.

**Tests.** `test/firefox-platform.test.js`: "Linux: /proc/locks gives the PID holding a lock, not one waiting for it". `test/firefox-linux-symlink-only-lock.test.js`. The real-Firefox tests in `test/firefox-bidi.test.js` check `profileInUse` before and after a quit.

### L7. Snap and Flatpak can't see hidden folders or the host's `/tmp`

**Firefox.** Snap Firefox reads only non-hidden folders in the home directory; Flatpak Firefox reads only `~/Downloads`; both have a private `/tmp`. Firefox loads a temporary add-on, and opens an `.xpi`, from where it lies.

**Symptom.** The dedicated profile in lavaduct's hidden state folder is unusable, an add-on outside the sandbox's view can't be loaded, and a devtools socket in `/tmp` is invisible.

**Workaround.** The dedicated profile goes where the sandbox can write, the conversion warns when its output is out of view (and suggests `--output`), and the socket goes in the profile.

**Source.** `src/firefox/profiles.ts` `dedicatedProfile` and `sandboxHome` in `linux.ts` (`cfeb7e4`); `src/convert.ts` `sandboxProblem` (`7420683`); socket placement in `src/firefox/rdp.ts` (`e070759`).

**Tests.** `test/firefox-profiles.test.js`: "snap and Flatpak Firefox get the dedicated profile where their sandbox can write". `sandboxProblem` has no test.

### L8. A running Firefox takes over a new launch

**Firefox.** Launching Firefox on a profile that's already open forwards the command line to the running instance, matched on the profile path. A Firefox from another install can't take it over and shows "already running". `-P <name>` picks the first profile with that name. On macOS the forwarded command line loses the caller's working directory. Startup flags such as `--start-debugger-server` and `--remote-debugging-port` only take effect in a new process.

**Symptom.** The install prompt never appears, an "already running" dialog does, a relative `.xpi` path doesn't open, or the CLI waits for a debugging server that never starts.

**Workaround.** `.xpi` paths are absolute. A registered profile is passed with `-P` only when it's the first with its name, otherwise with `--profile`. An `.xpi` isn't handed to a profile another install holds. The devtools and BiDi sessions refuse to start on a profile in use, and the temporary route quits and restarts Firefox instead (unless `--no-firefox-restart`).

**Source.** `src/firefox/launch.ts` `openXpiInFirefox`, `openProfileInFirefox` (`872b4b4`); `RdpSession.start` in `src/firefox/rdp.ts` (`e070759`); `BidiSession.start` in `src/firefox/bidi.ts` (`872b4b4`); restart logic in `src/convert.ts` (`7420683`, `2f42a38`).

**Tests.** `test/firefox-launch.test.js`: "an .xpi opens with -P for a registered profile, --profile otherwise, and always by absolute path". `test/firefox-bidi.test.js`: "an .xpi isn't handed to a profile another Firefox install has open". `test/cli-temporary-install.test.js`: "with --no-firefox-restart, a temporary install leaves alone a Firefox that has the profile open without remote debugging".

### L9. Quitting the way a user would

**Firefox.** On macOS Firefox quits on a terminate Apple Event to that process; on Linux the GTK shell turns SIGTERM into a normal quit. On Windows, `taskkill` without `/F` posts `WM_CLOSE`, which a windowless Firefox never receives, and the launcher process and `-contentproc` children share the executable. A Firefox that has released its lock may still accept a forwarded command line for a moment. The launched process can also exit 0 after handing over to a new process that holds the profile.

**Symptom.** The quit goes to the wrong process, or the next launch is swallowed by an exiting Firefox.

**Workaround.** Per-OS quit requests; on Windows, picking the browser process that holds the lock. The quit waits for the lock to be released and for the process to exit, up to 30 seconds. Only a non-zero exit ends a start wait.

**Source.** `requestQuit` in `src/firefox/platform/darwin.ts`, `linux.ts`, `win32.ts`, and `pickLockHolder` in `win32.ts` (`9cb841b`); `src/firefox/launch.ts` `quitFirefoxForProfile` (`872b4b4`).

**Tests.** `test/firefox-platform.test.js`: "Windows: the quit goes to the browser process holding the profile", "Windows: the profile a Firefox command line asks for". `test/firefox-bidi.test.js`: "quitting the Firefox that holds a profile frees it" (skipped on Windows).

### L10. A young Firefox on macOS ignores quit requests

**Firefox.** On macOS, a Firefox asked to quit within its first moments sometimes drops the request and ignores every later one. Measured on Firefox 158, roughly one process in nine asked within a second of taking the profile lock never quit.

**Symptom.** The quit waits out its 30-second timeout, so the restarts on the unsigned and temporary routes, and `--uninstall`, fail.

**Workaround.** The quit waits until the process holding the lock is at least five seconds old (macOS only).

**Source.** `quitMinAgeMs` in `src/firefox/platform/darwin.ts`, `processAgeMs` in `shared.ts`, `waitForSettledFirefox` in `src/firefox/launch.ts`. Commit `4dae03b`; `waitForSettledFirefox` was split out in `e40b4fd`.

**Tests.** No dedicated test. `test/firefox-bidi.test.js` "quitting the Firefox that holds a profile frees it" and `test/cli-temporary-install.test.js` "a temporary install restarts a Firefox an earlier version left under WebDriver control, and pages stop seeing automation" both quit a just-started Firefox.

### L11. Firefox opens behind the terminal on macOS

**Firefox.** Started from a terminal, Firefox's window opens behind it.

**Symptom.** The install prompt is hidden.

**Workaround.** Visible launches pass `-foreground`. Launches meant to stay in the background (a forwarded command line) leave it out.

**Source.** `src/firefox/platform/darwin.ts` `visibleLaunchArgs` (`9cb841b`); the `background` launch option in `src/firefox/launch.ts` (`e40b4fd`).

**Tests.** None.

### L12. Prefs are read at startup, through `user.js`

**Firefox.** `user.js` is applied over `prefs.js` when Firefox starts. A pref written while Firefox runs does nothing until a restart.

**Symptom.** The unsigned route's `xpinstall.signatures.required = false` and the raised rule limit (I7) don't apply to an open Firefox.

**Workaround.** Prefs are merged into `user.js`, replacing existing lines and keeping the file's line endings, and the caller learns whether anything changed. The unsigned route quits and restarts Firefox when the pref is new, unless `--no-firefox-restart` or `--no-launch` is set.

**Source.** `src/firefox/install.ts` `setUserPrefs`, `allowUnsignedInProfile` (`872b4b4`, generalized in `2f42a38`); `installByPrompt` in `src/convert.ts` (`7420683`).

**Tests.** `test/firefox-install.test.js`: "allowUnsignedInProfile replaces an existing signing pref and keeps the rest of user.js", "allowUnsignedInProfile creates user.js in a profile that has none". The restart flow has no test.

### L13. `extensions.json` lists more than about:addons, and never temporary add-ons

**Firefox.** The profile's `extensions.json` also holds themes, dictionaries, language packs and hidden built-ins; the display name is in `defaultLocale.name`; the file can be unreadable for a moment while Firefox writes it. Temporary add-ons are never written there.

**Symptom.** Wrong `--list` output, and false `--verify` failures.

**Workaround.** Only visible add-ons of type `extension` are listed, `--verify` polls through read errors, and temporary installs skip `--verify` and the install record.

**Source.** `src/firefox/extensions-json.ts` `readInstalledAddons` (`9cb841b`); `src/firefox/install.ts` `waitForAddon` (`872b4b4`); route handling in `src/convert.ts` (`7420683`).

**Tests.** `test/firefox-extensions-json.test.js`: both. `test/firefox-install.test.js`: "waitForAddon resolves once the add-on is enabled at the expected version", "waitForAddon gives up on a disabled add-on or a different version".

### L14. A Firefox older than `strict_min_version` refuses the add-on

**Firefox.** The install prompt fails for an add-on whose minimum is above the browser's version.

**Symptom.** A late failure, after signing.

**Workaround.** The route plan stops up front when the selected Firefox is older than `--min-firefox` (default 153.0, the current ESR).

**Source.** `src/convert.ts` `planRoute`. Commit `7420683`.

**Tests.** None.

---

## M. Temporary installs: devtools server and WebDriver BiDi

### M1. WebDriver marks the browser as automated

**Firefox.** A Firefox started with `--remote-debugging-port` runs its remote agent: every page sees `navigator.webdriver === true`, and the agent applies automation prefs (safe browsing, the popup blocker and updates off, among others). The devtools server that `web-ext run` and about:debugging use does neither; Firefox's `Navigator::Webdriver()` only asks Marionette and the remote agent.

**Symptom.** Sign-in pages took the browser for a bot. That's how signing in to Claude in Chrome failed while temporary installs went through BiDi.

**Workaround.** Temporary installs load through the devtools server's addons actor (`installTemporaryAddon`). BiDi is kept for `--headless`, where nobody browses, and for `--uninstall` (M6). A Firefox an earlier version left running under the remote agent is restarted.

**Source.** `src/convert.ts` `installTemporarily`; `src/firefox/rdp.ts` `RdpSession.installTemporaryAddon`. Commits `e070759` (client), `2f42a38` (route).

**Tests.** `test/cli-temporary-install.test.js`: "a temporary install doesn't flag the browser as automated, and the next one joins the same Firefox", "a temporary install restarts a Firefox an earlier version left under WebDriver control, and pages stop seeing automation".

### M2. The devtools server needs prefs, and prompts by default

**Firefox.** Firefox checks `devtools.debugger.remote-enabled` and `devtools.chrome.enabled` before starting the server. `devtools.debugger.prompt-connection` makes every connection wait for the user to accept a dialog. `devtools.debugger.force-local` keeps a TCP server on loopback.

**Symptom.** No server at all, or every install hanging on a dialog.

**Workaround.** The four prefs are written to `user.js` before Firefox starts, and listed in the output. The temporary route uses a dedicated `lavaduct` profile by default so the user's own profile never gets remote debugging turned on.

**Source.** `src/firefox/install.ts` `DEBUGGER_SERVER_PREFS`, `enableDebuggerServerInProfile`. Commit `2f42a38`.

**Tests.** `test/firefox-install.test.js`: "enableDebuggerServerInProfile turns on the devtools server without a connection prompt, keeping other prefs".

### M3. The server's socket and its address

**Firefox.** A `--start-debugger-server` argument starting with `/` becomes a Unix socket, created with mode 0666. A socket address holds 104 bytes including the terminator. Windows has no Unix sockets there, so only a TCP port works. Firefox doesn't record where the server listens, and the server asks for no credentials while granting chrome privileges.

**Symptom.** Any local user could take over Firefox through a world-writable socket, a long path fails to bind, and a later run can't find the server.

**Workaround.** The socket sits in a `mkdtemp` folder (mode 0700), in the profile when the path fits in 103 bytes or Firefox is sandboxed, otherwise in the temp directory. Windows gets a free `127.0.0.1` port. The address is recorded in `<profile>/lavaduct-debugger.json`, and leftovers from a previous server are cleaned up.

**Source.** `src/firefox/rdp.ts` `MAX_SOCKET_PATH`, `SERVER_FILE`, `claimServerAddress`, `forgetServer`. Commit `e070759`.

**Tests.** `test/firefox-rdp.test.js`: "a devtools server on a Unix socket is reached by its path" (skipped on Windows). Address placement is exercised by `test/cli-temporary-install.test.js`.

### M4. The devtools protocol's framing and ordering

**Firefox.** Each packet is a decimal byte count, a colon and that many bytes of UTF-8 JSON, so a chunk can end mid-character. Replies carry only the actor that sent them, with no request ID, and an event can arrive before the reply that announces it.

**Symptom.** Garbled or misattributed replies, and lost events.

**Workaround.** A byte-counting packet reader, one request in flight at a time (a timed-out request drops the connection, since a late reply would be taken for the next request's), and watched event types kept whether they arrive before or after their reply.

**Source.** `src/firefox/rdp.ts` `PacketReader`, `request`, `watchEvents`, `takeEvent`. Commits `e070759`, `e40b4fd` (events).

**Tests.** `test/firefox-rdp.test.js`: "an add-on is installed over a devtools connection whose packets arrive split mid-character", "a watched event is handed over whether it arrives before or after the reply that names it", "something other than a devtools server on the address is refused, not waited on forever".

### M5. A temporary add-on lives only as long as its Firefox

**Firefox.** Temporary add-ons load from where they lie and disappear when Firefox quits; restarting Firefox drops all of them.

**Symptom.** A second temporary install that restarted Firefox would unload the first, and deleting the output folder breaks the add-on.

**Workaround.** A later temporary install attaches to the Firefox an earlier one started, through the recorded address, and loads its add-on alongside the others. The CLI tells the user to keep the output folder in place.

**Source.** `RdpSession.attach` in `src/firefox/rdp.ts`; `installTemporarily` in `src/convert.ts`. Commits `e070759`, `2f42a38` (an earlier BiDi attach from `8c38a89` was replaced).

**Tests.** `test/cli-temporary-install.test.js`: "a temporary install doesn't flag the browser as automated, and the next one joins the same Firefox".

### M6. What only WebDriver BiDi can do

**Firefox.** The devtools addons actor's `uninstallAddon` only removes temporary add-ons, and the protocol has no command to close Firefox. BiDi's `webExtension.install` exists from 137 but installs temporarily only from 138. BiDi writes its port to `WebDriverBiDiServer.json` in the profile (which can go stale after a crash), listens on IPv4 loopback only, and may drop the connection before answering `browser.close`.

**Symptom.** `--uninstall` of a normal add-on, and closing Firefox at the end of `--headless`, would be impossible over the devtools server. An older Firefox would install the add-on permanently through BiDi.

**Workaround.** `--uninstall` and `--headless` start a windowless Firefox with `--remote-debugging-port 0`, read the port file (deleting a stale one first), connect to `ws://127.0.0.1:<port>/session`, refuse a Firefox older than 138, and tolerate the dropped close.

**Source.** `src/firefox/bidi.ts` `BidiSession` (`872b4b4`); `uninstallAddon` in `src/cli.ts` (`7420683`); the reason recorded in `2f42a38`.

**Tests.** `test/firefox-bidi.test.js`: "a headless session installs and uninstalls an unpacked add-on". `test/cli-temporary-install.test.js`: "--install --headless loads the add-on temporarily into Firefox, then quits it".

---

## N. Native messaging

### N1. Firefox reads its own host manifests

**Firefox.** Firefox looks for host manifests in its own places (`~/Library/Application Support/Mozilla/NativeMessagingHosts` on macOS, `~/.mozilla/native-messaging-hosts` on Linux, `HKCU\Software\Mozilla\NativeMessagingHosts\<name>` on Windows, then the machine-wide equivalents) and expects `allowed_extensions` with add-on IDs where Chrome uses `allowed_origins`. The per-user manifest wins.

**Symptom.** `connectNative` and `sendNativeMessage` fail even though the native app is installed for Chrome.

**Workaround.** For each host name the add-on's code uses, if the Chrome host manifest allows the extension's Chrome ID and names a program that exists, the add-on ID goes into the Firefox manifest: an existing per-user one is extended, a machine-wide one is copied into a per-user one that keeps its add-ons, otherwise a new one points at Chrome's program. Chrome's manifests are never touched, and `--uninstall` takes the ID out again once no profile has the add-on.

**Source.** `src/firefox/native-hosts.ts` `registerNativeHosts` (`b57f22f`); called from `src/convert.ts` since `3207f90`.

**Tests.** `test/native-hosts.test.js`: all six.

### N2. Hosts are started with different arguments

**Firefox.** Firefox passes a host the manifest path and the add-on ID; Chrome passes the caller's origin.

**Symptom.** A host that checks its caller may still refuse the Firefox add-on. Claude in Chrome's two hosts answered `pong` to Firefox-style arguments.

**Workaround.** None possible from the add-on side; it's documented.

**Source.** `src/firefox/native-hosts.ts` header comment; `docs/design.md` "Native messaging". Commit `b57f22f`.

**Tests.** None.

---

## O. Reading storage.local for --logs

`--logs` reads a `--debug` build's ring buffer straight out of the profile. See [[Testing and Debugging]].

### O1. `storage.local` is an IndexedDB database of the add-on's UUID origin

**Firefox.** The data is at `storage/default/moz-extension+++<uuid>^userContextId=4294967295/idb/3647222921wleabcEoxlt-eengsairo.sqlite` (the file name hashes the database name `webExtensions-storage-local`). The ID-to-UUID map is a JSON string inside the `extensions.webextensions.uuids` pref in `prefs.js`, which Firefox writes only when it saves prefs.

**Symptom.** The log can't be found from the add-on ID alone.

**Workaround.** The UUID is read from `prefs.js` (JSON inside a JavaScript string literal), and the error says when Firefox hasn't saved its prefs yet.

**Source.** `src/firefox/storage.ts` `addonUuid`, `readDebugLog`. Commit `f4af135`.

**Tests.** `test/storage-read-debug-log.test.js`: "an add-on the profile has no UUID for is reported by its ID", "an add-on that never stored anything is reported". `test/cli-profile-commands.test.js`: "--logs prints a --debug build's log from a profile directory".

### O2. The live database is locked, and recent rows sit in the WAL

**Firefox.** On macOS and Linux Firefox holds an exclusive lock on the database. Recent writes are only in the `-wal` file, and opening the database at all would leave a `-shm` file in the profile. IndexedDB lets the `-wal` reach 5,000 pages (about 20 MB), then SQLite truncates it, at any moment while Firefox runs.

**Symptom.** "database is locked", missing entries, or a modified profile. A truncation during the copy hung `--logs` for good: `copyFileSync` asks libuv for the size the file had when the copy began, and once the file shrinks every read past its end returns nothing and the loop asks again.

**Workaround.** The database and its `-wal` are copied to a scratch folder (copied again if Firefox wrote to them mid-copy, up to five tries) and the copy is read with `node:sqlite`. `copyToEnd` reads each file up to wherever it ends now instead of using `copyFileSync`; a copy that came out short fails the size check and is taken again.

**Source.** `src/firefox/storage.ts` `copyDatabase`, `copyToEnd`, `queryValue`. Commits `f4af135`, `047e5da`.

**Tests.** `test/storage-read-debug-log.test.js`: "reads while another connection holds the database's exclusive lock, as Firefox does", "reads a log that only reached the -wal file of a running Firefox", "leaves the profile exactly as it was". `test/storage-wal-shrinks-during-copy.test.js`: "a -wal that SQLite truncates while it's being copied doesn't hang the read".

### O3. Large values move out of the row

**Firefox.** A value whose compressed size could pass 1 MiB goes to `<db>.files/<id>` in Snappy's framing format, and the row holds an index into its `file_ids`. Firefox's CRC-32C is never inverted, so its frame checksums are the complement of the specification's.

**Symptom.** Big logs unreadable, or rejected for bad checksums.

**Workaround.** The external file is followed and decoded; frames pass with either checksum.

**Source.** `src/firefox/storage.ts` `readExternalValue` (`f4af135`); `src/firefox/snappy.ts` `firefoxCrc32c`, `snappyDecompressFramed` (`02452dd`).

**Tests.** `test/storage-read-debug-log.test.js`: "reads a log over 1 MiB that IndexedDB moved into the .files directory". `test/storage-snappy.test.js`: "a framed stream with spec checksums decompresses too", "a framed chunk whose checksum doesn't match is rejected".

### O4. Keys, rows and values in Firefox's own formats

**Firefox.** Keys use IndexedDB's key encoding over UTF-16 code units with trailing zero bytes trimmed. Row values are raw Snappy blocks. Values are SpiderMonkey structured clones. A clone starts with a header pair (tag `0xfff10000`) whose data was the scope alone until Firefox 162. Since then ([bug 2061903](https://bugzilla.mozilla.org/show_bug.cgi?id=2061903)) the scope is the low 16 bits and the clone format version, 9, the high 16; clones written earlier read as version 0.

**Symptom.** The row isn't found, or can't be decoded. Before `c48ff2e` the reader took the header's whole data word for the scope, so it refused everything Firefox 162 wrote with "Structured clone has an invalid scope (589827)" (`0x90003`: version 9, scope 3).

**Workaround.** An IndexedDB key encoder, a raw Snappy decoder, and a structured-clone reader for the plain data the ring holds (objects, arrays, Latin-1 and UTF-16 strings, numbers, booleans, null, undefined, back-references). The reader splits the header into scope and version and refuses a version above 9, as Firefox refuses one newer than its own.

**Source.** `src/firefox/idb-key.ts` `encodeIdbStringKey`; `src/firefox/snappy.ts` `snappyDecompressRaw`; `src/firefox/structured-clone.ts` `readStructuredClone`. Commit `02452dd`; the versioned header `c48ff2e`.

**Tests.** `test/storage-idb-key.test.js`, `test/storage-snappy.test.js`, `test/storage-structured-clone.test.js` ("a clone whose header carries the format version, as Firefox 162 writes it, decodes", "a clone in a format version newer than the reader knows is refused").

---

## P. AMO

See [[AMO Signing]].

### P1. A token lives at most 300 seconds

**Firefox/AMO.** AMO refuses a JWT whose `exp` is more than 300 seconds after `iat`, and clock skew gives a 401.

**Symptom.** One token couldn't last through a signing wait.

**Workaround.** A fresh HS256 token for every request, retries included. A 401 on upload points at the key, the secret and the system clock.

**Source.** `src/sign/jwt.ts` `amoJwt` (`1167358`); `amoFetch` in `src/sign/amo.ts` (`5c345ab`).

**Tests.** `test/amo-jwt.test.js`: both. The fake AMO in `test/amo-sign.test.js` checks the token on every request.

### P2. The unlisted flow, and downloads that need the token

**Firefox/AMO.** Uploads are validated asynchronously, the file name must end in `.xpi`, `PUT /addons/addon/<guid>/` creates the add-on or a version, and the version is polled until its file is `public` or `disabled`. Unlisted files are served only to their developer, so the download needs the JWT too.

**Symptom.** A rejected upload, or a 404 on download.

**Workaround.** The v5 flow as web-ext does it, with the token on the download.

**Source.** `src/sign/amo.ts` `uploadForValidation`, `submitVersion`, `awaitSignature`. Commit `5c345ab`.

**Tests.** `test/amo-sign.test.js`: "a new add-on is uploaded, submitted, signed and downloaded into the output dir", "validation errors come back as amo-validation issues and use up no version", "a version AMO disables is reported as rejected and no signed file is written".

### P3. AMO never takes a version number twice

**Firefox/AMO.** A version used once for an add-on, even one rejected or deleted, is refused with a 409 whose wording depends on the language.

**Symptom.** Re-signing changed contents under the same upstream version fails.

**Workaround.** Every submitted version is recorded per add-on, and a fourth component one past the highest recorded is added (1.2.3 becomes 1.2.3.1), up to five retries; with four components already, the run asks for `--addon-version`. Requests send `Accept-Language: en-US` so the 409 can be recognized. Unchanged contents never reach AMO: signed files are cached by the SHA-256 of the packed `.xpi`, which the deterministic zip writer keeps stable (`bf53fd0`).

**Source.** `src/sign/amo.ts` `bumpFourthComponent`, `signWithAmo`. Commit `5c345ab`.

**Tests.** `test/amo-sign.test.js`: "a version AMO already has (409) is bumped in the fourth component and resubmitted", "a used four-part version can't be bumped and fails with a hint", "an unchanged add-on is served from the signed cache without contacting AMO". `test/zip-write.test.js`: "packing the same tree twice gives identical bytes, regardless of mtimes".

### P4. An add-on ID belongs to whoever submits it first

**Firefox/AMO.** Another account gets a 403 on the PUT. The ID of a deleted add-on is burned ("Duplicate add-on ID found."). IDs must look like an email address or a `{UUID}` and fit in 80 characters.

**Symptom.** Two people converting the same extension would collide on AMO.

**Workaround.** The derived ID is `<chromeId>.<salt>@lavaduct`, where the salt is eight random hex characters created once per user; it's checked against AMO's rules before anything is uploaded.

**Source.** `src/sign/addon-id.ts` `deriveAddonId`, `isAmoAddonId` (`1167358`); 403 and duplicate handling in `src/sign/amo.ts` (`5c345ab`).

**Tests.** `test/addon-id-derive.test.js`: "two users converting the same extension get different IDs", "a derived ID longer than AMO allows is an error that points at --addon-id". `test/amo-sign.test.js`: "a 403 on submission says the add-on ID belongs to another AMO account", "an add-on ID that was deleted on AMO is reported, not bumped around".

### P5. Roughly ten submissions an hour

**Firefox/AMO.** AMO answers 429 with `Retry-After`, in seconds or as a date.

**Symptom.** Batch runs fail partway.

**Workaround.** The request waits out `Retry-After` (60 seconds when it's missing), says so, and retries.

**Source.** `amoFetch` in `src/sign/amo.ts`. Commit `5c345ab`.

**Tests.** `test/amo-sign.test.js`: "a 429 is waited out for Retry-After and the request retried".

### P6. Signing isn't instant

**Firefox/AMO.** Unlisted add-ons are signed automatically, but not immediately.

**Symptom.** A run blocks indefinitely, or uploads again each time it's retried.

**Workaround.** The submission is recorded before polling starts. After 15 minutes the run prints the status URL and exits 1; the next run with the same contents resumes polling that version instead of uploading again.

**Source.** `src/sign/amo.ts` `DEFAULT_APPROVAL_TIMEOUT_MS`, `signWithAmo`. Commit `5c345ab`.

**Tests.** `test/amo-sign.test.js`: "signing that outlasts the approval timeout is pending, and the next run resumes without uploading".

### P7. AMO answers 404 to status polls for unlisted versions

**Firefox/AMO.** Since late October 2026, AMO answers 404 when a client polls an unlisted version for its signing status ([web-ext#3913](https://github.com/mozilla/web-ext/issues/3913)), even for a version it signed.

**Symptom.** The amo route can't fetch a file AMO did sign; the Developer Hub still offers it for download.

**Workaround.** None in the code. `awaitSignature` reads a 404 as "AMO no longer has this version", so the run ends with "AMO lost track of version ... right after accepting it", and a rerun submits the next fourth-component version. The README documents the problem.

**Source.** `src/sign/amo.ts` `awaitSignature` (`5c345ab`); README note since `c812a98`.

**Tests.** `test/amo-sign.test.js`: "a pending version that AMO no longer has is replaced by a fresh submission" covers the deleted-version reading, not this bug.

### P8. AMO wants `data_collection_permissions`

**Firefox/AMO.** AMO warns when a new add-on's manifest lacks `browser_specific_settings.gecko.data_collection_permissions`.

**Symptom.** A warning on every submission. lavaduct can't know what a third-party extension collects.

**Workaround.** The key is written only with `--data-collection` (for example `--data-collection none`); otherwise AMO's warning is passed on.

**Source.** `src/manifest/manifest.ts` `transformManifest`. Commit `5ef7a71`.

**Tests.** `test/manifest-transform.test.js`: "data_collection_permissions is written only when asked for".

---

## Where the docs disagree with the code

- `docs/design.md` (manifest transform) says DNR rules using `domains` or `excludedDomains` are dropped; the code renames them (I2) and drops `topDomains` and `excludedTopDomains`, which the design doesn't mention. It also lists 5,000 dynamic and 5,000 session rules among the limits `dnr.ts` applies; only the three static limits exist (I6). README drift as well: the README and the design give "Firefox would otherwise ignore them" or "drops invalid static rules silently" as the reason, where `dnr.ts` says Firefox ignores the unknown key, so the rule matches more (I1).
- README drift: "What the conversion changes" in the README, and `docs/design.md`, say `chrome-extension://` URLs in the sources become `moz-extension://` without exception. Concrete-host URLs are deliberately left alone (D1), and URLs built from `runtime.id` become `runtime.getURL` calls (D3).
- `docs/design.md` describes the page bridge as viaduct-cli's `oauth-bridge.ts`. `4964200` rewrote it; little beyond the module name and `deriveChromeId` came over.
- `docs/design.md` says a message to another extension's ID fails as in Chrome. That needs the Chrome ID; without a manifest `key`, messages to any ID reach the add-on (E1).
- README drift: the README's AMO section says the amo route "can fail to fetch" a signed file during web-ext#3913. It doesn't say what happens next: the run fails with "AMO lost track of version ..." and a rerun submits a new version (P7).
- README drift: the README says the shim covers `chrome://favicon` URLs. It also covers MV3's `/_favicon/?pageUrl=` and `chrome://favicon2/` (F3); `docs/design.md` does mention `_favicon`.

## See also

- [[Runtime Shim]], for how each shim part is gated and installed
- [[Manifest Transform]], for the full manifest and DNR rewrite
- [[OAuth Bridge]], for the page bridge and framed sites
- [[Install and Profiles]] and [[AMO Signing]], for the install routes
- [[Tested Extensions]], for the extensions behind the symptoms
- [[Limitations and FAQ]], for what no workaround can fix

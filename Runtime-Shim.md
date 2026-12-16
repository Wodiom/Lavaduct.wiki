# Runtime Shim

The runtime shim is the script lavaduct loads ahead of an add-on's own code in its background, its content scripts and its extension pages. It covers the places where Firefox's extension API differs from Chrome's. Firefox already implements most of `chrome.*`, including the callback-style `chrome` namespace, blocking `webRequest`, `scripting` with `world: "MAIN"` and declarativeNetRequest, so this shim is far smaller than viaduct's Safari one. Most of it defines members Firefox lacks. A few parts emulate whole APIs on top of the ones Firefox has: `chrome.sidePanel`, `chrome.offscreen`, `chrome.debugger`, `proxy.settings`, `chrome.declarativeContent`, `storage.session` outside the background, and the messaging and lifecycle of a background that used to be a service worker.

Everything on this page shipped in v0.1.0 unless its commit is one of the November 2026 hunts'. The overnight hunt's shipped in v0.1.2 and v0.1.3, and the round of 2026-11-14 in v0.1.4. The commit hashes point at the change that introduced each behavior (`git show <hash>` tells the story); [[Release History]] has the release view.

## Files

| Source | What it is | In the converted add-on |
|---|---|---|
| `src/runtime/firefox-compat-shim.js` | The shim: about 4,900 lines of plain JavaScript in one function, no build step | `lavaduct-compat-shim.js` (`SHIM_FILENAME`) |
| `src/runtime/cdp-emulation.js` | The `chrome.debugger` emulation, about 2,270 lines | Spliced into the shim for add-ons that use the API |
| `src/runtime/pac-sandbox.js` | The page that runs PAC scripts for the `proxy.settings` emulation | `lavaduct-pac.html` and its script, written by `writePacSandbox` for add-ons that use `proxy.settings` (`d41cded`) |
| `src/runtime/debug-ring.js` | The persistent debug logger | Spliced into the shim for `--debug` builds |
| `src/runtime/shim.ts` | The generator (`writeShim`, `injectShimIntoHtmlPages`, `wireBackground`) and the detectors that decide what goes in | Build time only |
| `src/templates/*.js` | Page bridge, frame view and frame grants | Separate `lavaduct-page-bridge*.js` files, see [Templates that ship beside the shim](#templates-that-ship-beside-the-shim) |
| The input's `manifest.json` | The manifest as the extension shipped it, byte for byte | `lavaduct-chrome-manifest.json` (`CHROME_MANIFEST_FILE`), written by `stageChromeManifest` when a staged script or `.wasm` names `manifest.json`, so the add-on can read back its own manifest ([[Firefox Quirks]] D10, `3570e02`) |

The shim was written for Firefox in `d8947c5`. The generator and the debug ring came over from viaduct-cli in `18321aa` and were cut down to what Firefox needs in `80cda35` (background wiring, HTML injection) and `d8947c5` (debug ring).

## Where the shim runs

| Context | How the shim gets there | Code | Commit |
|---|---|---|---|
| Background from a service worker | First entry of `background.scripts`, ahead of the hoisted `importScripts` targets, the webpack chunks and the worker | `wireBackground` | `80cda35`; chunk order `4473416` |
| Existing `background.scripts` | Prepended once. When a manifest has both `scripts` and `service_worker`, `service_worker` is dropped, since Firefox prefers `scripts` and such a manifest was written with Firefox in mind | `wireBackground` | `80cda35` |
| `background.page` | Treated like any other extension page | `injectShimIntoHtmlPages` | `18321aa` |
| Content scripts | First file of every `content_scripts[].js` that runs in the isolated world. `world: "MAIN"` entries are skipped, because extension APIs don't exist in the page's world | `transformManifest` (`contentScriptPrepend`) | `5ef7a71` |
| Extension pages | `<script src="/lavaduct-compat-shim.js"></script>` at the top of `<head>` in every `.html` and `.htm` file, nested directories included. The root-absolute `src` resolves from any depth. A file with no doctype, `<html>`, `<head>`, `<body>` or `<script>` is a fragment the add-on inserts with `innerHTML`, not a page, and is left alone (`e6b2a9e`) | `injectShimIntoHtmlPages` | `18321aa`, simplified in `80cda35` |

The shim has to run before the add-on's code. Some parts capture listeners as the add-on registers them (`runtime.onInstalled`, `action.onClicked`, `runtime.onMessage`), and others must exist when top-level code first looks for them (`ServiceWorkerGlobalScope`, `clients`, the enum objects). In a page, a classic script at the top of `<head>` runs before deferred and module scripts. `insertAtHeadStart` skips a `<head>` inside an HTML comment, where an injected script would never run, and in a page with no `<head>` tag it inserts after the doctype, because anything other than whitespace or comments ahead of `<!DOCTYPE html>` drops the page into quirks mode. A page with neither gets the tag at the top, after a leading byte order mark, which only declares UTF-8 at the very start of the file (`101f9bb`). Pages are read and written as latin1, one character per byte, so a page in windows-1252 or another charset keeps its bytes; the tags looked for and the markup inserted are ASCII either way (`23b7d31`).

The order inside `buildAddon` (`src/convert.ts`) matters in two places. The source rewrites run before the shim file exists, so the `chrome-extension:` scheme swap ([[Input Handling]]) never touches the shim, which carries `chrome-extension://` strings on purpose. And the page bridge adds its content-script entries after `transformManifest` has prepended the shim, so the bridge's relay runs without one ([[OAuth Bridge]]).

## How the shim is built

`writeShim(dir, config)` writes the output of `shimSource()` into the staged add-on:

1. `scanUsage(dir)` reads the staged sources. Favicon URLs are looked for in `.js`, `.mjs`, `.html`, `.htm` and `.css`, everything else only in scripts. The shim's own file is skipped.
2. The settings become a JSON literal that replaces `__SHIM_CONFIG_JSON__`, so nothing from the manifest is ever interpolated into code. `JSON.stringify` leaves U+2028 and U+2029 raw, and both end a line inside a JavaScript string, so they are escaped.
3. Two splices are plain string replacements. `--debug` flips `var __SHIM_DEBUG__ = false;` to `true` and replaces the `// __SHIM_DEBUG_RING__` line with `debug-ring.js`. When `usesDebugger` holds, `cdp-emulation.js` replaces the `// __SHIM_DEBUGGER__` line, which sits after every other install call. A build without them never contains their source (`c372485`).

| `CONFIG` field | Set from | Turns on |
|---|---|---|
| `sidePanelPath` | `side_panel.default_path`, else the page `derivePanelPage` found | The default page `sidePanel` reports and opens |
| `noDefaultPanel` | `derivePanelPage` found a page, which means the manifest declares no panel for all tabs | Panels that belong to a tab |
| `panelQuery` | `--panel-query`, else `derivePanelWindowQuery` | The query added to the panel page |
| `extensionId` | The Chrome ID (`deriveChromeId`) | `chrome-extension://<id>/_favicon/` URLs; the backend `Origin` value |
| `favicon` | A `chrome://favicon` or `_favicon/` reference | The `fetch` wrapper and the `<img>` fixer |
| `offscreen` | `.offscreen` or `["offscreen"]` in a script | The offscreen emulation and the `getContexts` wrapper |
| `newTab` | A quoted `chrome://newtab` literal (`new-tab`, a `-page` suffix and a trailing slash allowed) | The `tabs` and `windows` wrappers |
| `newTabPage` | `chrome_url_overrides.newtab`, when `newTab` is set | `chrome://newtab` in `tabs.update` and `windows.create` lists becomes the add-on's page (`3bc0921`) |
| `shortcutsPage` | A quoted `chrome://extensions/shortcuts` or `configureCommands` literal | Those URLs open `commands.openShortcutSettings()` (`3bc0921`) |
| `sidePanel` | `sidePanel` in the Chrome manifest's permissions, a `side_panel` page, or a panel page found in the code | `chrome.sidePanel` (`2e552c1`) |
| `serviceWorkerScope` | The background was a worker and a script names `ServiceWorkerGlobalScope` | `ServiceWorkerGlobalScope`, `skipWaiting` |
| `serviceWorkerScript` | `background.service_worker`, when the background was a worker | The worker's `scriptURL`, `register()` matching, lock names |
| `serviceWorkerClients` | The background was a worker and a script uses `self.clients`, `clients.matchAll(` and the like, a destructured `clients`, or `navigator.serviceWorker` | `clients` in the background, `navigator.serviceWorker` in pages |
| `serviceWorkerRegistration` | The background was a worker, a script reads `self.registration` for `active`, `installing`, `waiting`, `scope`, `addEventListener`, `update` or `unregister`, and no script touches `.pushManager` | `self.registration` |
| `serviceWorkerSelf` | The background was a worker, and a script reads `.serviceWorker.state` on any receiver, or reads the registration with no `.pushManager` anywhere | `self.serviceWorker` (`e19fe9c`) |
| `serviceWorkerLifecycle` | The background was a worker and a script uses `install` or `activate` listeners or handlers, or `skipWaiting` | `skipWaiting`, `oninstall`/`onactivate`, install then activate once per version (`e88cb75`) |
| `serviceWorkerController` | `serviceWorkerClients`, and neither the worker nor a script it imports handles `fetch` (`workerHandlesFetch`) | `navigator.serviceWorker.controller` (`197b19b`) |
| `serviceWorkerManifest` | The background was a worker and a script names `service_worker` | `getManifest().background.service_worker` (`63b1c54`) |
| `storageGlobalsAssigned` | The background was a worker and a script assigns `self.localStorage` or `self.sessionStorage` | Those globals made assignable in the background (`78b1480`) |
| `serviceWorkerLocks` | The background was a worker and a script uses `navigator.locks` | Lock name translation |
| `externalIds` | `externally_connectable.ids`, `[]` when the key exists without `ids`; unset without the key | The `onMessageExternal`/`onConnectExternal` sender filter (`b6b4b0c`) |
| `injectShim` | A script calls `executeScript`, `registerContentScripts` or `updateContentScripts` | The shim listed first in files the add-on injects (`839aea3`) |
| `declarativeContent` | `declarativeContent` in the Chrome manifest's permissions, and a script names it | The `declarativeContent` emulation (`e3ea558`) |
| `reservedSessionRules` | The Chrome ID is known, or the frame grants are in the build | lavaduct's own session rules (2147480001, 2147480100 to 2147480199) hidden from `getSessionRules` and `removeRuleIds` (`d6817fb`) |
| `menuActionContext` | A quoted `"browser_action"` in a script | The `menus` context mapping for MV3 (`8dc99c2`) |
| `contentBodyJson` | A script calls `.json()` | `json()` parsed in the content script's realm (`e92b14c`) |
| `storageClone` | A script names `storage.local`, `storage.sync` or `storage.session` | The `storage.*.set` wrapper: getter values and the clone fallback (`b058e85`, `6639665`) |
| `proxySettings`, `pacPage` | A script names `proxy.settings` | The `proxy.settings` emulation and its PAC page (`d41cded`) |
| `pageEventDetail` | A script makes a `CustomEvent` (`new CustomEvent`, `initCustomEvent`) | Page-realm copies of content scripts' event details (`d0515d8`) |
| `ownIdSelectors` | A script reads `runtime.id` and calls `querySelector`, `querySelectorAll`, `matches`, `closest` or `webkitMatchesSelector` | Selectors refused over the add-on's own ID retried with it quoted or escaped (`aaea09f`) |
| `falsyListenerArgs` | A script passes `addListener` a last argument that can be false | Trailing falsy arguments dropped from every event's `addListener` (`6cb88a9`) |
| `browserActionAlias` | A script reads a member of `browserAction` | `browserAction` as Firefox's `action` where it's missing (`c87e1db`) |
| `promiseOnlyCalls` | The names of promise-only methods the scripts call (`getBadgeTextColor`, `setPopup`, `discard` and the rest) | Chrome's callback accepted on them (`45d8ff5`) |
| `sessionAccess` | A script names `setAccessLevel` | The `storage.session` stand-in and the background's answers (`28fdbcd`) |
| `defaultCookieStore` | A script names `cookieStoreId` (the shim also checks the manifest lacks `cookies`) | `firefox-default` retried without the ID (`37529a8`) |
| `userScriptEvents` | `userScripts` in `permissions` or `optional_permissions` | Stand-in events and the USER_SCRIPT prelude |
| `webpackChunkGlobal` | `workerChunkGlobal`: a classic worker that calls `importScripts` and declares a `webpackChunk*` global | Chunk replay |

"The background was a worker" means the Chrome manifest had `background.service_worker` and neither `scripts` nor `page`. Detection is a regular expression over the staged files, so code that builds these names at runtime isn't seen.

One file serves every context, and each part checks where it is running: `isExtensionPage` (a `moz-extension:` document), `isTopFrame`, and `isBackground`. `detectBackground()` answers the last from `/_generated_background_page.html` (the page Firefox generates for `background.scripts`), the manifest's own `background.page`, or `extension.getBackgroundPage() === window`.

## Rules the shim follows

1. Nothing throws out of it. The shim runs ahead of code it doesn't own, and a half-installed shim leaves that code calling members that were never defined. The whole file is one function. Each `install*()` call at the bottom sits in its own `try`, so one failing part doesn't stop the others, and the failure goes to `dbg()`. Reads of Firefox objects that might throw are wrapped as well.
2. It installs once per global. Content scripts evaluate the shim once per matching `content_scripts` entry, all in the same sandbox. The first run defines `__firefoxCompatShim` on the global, and later runs return at once.
3. It defines and never replaces. `defineMissing(obj, name, value)` writes only where `obj[name]` is null or undefined, so if Firefox ships `sidePanel` or `offscreen` one day, Firefox's implementation wins.
4. It wraps a Firefox member for one of three reasons: an argument Chrome accepts and Firefox refuses (runtime DNR rules, `chrome://newtab`, `OFFSCREEN_DOCUMENT`, lock names), an answer Chrome gives and Firefox doesn't (`storage.managed.get`, `onInstalled`), or keeping the shim's own messages away from the add-on's listeners. Wrapped events keep a map from the add-on's function to its wrapper, so `removeListener` and `hasListener` work with the function the add-on holds.
5. Parts with side effects are emitted only for code that needs them. Anything that changes behavior beyond adding a missing member goes in only when `scanUsage` finds a use for it: the favicon `fetch` wrapper, the new tab wrappers, and everything that makes the background look like a service worker. A `clients` global alone is enough to make code believe it runs in a worker.
6. It patches both namespaces. In MV2 extension pages Firefox's `chrome` and `browser` are separate objects; everywhere else they are one. The shim collects both into `namespaces` and patches each, and its own calls go through the first, promise-returning one (`api`, normally `browser`).
7. Emulated methods follow Chrome's callback contract. Chrome's async methods take an optional trailing callback and return a promise when there is none, and `respond(ns, promise, cb, spread)` gives every emulated method that shape. On failure the callback runs with `runtime.lastError` set. Firefox's `lastError` is a getter without a setter, so `withLastError` shadows it with a data property while the callback runs and puts the original descriptor back afterwards. A callback that throws is rethrown from a `setTimeout` (`invoke`), so the error surfaces the way it would from a native callback instead of vanishing into a promise chain.
8. The shim's messages stay internal. Every page of the add-on hears every runtime message, so the shim's own traffic (the sidebar's `openForTab` request, `chrome.debugger` calls and reports) would reach the add-on's `onMessage` listeners. `hideInternalMessages(key, internal)` wraps `runtime.onMessage.addListener`, `removeListener` and `hasListener` so the add-on's listeners never see a message carrying one of the shim's keys, and registers the shim's own listener underneath. In an MV2 page it registers on one namespace only, since a listener on either hears every message (`332d83b`, generalized from the copy `chrome.debugger` had in `c372485`).
9. It keeps the event page awake while Chrome would. Firefox suspends an event page after 30 idle seconds, frames included, and any extension API call resets that timer. While something Chrome keeps running is in progress (an offscreen document, a `waitUntil` promise, an attached debugger session), the shim calls `runtime.getPlatformInfo()` every 20 seconds.

## API catalog

Every API surface the shim and its spliced parts touch. In the Kind column, backfill means the shim defines a member Firefox lacks, emulate means it implements a Chrome API or behavior on top of other Firefox APIs, and wrap means it puts a function in place of a Firefox member and forwards to it. "In the build when" is the conversion-time condition; each part also checks its context at runtime.

| Surface | Kind | What the shim does | Runs in | In the build when | Commit |
|---|---|---|---|---|---|
| `chrome.sidePanel`: `open`, `close`, `setOptions`, `getOptions`, `setPanelBehavior`, `getPanelBehavior`, `getLayout`, `onOpened`, `onClosed` | emulate | Maps the panel onto Firefox's sidebar (`sidebarAction`), or a popup window when the add-on has no sidebar | Extension pages, background | The `sidePanel` permission, a `side_panel` page, or a panel page found in the code | `d8947c5`; tab panels `332d83b`; panel query `c372485`; gate `2e552c1` |
| `action.onClicked`, `browserAction.onClicked`: `addListener`, `removeListener` | wrap | Records the add-on's click listeners, which still go to Firefox, so a sidebar that opens on a tab without a panel can run them for that tab | Background | The manifest declares no side panel and the code sets one per tab | `332d83b` |
| `runtime.onMessage`: `addListener`, `removeListener`, `hasListener` | wrap | Keeps messages carrying a shim key away from the add-on's listeners | Extension pages | A part that messages is in the build (tab panels, `chrome.debugger`) | `332d83b` (first in `c372485`) |
| `chrome.offscreen`: `createDocument`, `closeDocument`, `hasDocument`, `Reason` | emulate | A hidden iframe in the event page | Background | A script names `offscreen` | `d8947c5` |
| `runtime.getContexts`, `runtime.ContextType.OFFSCREEN_DOCUMENT` | wrap; backfill for the enum member | Answers `OFFSCREEN_DOCUMENT` from the offscreen emulation, which Firefox never sees, and adds the member Firefox's `ContextType` lacks | Extension pages | A script names `offscreen` | `4473416`, `13ab7b0` |
| `identity.getAuthToken`, `removeCachedAuthToken`, `clearAllCachedAuthTokens`, `getProfileUserInfo` | backfill | Google's token flow on `launchWebAuthFlow`, with a token cache ([[OAuth Bridge]]) | Contexts with `identity.launchWebAuthFlow` | Always | `d8947c5` |
| `identity.onSignInChanged` | backfill | An event that never fires, so adding a listener doesn't throw | Same | Always | `d8947c5` |
| `identity.AccountStatus`, `storage.AccessLevel`, `runtime.OnInstalledReason.CHROME_UPDATE` and `SHARED_MODULE_UPDATE` | backfill | Chrome's enum objects and keys | Contexts with `identity`, `storage` or `runtime` | Always | `4473416`, `d483d9f` |
| `declarativeNetRequest.DomainType`, `HeaderOperation`, `RequestMethod`, `RuleActionType`, `UnsupportedRegexReason` | backfill | Chrome's enum objects, or Chrome's key spellings added to the object Firefox has | Contexts with declarativeNetRequest | Always | `5fa69a9` |
| `declarativeNetRequest.updateDynamicRules`, `updateSessionRules` | wrap | Leaves out rules Firefox would refuse the whole call over and adapts the rest. The add-on's own ID in a domain condition becomes its `moz-extension:` host; domain entries that are no host name are left out, and a rule whose positive domain list is left empty is dropped | Contexts with declarativeNetRequest | Always | `4473416`; own ID `fadaefb`; non-host domains `50da451` |
| `declarativeNetRequest.setExtensionActionOptions` | backfill | Settles without effect, since Firefox can't show matched-rule counts on the toolbar button | Contexts with declarativeNetRequest | Always | `c5272d0` |
| `declarativeNetRequest.getSessionRules`, `updateSessionRules` `removeRuleIds` | wrap | Hides lavaduct's own session rules (the backend `Origin` rule, the frame grants) from the add-on | Background | The Chrome ID is known or the frame grants are in the build | `d6817fb` |
| `storage.session.setAccessLevel` | backfill | Settles, so code waiting on it carries on; in the background it sets the level the stand-in area checks | Contexts with `storage.session` | Always | `4473416`, `28fdbcd` |
| `storage.session` (stand-in) | emulate | Chrome's session area, answered by the background over a hidden internal message, with `onChanged` and `storage.onChanged` (`"session"`) fed from the background's changes; content scripts refused until the level is `TRUSTED_AND_UNTRUSTED_CONTEXTS`, pages never | Content scripts, and the add-on's pages framed in a site, where Firefox has no `storage.session` | A script names `setAccessLevel` | `28fdbcd` |
| `storage.local`, `sync`, `session`: `set` | wrap | Items holding getters are copied with the getters' values first; on a clone error the call is made again with what Firefox couldn't clone stored as Chrome stores it | Contexts with those areas | A script names one of the areas | `b058e85`, `6639665` |
| `storage.managed.get` | wrap | "Managed storage manifest not found" becomes `{}`, or the defaults passed in | Contexts with `storage.managed` | Always | `4473416` |
| `window.chrome` | backfill | Puts the API on the content script's Xray view of `window` | Content scripts | Always | `4473416` |
| `chrome` in a sandbox page | backfill | An empty object, as Chrome defines `window.chrome` on every page; no namespaces, so code testing for extension APIs still finds none | `moz-extension:` pages with neither `chrome` nor `browser` (manifest sandbox pages) | Always | `07b88a6` |
| `permissions.contains`, `request`, `remove`, `getAll` | wrap | Answers for every permission the transform removes (`UNSUPPORTED_PERMISSIONS`) instead of letting Firefox throw on the unknown name: `true` when the Chrome manifest asked for it and the shim emulates it (`SHIMMED_PERMISSIONS`), else `false`. `request` forwards the rest in the same call, so Firefox keeps the user action it needs to prompt; `remove` answers `false`; `getAll` lists the emulated ones, as Chrome does. A call naming none of them reaches Firefox unchanged | Contexts with `permissions` | A script calls `permissions.*`; the conversion passes the Chrome manifest's permissions as `declaredPermissions` | `d809d50` |
| `webRequest.<event>.addListener` | wrap | Drops `"extraHeaders"` from the extra-info spec, and leaves out a spec that is missing or empty, which `onErrorOccurred` refuses; the add-on's function passes through, so `removeListener` and `hasListener` keep working | Contexts with `webRequest` | A script names `"extraHeaders"` | `2156217`, `82860d9` |
| `webRequest.onErrorOccurred`: `addListener`, `removeListener`, `hasListener` | wrap | Hands the listener a copy of the details with `NS_ERROR_ABORT` as `"net::ERR_BLOCKED_BY_CLIENT"` and `NS_BINDING_ABORTED` as `"net::ERR_ABORTED"`. Other errors keep Firefox's name, and so does a sign-in flow's stopped navigation to a Firefox identity redirect URL. The add-on's function is wrapped once, so `removeListener` and `hasListener` keep working | Contexts with `webRequest` | A script names `net::ERR_BLOCKED_BY_CLIENT` or `net::ERR_ABORTED` | `f04756a`, `82f0329` |
| `runtime.sendMessage`, `tabs.sendMessage`, `postMessage` on ports from `runtime.connect`, `tabs.connect`, `onConnect` and `onConnectExternal`, answers through `sendResponse` or a listener's promise | wrap | Firefox's structured clone is used for anything it can clone; on a clone error the call is made again with the message's JSON copy, the value Chrome delivers. Answers are checked with `structuredClone` before they go, because Firefox fails them silently. Listener wrappers are kept per add-on function, so `removeListener` and `hasListener` work and `return true` still keeps the channel open | Extension pages, content scripts | A script sends or listens for messages | `39a4079` |
| `runtime.sendMessage`, `runtime.connect` | wrap | A first argument equal to the add-on's Chrome ID (any case) becomes `runtime.id`, so the message reaches the add-on itself as in Chrome; a lone string to `sendMessage` stays a message | All contexts | The add-on's code holds its Chrome ID | `d2bf45a` |
| `fetch` | wrap | `chrome://favicon/…` and `/_favicon/?pageUrl=…` return an icon; every other request goes to the native `fetch` untouched | All contexts | The code or CSS names favicon URLs | `d8947c5` |
| `fetch`, `XMLHttpRequest.prototype.open` | wrap | A URL opened at `chrome-extension://<Chrome ID>/` goes to the add-on's own origin; in the add-on's pages its own `/manifest.json`, at either origin, reads `lavaduct-chrome-manifest.json`. A Chrome-origin URL in a query string or body goes out as written | All contexts (the manifest part: extension pages) | Code or `.wasm` names the Chrome ID, or `manifest.json` | `3570e02` |
| `<img>` elements with favicon URLs | emulate | Show a generic globe, then the open tab's or the site's icon | Extension pages (as images are added), any document (on load error) | Same | `d8947c5` |
| `tabs.create`, `tabs.update`, `windows.create` | wrap | Drop a `chrome://newtab` URL so Firefox opens its own new tab page, or put the add-on's own new tab page in its place; `chrome://extensions/shortcuts` opens `commands.openShortcutSettings()` | Contexts with those APIs | A script has a `chrome://newtab` or shortcuts-page literal | `c372485`, `3bc0921` |
| `tabs.create`, `windows.create`, `downloads.download` | wrap | A call with `cookieStoreId: "firefox-default"` that Firefox refuses for lack of `cookies` is made again without it, where that lands in the same store | Contexts with those APIs | A script names `cookieStoreId` and the manifest lacks `cookies` | `37529a8` |
| `tabs.query` | wrap | Drops `frozen: false` from the query, which Firefox's schema refuses, and answers `frozen: true` with no tabs | Contexts with `tabs` | A script names `frozen` | `e9426e0` |
| `downloads.onDeterminingFilename` | backfill | An event that never fires, so downloads keep Firefox's filenames | Contexts with `downloads` | Always | `6f4a845` |
| `management.getSelf`, `management.get` | wrap | The add-on's own info gets its Web Store detail page as `homepageUrl` when Firefox gives none | Contexts with `management` | A Web Store add-on (store `update_url`, no `homepage_url`) whose code reads `homepageUrl` | `4e4a005` |
| `Origin` of the add-on's own requests | emulate | A session rule sets `Origin: chrome-extension://<id>` on the add-on's `websocket`, `xmlhttprequest` and `other` requests; Firefox applies it only where the add-on has host access | Background (the rule covers all of the add-on's requests) | Chrome ID known and the add-on has a DNR permission | `c372485`, wired in `3207f90`; every host `a2ec0f7` |
| `ServiceWorkerGlobalScope`, `skipWaiting` | backfill | The background says it is a worker; the add-on's pages still say no | Background | The background was a worker and a script names `ServiceWorkerGlobalScope` | `c372485`, wired in `3207f90` |
| `skipWaiting`, `oninstall`, `onactivate`, and `install` and `activate` events | backfill; emulate | `install` then `activate`, once per add-on version, after the background's scripts have run, each with a `waitUntil` that keeps the event page awake | Background | The background was a worker and a script uses those listeners, handlers or `skipWaiting` | `e88cb75` |
| `navigator.serviceWorker` | emulate | `ready`, `controller`, `getRegistration(s)`, `register`, `startMessages` and `message` events, on `postMessage` to the event page | Extension pages except the background | The background was a worker and a script uses `clients` or `navigator.serviceWorker` | `4473416`; `controller` `197b19b` |
| `clients` (`matchAll`, `get`, `openWindow`, `claim`), and `message` events on the background's global | emulate | The add-on's pages as `WindowClient`s; their messages arrive as worker `message` events with `source` and `waitUntil` | Background | Same | `4473416` |
| `self.registration`, `self.serviceWorker` | emulate | An active worker and its registration | Background | The background was a worker and a script reads them; the registration is withheld when a script touches `pushManager`, the worker isn't | `4473416`, `e19fe9c` |
| `runtime.getManifest().background.service_worker` | backfill | The background's page in the background, the worker's script elsewhere | All | The background was a worker and a script reads `service_worker` | `63b1c54` |
| `self.localStorage`, `self.sessionStorage` | backfill | Writable properties holding Firefox's storage, so the worker's own assignment doesn't throw | Background | The background was a worker and a script assigns them | `78b1480` |
| `navigator.locks.request` | wrap | A lock named after the event page's location is taken under the worker script's name | Background | The background was a worker and a script uses `navigator.locks` | `4473416` |
| `push` of the worker's `webpackChunk*` array | wrap | Hands chunks queued before webpack's runtime to its `push` when the runtime takes over | Background | A classic worker loads webpack chunks with `importScripts` | `4473416` |
| `runtime.onMessageExternal`, `runtime.onConnectExternal` | wrap | The add-on's listeners hear only the senders `externally_connectable.ids` lists; a refused port is disconnected | Background | The manifest declares `externally_connectable` | `b6b4b0c` |
| `scripting.executeScript`, `insertCSS`, `removeCSS`, `registerContentScripts`, `updateContentScripts`, `getRegisteredContentScripts`, `tabs.executeScript`, `tabs.insertCSS`, `tabs.removeCSS` | wrap | The shim goes first in files injected into the isolated world (a call of its own for MV2's `tabs.executeScript`), and `getRegisteredContentScripts` leaves it out. Every relative file path gets a leading `/`, so it resolves from the add-on's root as in Chrome, not against the calling page | Contexts with those APIs | A script injects files or stylesheets | `839aea3`; root paths `d5cc3b4` |
| `chrome.declarativeContent` | emulate | Rules kept in the background's localStorage and applied on `tabs.onUpdated`: `pageUrl`, `css` and `isBookmarked` conditions; `ShowAction`, `ShowPageAction`, `SetIcon`, `RequestContentScript` | Extension pages; rules applied in the background | The Chrome manifest asks for `declarativeContent` and a script names it | `e3ea558` |
| `proxy.settings`: `get`, `set`, `clear`, `onChange` | emulate | Chrome's config routed through `proxy.onRequest`, PAC scripts run in a sandbox page | Every page; routing in the background | A script names `proxy.settings` | `d41cded`, `e55925e`, `6d28b49` |
| `menus.create`, `update` (and `contextMenus`) | wrap | `"browser_action"` in `contexts` reaches Firefox as `"action"` | Contexts with menus, MV3 only | A script names `browser_action` | `8dc99c2` |
| `browserAction` | backfill | Firefox's `action`, under MV2's name | Every context with `action` | A script reads a member of `browserAction` | `c87e1db` |
| `<event>.addListener` | wrap | Drops trailing falsy arguments, which Firefox's schemas refuse; the listener passes through unchanged | Every event in `chrome` and `browser` | A script passes `addListener` a last argument that can be false | `6cb88a9` |
| `hasListeners` on every event the namespaces hold, three levels down (`runtime.onMessage`, `windows.onRemoved`, …) | backfill; wrap for `addListener` and `removeListener` | Chrome's `hasListeners()`, answered from the functions the add-on added, which pass through unchanged | All contexts | A script calls `.hasListeners()` with no argument | `70ab179` |
| `webNavigation.<event>.addListener` | wrap | A filter without `url` is left out, one with `url` is cut down to it (F34) | Contexts with `webNavigation` | A script names `webNavigation` | `0f36797` |
| `runtime.connect`, `runtime.connectNative`, `tabs.connect` | wrap | The port's `onDisconnect` listeners run with `lastError` set to `port.error`, in Chrome's words for native hosts (E13) | All contexts | A script names both `onDisconnect` and `lastError` | `0f36797` |
| `runtime.lastError`, `extension.lastError` | wrap | Firefox's getter, with `null` read as `undefined` (F35) | All contexts | A script compares `lastError` with `undefined` | `0f36797` |
| `userScripts.*`, `action`/`browserAction` `getBadgeTextColor`, `setBadgeTextColor`, `isEnabled`, `openPopup`, `pageAction.setPopup`, `tabs.discard`, `tabs.ungroup` | wrap | Takes Chrome's trailing callback off methods Firefox only promises and answers it, with `runtime.lastError` on rejection; promise calls unchanged | Contexts with those APIs | userScripts: the Chrome manifest asks for it; the rest: a script names the method | `45d8ff5` |
| `Response.prototype.json`, `Request.prototype.json` | wrap | Read the body as text and parse it in the content script's own realm, on the Xray, so the page keeps Firefox's method | Content scripts | A script calls `.json()` | `e92b14c` |
| `CustomEvent`, `initCustomEvent`, `CustomEvent.prototype.detail` | wrap | An object detail gets a `cloneInto` copy in the page's compartment; the add-on's listeners still get the original | Content scripts | A script makes a `CustomEvent` | `d0515d8` |
| `console.*` methods | backfill | Each method becomes a writable, configurable expando on the content script's Xray, so the add-on can assign it more than once; the page's console is untouched | Content scripts | A script assigns to `console` or passes it on | `ddd4019` |
| Names the content scripts declare and read off `window` or `self` | backfill | Accessors on the Xray onto the sandbox's own globals, for names the window doesn't already have | Content scripts | The manifest's isolated-world scripts declare such a name with `function` or `var` and read it off `window.` or `self.` | `36b195b` |
| ECMAScript built-ins on `window` and `self` (`Object`, `Array`, `Reflect`, `Symbol`, `Promise`, …) | backfill | Accessors on the Xray onto the sandbox's own built-ins, so `self.Reflect === Reflect`; `Function` and the web APIs stay the page's | Content scripts | A script writes onto a built-in through a global alias, and no script names `wrappedJSObject`, `cloneInto`, `exportFunction` or `XPCNativeWrapper` | `4628565`, `8a23ee6` |
| Window methods on the content script's `window` (timers, animation-frame and idle callbacks, `fetch`, `getComputedStyle`, `matchMedia`, the EventTarget methods, …) | backfill | Own copies that run Firefox's method on the window when called with no receiver or with the global | Content scripts | A script takes such a method by name, or reads it off `window` or `self` without calling it | `c5a65ce` |
| DOM prototype and window methods the bundle replaces (`EventTarget.prototype.addEventListener`, `XMLHttpRequest.prototype.open`, `window.fetch`, …) | backfill | Each becomes a writable expando holding the method the object already has, on the interface's prototype, or for names a fill helper picks the object for, on `window` and up the chains of `window`, `document` and its root element, so the add-on can assign it more than once; the page's objects are untouched | Content scripts | A script assigns `Interface.prototype.member =`, or calls a fill helper (Sentry's `fill`) with a literal name | `ad78774` |
| `querySelector`, `querySelectorAll` (`Document`, `DocumentFragment`, `Element`), `matches`, `closest`, `webkitMatchesSelector` (`Element`) | wrap | A selector refused with a SyntaxError is retried once with the add-on's ID quoted as an attribute value, or escaped after `#` or `.`; selectors that parse are untouched | Every context with a DOM; on content scripts' Xrays, so pages never see it | A script reads `runtime.id` and calls a selector method | `aaea09f` |
| `runtime.onUserScriptMessage`, `runtime.onUserScriptConnect` | backfill | Stand-ins that keep listeners until Firefox's runtime grant defines the real events | Extension pages | The manifest asks for `userScripts` | `4473416` |
| `userScripts.register`, `update`, `execute`, `getScripts` | wrap | Add a first code entry, the world's prelude, that gives the USER_SCRIPT world Chrome's `runtime.id`, `lastError`, an `onMessage` and an inert `onConnect`, clones CustomEvent details into whichever world reads them and removes `cloneInto`, `exportFunction` and `createObjectIn`; resolve a literal relative `import()` in registered code against the add-on; `getScripts` hides the entry and reports the original specifiers | Extension pages | Same | `4473416`; imports `6b80f0b`; details and `cloneInto` `b1520e4` |
| `tabs.sendMessage` | wrap | While user scripts are registered, the message also goes, as JSON, to the `onMessage` listeners in each USER_SCRIPT world of the targeted frames through `userScripts.execute`; the first answer from either kind of listener wins | Extension pages | Same | `adb3adf` |
| `runtime.onInstalled`: `addListener`, `removeListener`, `hasListener` | wrap | A repeated `install` on a temporary load becomes `chrome_update`, or `update` for a new version | Background | Always | `2c96733` |
| `runtime.lastError` | wrap | Shadowed with the error while a shim callback runs, then restored | Wherever an emulated method calls back | Always | `d8947c5` |
| `chrome.debugger`: `attach`, `detach`, `sendCommand`, `getTargets`, `onEvent`, `onDetach`, `DetachReason`, `TargetInfoType` | emulate | The DevTools protocol on `scripting`, `tabs`, `webNavigation` and `webRequest` | Extension pages; sessions live in the background | The manifest asks for `debugger` or a script calls it | `c372485`, wired in `3207f90` |
| In an attached tab: `alert`, `confirm`, `prompt`, `console.*`, `error` and `unhandledrejection` | wrap | Dialogs answered in the page and reported; console calls and uncaught errors reported as Runtime events. Each document's response is held until the hooks are in | The inspected page | Same | `c372485`; document hold `fc77f0c` |
| `console.error`, `console.warn`, the global's `error` and `unhandledrejection` | wrap | Copied into the debug log | All contexts | `--debug` | `18321aa`, adapted in `d8947c5` |

The templates add a few more surfaces of their own, listed under [Templates that ship beside the shim](#templates-that-ship-beside-the-shim).

### State the shim keeps

| Key | Area | Part | Holds |
|---|---|---|---|
| `__sidePanelShim` | `localStorage` | sidePanel | `enabled`, the global `path`, `openPanelOnActionClick` |
| `__sidePanelShim:event` | `localStorage` | sidePanel | The sidebar's opened and closed announcements |
| `__sidePanelShim:tab:<tabId>` | `storage.session` | sidePanel | The panel URL each tab was given |
| `__identityShimTokens` | `storage.session` | identity | Tokens keyed by their sorted scopes |
| `__lavaductOffscreenDocument` | `storage.session`, or `localStorage` without the `storage` permission | offscreen | The open offscreen document's URL |
| `__cdpEmulation:sessions` | `storage.session` | debugger | Attached tabs and the domains each has enabled |
| `__viaduct_installed_version__` | `localStorage` (background) | onInstalled | The last version a temporary load reported |
| `__lavaductServiceWorkerVersion` | `localStorage` (background) | worker lifecycle | The version `install` and `activate` last fired for |
| `__lavaductDeclarativeContent` | `localStorage` (background) | declarativeContent | The add-on's rules |
| `proxy.settings` config | `localStorage` | proxy.settings | Chrome's config as the add-on set it |
| `__viaduct_debug_log__` | `storage.local` | debug ring | The log |

Messages and channels: runtime messages carrying `__sidePanelShim:message`, `__cdpEmulation` or `__lavaductSessionArea`, `postMessage` envelopes keyed `__lavaductServiceWorkerMessage`, and the `BroadcastChannel` `__cdpEmulation`.

## chrome.sidePanel on Firefox's sidebar

The conversion turns the panel's page into a `sidebar_action` ([[Manifest Transform]]): from `side_panel.default_path`, or, when the manifest declares no side panel, from the page the code passes to `chrome.sidePanel.setOptions({ path })` (`derivePanelPage`, `c372485`, wired in `3207f90`). The sidebar gets `open_at_install: false`, because Firefox opens a sidebar at install unless told otherwise and Chrome never opens a side panel on its own (`5ef7a71`). At runtime the shim maps `chrome.sidePanel` onto `sidebarAction` (`d8947c5`).

Firefox's sidebar differs from Chrome's side panel in four ways the shim has to absorb. It belongs to a window, not a tab. It opens only from a user action. It has no enable or disable switch. And an add-on can't ask which side it is on.

- `open()` calls `sidebarAction.open()` before anything is awaited, since an `await` would lose the user action Firefox requires. Outside a user action Firefox refuses even when the sidebar is already open, where Chrome's `open()` succeeds, so on a refusal the shim asks `sidebarAction.isOpen()` for that window and resolves if it is (`332d83b`). A panel disabled for the tab rejects with Chrome's message, `No active side panel for tabId: <id>`.
- `enabled`, the global `path` and the `openPanelOnActionClick` behavior live in `localStorage`. Every page of the add-on shares it, and it is synchronous, which the action click handler needs: it has to call `sidebarAction` before it returns. Per-tab options are kept in the memory of the page that set them.
- `setOptions({ path })` calls `sidebarAction.setPanel()`, for the tab when `tabId` is given. `getOptions()` reports the path as the add-on set it, without the query added for Firefox.
- `setPanelBehavior({ openPanelOnActionClick: true })` makes the background toggle the sidebar on `action.onClicked`. An event page woken by a click doesn't run `setPanelBehavior` again, so the listener goes in at startup whenever the stored behavior is on.
- `getLayout()` always answers `{ side: "left" }`, where Firefox starts the sidebar.
- `onOpened` and `onClosed` come from the sidebar document itself. On `DOMContentLoaded` and `pagehide` it writes `__sidePanelShim:event` to `localStorage`, and every other running page of the add-on gets a `storage` event. A suspended background misses them.
- Without a `sidebar_action`, `open()` shows the panel page in a 420 by 720 popup window, and `close()` removes it when called from the page that opened it.

### Panels that belong to a tab

Some extensions declare no side panel and give a tab its own panel from the toolbar button: `setOptions({ tabId, path: "sidepanel.html?tabId=42" })`, then `open()`. Claude in Chrome works this way. Chrome shows that panel on that tab only, and the page often reads its tab from its URL. Firefox's sidebar stays open across tabs and shows the `sidebar_action` page on every tab without a panel of its own, both after a tab switch and when the user opens the sidebar from Firefox's menu. That page has no tab to act on, a state Chrome never shows; Claude's browser tools answered "No tab available" in it.

With `noDefaultPanel` set, three things change (`332d83b`):

1. `setOptions({ tabId, path })` records the tab's panel URL in `storage.session` under `__sidePanelShim:tab:<tabId>` before it calls `setPanel`, so the sidebar page it puts up can find the record. `storage.session` ends with the browser session, as tab IDs do.
2. When the sidebar document loads, it looks up its window's active tab. If the page is that tab's own panel, it becomes the window's panel too (`setPanel({ windowId })`), so it stays up for the window's other tabs instead of giving way to the tabless default. Without a record, a page other than the `sidebar_action` page counts as the tab's own.
3. If the active tab has no panel, the sidebar page asks the background, in a runtime message the add-on's listeners never see, to do what a toolbar click would. The background runs the add-on's recorded `action.onClicked` listeners for that tab, provided it is still the active tab of that window and `openPanelOnActionClick` is off (with it on, Chrome doesn't tell the add-on about clicks), and those listeners give the tab its panel.

An add-on with a panel for all tabs keeps Firefox's behavior, and its toolbar listeners aren't wrapped.

### The panel's window-mode query

An extension that also opens its panel page as a detached window usually tells the two apart with a query: `windows.create({ url: "sidepanel.html?mode=window" })`. When the docked form embeds something only Chrome can frame, the window form is the one that works in Firefox's sidebar. `derivePanelWindowQuery` reads that query off the bundle: the panel page's literal nearest each `windows.create(` call, only the head of the URL up to the first interpolation, and only complete `key=value` pairs. `sidepanel.html?mode=window&sessionId=${id}` yields `mode=window`, while `sidepanel.html?tabId=${t}&mcpPermissionOnly=true` yields nothing, because its head ends in a dynamic value. If the bundle opens the page with two different heads nothing is derived: a wrong query can break a panel, and no query is the status quo. `--panel-query` overrides the result, and `--panel-query ""` turns it off.

The query goes on `sidebar_action.default_panel`. At runtime `withPanelQuery` adds its keys to any path for the default panel page that the add-on sets with `setOptions`, without overriding a key the path already sets (`c372485`).

## chrome.offscreen as a hidden frame

Firefox runs a converted background as an event page, which is a real document, so `chrome.offscreen.createDocument({ url })` creates a hidden `<iframe>` in it (`d8947c5`). The frame is an extension page of its own. It has the extension API and receives the background's runtime messages natively, so the messaging the extension already does keeps working.

- `createDocument` resolves once the frame has loaded, as Chrome's does, or after 10 seconds for a page that never fires `load`. A second document is refused with Chrome's `Only a single offscreen document may be created.`
- While the document is open, the background calls `runtime.getPlatformInfo()` every 20 seconds. Chrome keeps an offscreen document until it is closed, and Firefox would otherwise suspend the event page after 30 idle seconds, frame included, cutting off audio the document is playing.
- `closeDocument` removes the frame (or rejects with `No current offscreen document.`), `hasDocument` reports it, and `Reason` carries Chrome's 15 reason names.
- The emulation exists only in the background page, and only when a script names `offscreen`.

Firefox's `runtime.getContexts` has no `OFFSCREEN_DOCUMENT` context type and refuses a filter naming one, and extensions ask for that type to learn whether their offscreen document exists. The emulation records the document's URL in `storage.session` (`__lavaductOffscreenDocument`), and a new event page clears the record at start, since it has no frame whatever the last one had. A wrapper on `getContexts` in every extension page takes the type out of the filter Firefox sees, calls Firefox only when other types remain, and appends a context for the document (`contextId` and `documentId` `"offscreen-document"`, tab, window and frame IDs `-1`) when one is recorded and the rest of the filter matches it (`4473416`). A boolean filter field such as `incognito` is matched exactly, so `{ incognito: true }` leaves the document out (`90cb8dd`). Firefox gives `storage.session` only to an add-on with the `storage` permission, which offscreen users often lack; there the background answers from memory and the record goes to `localStorage` under the same key, which every page of the add-on shares too. Before `6b34341`, `getContexts` threw in such an add-on.

A background that was a service worker, and whose code uses `clients`, can also find the frame through `clients.matchAll()`, which lists every page of the add-on, frames included. Before `4473416` the offscreen emulation defined a `clients` global of its own that listed only the frame.

## A background that used to be a service worker

### What the conversion does

Firefox runs no background service worker for an add-on. `wireBackground` turns `background.service_worker` into `background.scripts`, an event page, where `importScripts()` doesn't exist (`80cda35`):

- In a classic worker, the static `importScripts` targets are listed ahead of the worker, depth first so that a hoisted file's own imports come before it, and every call is replaced with `void 0`. `importScripts(chrome.runtime.getURL("js/a.js"))` counts as a static target resolved from the extension root (Wappalyzer), and so does a loop over a literal list (Zotero's `background-worker.js`). Calls through `importScripts.call` and `.apply`, and through a function that forwards its arguments to it (Closure's safe importScripts in Google Dictionary), are resolved through that function's callers when each URL comes down to one string literal (`10f7338`). A call with a computed argument can't be resolved; for a webpack worker the bundle's async chunks are listed instead.
- A module worker keeps `type: "module"` and nothing is hoisted. Module background scripts support static imports, and a module worker can't call `importScripts` at all.
- No `importScripts` stub is defined, on purpose: one would break the common `typeof importScripts === "function"` test for running in a worker.
- No `WorkerGlobalScope` is defined either, although `ServiceWorkerGlobalScope` is. Worker-gated loads (`self instanceof WorkerGlobalScope && importScripts(…)`) are covered by hoisting their targets, and answering yes would run gated code that needs a real worker: Google Dictionary would call the missing `self.importScripts`. A runtime `importScripts` was ruled out for one more reason, read from the code but not run: once it exists, webpack's automatic `publicPath` reads `location` instead of `document.currentScript`, which would point a worker in a subfolder (Hola's `js/`) at the wrong chunk folder.
- The worker path and its `importScripts` targets come from the untrusted manifest and code. A worker path that leads out of the staged add-on leaves the background untouched, and an `importScripts` target outside it is disabled in the worker but never read, hoisted or written (`insideStage`, `71a7015`).

The rest of this section is shim code that makes the event page answer the way the worker's code expects. All of it is emitted only for a background that was a worker, and each part only when the bundle uses what it covers.

### ServiceWorkerGlobalScope

Code shared between a worker and its pages asks where it runs:

```js
if ("ServiceWorkerGlobalScope" in globalThis) refreshHere();
else await chrome.runtime.sendMessage({ type: "refresh" });
```

The event page would take the second branch and message itself, and no context receives its own messages. So the background gets a `ServiceWorkerGlobalScope` whose `instanceof` is true only for the background's own global, plus a `skipWaiting()` that resolves, since the worker branch may call it. The add-on's other pages keep answering no, as in Chrome (`c372485`, wired in `3207f90`).

### The worker's messaging

A Chrome extension's pages reach its worker through `navigator.serviceWorker` (`ready`, `controller`, `getRegistration`), and the worker reaches them through `clients` and the `message` event on its global. In Firefox the add-on's pages have no `navigator.serviceWorker` and the event page has no `clients`. The pages and the event page share a process in Firefox, so the shim emulates both ends on `window.postMessage`, in an envelope keyed `__lavaductServiceWorkerMessage` that carries a direction (`toWorker` or `fromWorker`) and is checked against the add-on's origin (`4473416`).

In the add-on's pages, `navigator.serviceWorker` behaves like this:

- `ready` resolves to the worker's registration. `getRegistration()` gives it for URLs in the add-on's scope, `getRegistrations()` lists it, and `register()` of the worker's own script returns it. Any other script is refused, because Firefox runs no worker for an add-on's page.
- `controller` is the worker, as in Chrome, so `controller.postMessage()` reaches the event page (`197b19b`). When the worker or a script it imports handles `fetch`, `controller` is `null`: the event page can't answer the pages' requests the way a worker's fetch handler does, and code that reads the controller as "my requests went through the worker" has to ask the worker instead.
- `registration.active.postMessage(message, transfer)` posts to the event page. A suspended event page is woken first with `runtime.getBackgroundPage()`, and the message is copied with `structuredClone` at the call, as `postMessage` does, so ports it transfers are detached at once.
- `message` events from the worker are queued until the page starts its messages (setting `onmessage`, calling `startMessages()`, or the document finishing parsing), as in Chrome.

In the background:

- `clients.matchAll()` lists every page of the add-on in the process, frames included, but not the event page itself. `includeUncontrolled` makes no difference, since nothing is controlled. Each entry is a `WindowClient` with `id`, `url`, `frameType`, `focused` and `visibilityState` (a frame of the event page, such as the offscreen document, is never on screen), `postMessage`, `focus()`, which brings its tab and window forward, and `navigate()`.
- `clients.get(id)` and `clients.claim()` work, and `clients.openWindow(url)` opens a tab and resolves with the page's client once it has loaded, or with `null` for a page that isn't the add-on's, as Chrome does.
- A page's message arrives as a `message` event on the background's global, with the message as `data`, the page's `WindowClient` as `source`, the transferred ports, and a `waitUntil` that keeps the event page awake until its promise settles. Chrome runs a worker's script before it delivers any event, so messages that reach an event page still loading its scripts are held until `DOMContentLoaded`.

### self.registration and self.serviceWorker

A worker reads its own registration and state:

```js
self.registration.addEventListener("updatefound", onUpdate);
if (self.serviceWorker?.state === "activated") queue.activate();
```

An event page has neither, so the first line throws and the second never runs. The shim stands in for a worker that is already active, the state a Chrome worker is in after a restart: `state` is `"activated"`, `scope` is the add-on's origin, `update()` resolves with the registration, `unregister()` resolves `false`, and no update ever arrives, so the registration's events never fire. `serviceWorker.postMessage()` reaches the worker itself on the next turn, with the worker as `source`. A bundle that touches `pushManager` gets no registration: finding one, it would pick web push, and Firefox gives add-ons no Push API (`4473416`). It still gets `self.serviceWorker` when it reads `.serviceWorker.state`, through any alias of `self`, because a worker object has no `pushManager`. MetaMask boots from that state and carries Firebase's push code (`e19fe9c`).

### install, activate and skipWaiting

An event page gets no lifecycle events and has no `skipWaiting`. MetaMask starts its whole background from an `install` listener, and Momentum, Tampermonkey, Phantom and Proton call `skipWaiting()` in theirs. For a worker whose bundle uses them, the background defines `skipWaiting()`, `oninstall` and `onactivate`, and once per add-on version, after its scripts have run, dispatches `install` and then `activate`, each with a `waitUntil` that keeps the event page awake. The version goes in `localStorage` under `__lavaductServiceWorkerVersion` (`e88cb75`).

### getManifest().background.service_worker

Firefox's converted manifest has `background.scripts`, so a bundle that resolves `getManifest().background.service_worker` against its own location to decide whether it's the worker answers no in the background. Loom then sent every log line to itself. For a worker whose code reads `service_worker`, `getManifest()` returns a copy with the key: the background's own page in the background, the worker's script everywhere else. A key already present is kept (`63b1c54`).

### self.localStorage = …

A worker has no `localStorage`, so bundles assign one. The event page's `localStorage` and `sessionStorage` are getter-only, and the assignment throws in strict code. In the background of a worker whose code assigns one of them, the shim makes it a writable property that starts out holding Firefox's storage (`78b1480`).

### Web Lock names

In Chrome the background's `location` is its script (`/sw.js`); in the event page it is `/_generated_background_page.html`. A worker that holds a lock named after its own location for as long as it runs lets its pages notice when it stops, by waiting on that lock under the script's path. Stylus reconnects that way. Held under the event page's name, nobody would be waiting on the lock, and the pages would keep sending requests to a background Firefox had suspended. So `navigator.locks.request()` in the background takes a lock named after the event page's path, or its full URL, under the worker script's instead (`4473416`).

### webpack chunks listed ahead of the worker

A webpack worker loads an async chunk with `importScripts`, which runs it synchronously, so startup code can `require` the chunk a moment later. The conversion lists such chunks in `background.scripts` instead. Only files that are a single two-element push into the worker's own `webpackChunk*` array qualify: a third element is a startup callback, which would boot a foreign entry point inside the background. Comments, `"use strict"` and Sentry's debug-ID snippet may come before the push (`e574bca`), any other code may not. A block comment in that check ends at its first `*/`; before `1f3e506` it could run on into the next comment, and rejecting a file with a few dozen comments ahead of real code took exponential time (28 empty comments and one stray character held a conversion for about 15 s). When the worker's chunk filename function is a plain concatenation, only chunks whose path matches its fixed prefix and suffix under the worker's folder are listed, so the pages' chunks that share the same chunk global stay out (`805c18f`; Hola's pages and worker share one). When it is just the chunk ID between fixed strings, which the pages' build can share too, only the chunks the worker reaches through `__webpack_require__.e(<id>)`, directly or through a chunk it loads, are listed (`1986b1d`; Bardeen). With the shim in the build, the chunks load ahead of the worker (`4473416`; before that they loaded after it). Each one queues its registration in the array before webpack's runtime exists, and webpack 5's runtime only installs pushes made after it takes over the array's `push`. The shim therefore turns `push` into an accessor on that array: when the runtime assigns its own `push`, the queued entries are handed to it at once. Without the shim nothing would replay them, so a `--no-shim` build lists the chunks after the worker.

## Repeated install events on temporary loads

Firefox fires `runtime.onInstalled` with `reason: "install"` and `temporary: true` every time it loads a temporary add-on, so an extension loaded that way at every Firefox start would open its welcome page at every start. In the background the shim wraps `onInstalled.addListener`, `removeListener` and `hasListener`, and rewrites events that carry `temporary: true` (`2c96733`):

| Version recorded before | Listeners get |
|---|---|
| None | The event as Firefox sent it |
| The same version | `reason: "chrome_update"`, Chrome's reason for a browser update, after which extensions redo their setup but welcome no one |
| Another version | `reason: "update"`, with that version as `previousVersion` |

The version is kept in the background's `localStorage` under `__viaduct_installed_version__`, read and updated once per event page. Firefox doesn't clear a temporary add-on's storage or UUID when it removes it at shutdown, so the record survives a Firefox restart without `extensions.webextensions.keepStorageOnUninstall` or `keepUuidOnUninstall` ([[Firefox Quirks]] M7; seen on release 160, Beta 161, Developer Edition 161 and Nightly 162). Events without `temporary` are never changed, and the wrapped event carries a marker so it is never wrapped twice.

The apps rely on this behavior (`docs/design.md`, "Used by the Viaduct app"), through `lavaduct-persist`. The key lives in users' profiles, so renaming it would reset every recorded version.

## Chrome's enum objects

Chrome gives every enum type in its API an object of its values, keyed in upper snake case, and extensions build their arguments from it:

```js
action: { type: chrome.declarativeNetRequest.RuleActionType.MODIFY_HEADERS }
```

Firefox creates such objects only for the enum types its own schemas name, keyed by the value upper-cased as it stands (`SYNTAXERROR` where Chrome has `SYNTAX_ERROR`). Its declarativeNetRequest has no `RuleActionType`, `HeaderOperation`, `RequestMethod` or `DomainType`, so the line above throws and whatever builds the rule fails before Firefox sees it. Claude in Chrome builds its side panel's voice rules this way while answering the panel's claude.ai frame, which then showed "Can't reach the Claude extension".

`installEnums` defines Chrome's object where Firefox has none, and adds Chrome's keys where Firefox has the object under other spellings, never replacing an object Firefox provides (`5fa69a9`). `chromeEnumKey` makes the keys: camelCase words and dashes become underscores, then everything is upper-cased. The covered types are declarativeNetRequest's `DomainType`, `HeaderOperation`, `RequestMethod`, `RuleActionType` and `UnsupportedRegexReason`, plus `identity.AccountStatus` and `storage.AccessLevel` (`4473416`). Types Firefox defines in full, such as `ResourceType`, are left alone. Both namespaces of an MV2 page get the objects, and a context without the namespace gets nothing.

## Rules added at runtime

Firefox refuses a whole `updateDynamicRules` or `updateSessionRules` call over a single rule it can't take. The conversion adapts the static rulesets ([[Manifest Transform]]); the shim wraps both methods to give rules added at runtime the same treatment, so the rest of a call still applies (`4473416`). It leaves out a rule that:

- has a `responseHeaders`, `excludedResponseHeaders`, `topDomains` or `excludedTopDomains` condition;
- has a `regexFilter` that JavaScript's `RegExp` won't compile (Chrome compiles them with RE2);
- redirects to a `data:` URL (a static rule is pointed at a file in the add-on instead, but nothing can be written at runtime);
- targets only `webbundle` or `webtransport` requests, which Firefox never makes.

The rest are adapted. Chrome's old `domains` and `excludedDomains` become `initiatorDomains` and `excludedInitiatorDomains`, IPv6 addresses in domain lists get the brackets Firefox wants, and `webbundle` and `webtransport` are taken out of type lists. A `--debug` build logs each rule it leaves out.

## The add-on's Chrome origin at its backends

Chrome sends an extension's requests with its `chrome-extension://<id>` origin, and some backends allow the extension by that name. Firefox sends `moz-extension://<uuid>`, a random per-install host, and a WebSocket handshake from it is refused outright; Claude in Chrome's Cowork bridge answers 403. The background adds one session rule, ID `2147480001`, that sets `Origin` to the Chrome origin on `websocket`, `xmlhttprequest` and `other` requests whose initiator is this add-on, for any host (`c372485`, wired in `3207f90`). Firefox applies a `modifyHeaders` rule only where the add-on has host access, which is exactly where it skips CORS, so requests elsewhere keep `moz-extension://` and pass CORS as before. Until `a2ec0f7` the rule only covered the hosts the add-on's CSP `connect-src` named (`backendHosts`, now removed); Immersive Translate's `lang-detect` backend, which its CSP doesn't name, is covered now. Web pages' and content scripts' requests keep their own origin.

The rule needs the Chrome ID, and it needs `declarativeNetRequest` in the background, which Firefox exposes only to an add-on holding a declarativeNetRequest permission. The conversion adds none for this purpose, so an add-on without one keeps Firefox's origin (see [Where the docs and the code disagree](#where-the-docs-and-the-code-disagree)). The add-on's own `getSessionRules` doesn't list the rule, and its `removeRuleIds` can't remove it (`d6817fb`).

## userScripts before Firefox's runtime grant

Chrome grants `userScripts` at install, so `runtime.onUserScriptMessage` and `onUserScriptConnect` exist from the background's first line, and the user only switches the API on. Firefox grants the permission at runtime, from about:addons or `permissions.request()`, and defines the events only then. A background that adds its listeners at startup would miss them for the whole session, and its user scripts couldn't message it. For an add-on whose Chrome manifest asks for `userScripts`, the shim defines stand-in events where Firefox has none, and when `permissions.onAdded` reports `userScripts`, the listeners collected so far move onto Firefox's real events (`4473416`).

With messaging on, Chrome also gives the USER_SCRIPT world a `chrome.runtime` with `id`, `lastError`, `sendMessage`, `connect`, `onMessage` and `onConnect`. Firefox gives it `sendMessage` and `connect` only, so a script that reads `chrome.runtime.id` gets `undefined` and one that adds an `onMessage` listener throws. Tampermonkey's `content.js` reads the ID at load. The shim wraps `userScripts.register`, `update` and `execute` to put a first code entry, the world's prelude (`userScriptWorld`), in front of every script registered for that world (not `world: "MAIN"`). The prelude fills in `id` (Firefox's add-on ID), `lastError`, an `onMessage` event and an inert `onConnect`, and it changes nothing where messaging is off. `getScripts` leaves the entry out of what it reports. The user still has to grant the permission once, in about:addons.

Firefox never delivers `tabs.sendMessage` to that world, so while user scripts are registered the shim's `tabs.sendMessage` also runs the message, as JSON, through the prelude's `onMessage` listeners with `userScripts.execute`, in each world of the targeted frames, and takes the first answer from either the content scripts or the user scripts (`installUserScriptTabMessages`, `adb3adf`; [[Firefox Quirks]] F31). Violentmonkey's `GM_xmlhttpRequest` answers arrive this way. `tabs.connect` ports still don't reach the world. The prelude also clones a CustomEvent detail from another world into this one when it is read, gives the page a clone of the world's own details, and removes `cloneInto`, `exportFunction` and `createObjectIn`, so a Chrome build doesn't take its Firefox path there (`b1520e4`, F32).

## Smaller gaps

### chrome:// pages

`tabs.create`, `tabs.update` and `windows.create` refuse `chrome://` URLs in Firefox ("Illegal URL"), and in Firefox 160 `about:newtab`, `about:home`, `about:addons` and `about:preferences` too; only `about:blank` gets through. For a bundle that names Chrome's new tab page, the shim wraps the three so that URL is dropped from the arguments, and `tabs.create` and `windows.create` open Firefox's own new tab page, which they do when given no URL (`c372485`). When the add-on overrides the new tab page itself, `chrome://newtab` becomes the add-on's page instead, in `tabs.update` and in `windows.create` lists, which is what Chrome shows. Without an override, `tabs.update(id, { url: "chrome://newtab" })` resolves without navigating. `chrome://extensions/shortcuts` and `chrome://extensions/configureCommands` call `commands.openShortcutSettings()`, which opens about:addons, and the call answers with that tab (`3bc0921`).

### storage.session outside the background

Firefox's session area has no `setAccessLevel` and is never open to content scripts, nor to the add-on's own pages framed in a web page. Code that waits on the call's callback would wait forever (Grammarly's background does), so the call settles: it resolves for Chrome's two levels and rejects anything else (`4473416`). For an add-on whose code names `setAccessLevel`, a content script or framed page without `storage.session` gets a stand-in whose calls go to the background as `{ __lavaductSessionArea: "call", op, args }`. The background answers from its own area and checks the sender: a `moz-extension:` sender is trusted, anything else needs `TRUSTED_AND_UNTRUSTED_CONTEXTS`. It passes every change of its area on, to pages with `runtime.sendMessage` and to content scripts with `tabs.sendMessage` to every tab while the area is open to them. All of these messages are hidden from the add-on's `onMessage` listeners (`28fdbcd`). The level lives in the background's memory, so it's lost when Firefox suspends the event page unless the add-on sets it again at startup.

### storage.managed.get() without a policy

With no enterprise policy for the extension, Chrome answers like an empty storage area: `{}`, or the defaults passed in. Firefox rejects with "Managed storage manifest not found", and code reading an optional managed setting takes its error path, or retries. The wrapper turns that one rejection into Chrome's answer; any other failure still fails (`4473416`).

### window.chrome in content scripts

A Firefox content script's globals live in a sandbox whose `window` is an Xray to the page's window, so `chrome` resolves and `window.chrome` doesn't. The shim defines `window.chrome` on the Xray, where only this add-on's content scripts see it, never the page (`4473416`).

### CustomEvent details for the page

Chrome clones a `CustomEvent`'s detail for a listener in another world; Firefox hands the page the content script's own object, which it can't read ([[Firefox Quirks]] J7). In an add-on whose code makes CustomEvents, the shim's content-script part stores a `cloneInto` copy in the page's compartment when the event is made (`new CustomEvent`, `initCustomEvent`), and a `detail` getter on the content script's Xray of `CustomEvent.prototype` gives the add-on's own listeners the original. `window.CustomEvent` and the bare `CustomEvent` are the same wrapper, `instanceof` and `constructor` still hold, and the page never sees any of it (`d0515d8`). The user-script world gets its own clone of a detail from the user-script prelude (F32).

### Smaller wrappers from the November 2026 hunt

Each of these is gated on the bundle naming what it fixes, and [[Firefox Quirks]] has the full story: Chrome's `proxy.settings` on `proxy.onRequest` (F13), `storage.set` values Firefox can't clone or reads through Xrays (F12, F22), the promise-only methods that refuse a callback (F14), a relative `import()` in registered user-script code (F15), listener filters passed as `false` (F16), `browserAction` in MV3 (F17), the `browser_action` menu context (F18), the shim in injected files (F19), `declarativeContent` (F20), the default cookie store (F21), `json()` in content scripts (J6), and the `externally_connectable.ids` filter (E10).

### Smaller wrappers from the round of 2026-11-14

Same rule, same place for the details: Chrome's error names for blocked and aborted requests in `webRequest.onErrorOccurred` (F24), `tabs.query`'s `frozen` (F26), injected file paths from the add-on's root (F27), `hasListeners()` on every event (F28), `downloads.onDeterminingFilename` (F29), `homepageUrl` from `management` (F30), `setExtensionActionOptions` (I13), messages to the add-on's own Chrome ID (E12), its Chrome origin and shipped manifest (D10), and five content-script parts that make `window` behave more like Chrome's isolated-world global: console methods (J11) and DOM prototype and window methods (J15) that can be assigned more than once, the script's own globals (J12) and built-ins (J13) read off `window`, and window methods called without the window (J14).

### Smaller wrappers from the round of 2026-12-16

Same rule again: `webNavigation` filters without a url list or with keys Firefox refuses (F34), `lastError` while a port's `onDisconnect` runs (E13), and `lastError` read as `undefined` rather than `null` when there is no error (F35). The `runtime.onMessage` wrapper that hides the shim's own messages keeps its listener wrappers in a `WeakMap`, so a listener the add-on removes and drops can be collected (`bce08e4`, `test/shim-onmessage-listener-released.test.js`).

### Favicon URLs

`chrome://favicon/[size/16@2x/]<url>` (MV2) and `<extension>/_favicon/?pageUrl=<url>` (MV3) don't exist in Firefox (`d8947c5`). For an add-on that references them, the shim:

- wraps `fetch` so such a URL returns the open tab's icon for that page (an exact URL first, then the same origin), else the site's `/favicon.ico`, else a generic globe, always as a successful image response. Every other request goes to the native `fetch` untouched.
- swaps the globe into any `<img>` with such a `src` at once, then the first real icon that loads, unless the page has pointed the image elsewhere in the meantime. Candidates are test-loaded off-document, because the error from the original, unloadable URL can still arrive after `src` changed and would read as the replacement failing. Extension pages are watched with a `MutationObserver`, so images are fixed before they load; in web pages, where content scripts run, a capture-phase `error` listener catches the images that fail.
- also recognizes hardcoded `chrome-extension://<chrome id>/_favicon/` URLs, which the scheme rewrite leaves alone because they carry a concrete host.

## chrome.debugger emulation

Firefox gives add-ons no DevTools protocol. Extensions mostly use the protocol to drive tabs, and Firefox's own extension APIs cover that ground, so `cdp-emulation.js` implements the commands those extensions send on top of them (`c372485`; the pipeline started including it in `3207f90`).

### When it is included

`usesDebugger(dir, manifest)` is true when `permissions` or `optional_permissions` lists `debugger`, or a script calls `.debugger.attach`, `detach`, `sendCommand`, `getTargets`, `onEvent` or `onDetach`. Then:

- the shim build splices in `cdp-emulation.js`;
- `transformManifest` adds `scripting`, `tabs`, `webNavigation`, `webRequest` and `webRequestBlocking` (plus `webRequestFilterResponse` in Manifest V3) as required permissions, moving them out of `optional_permissions`, and `<all_urls>` (to `host_permissions` in MV3, `permissions` in MV2), because Chrome's debugger reaches every tab on its own permission and the APIs that replace it need site access (`DEBUGGER_EMULATION_PERMISSIONS`, `3207f90`). The blocking listener and the response filter hold each document an attached tab loads until the hooks are in (`fc77f0c`);
- the `debugger` permission itself is dropped, since Firefox doesn't know it, and the report marks it shimmed.

### Who owns the sessions

The background page owns every session (`debuggerHost`). The add-on's other pages, such as a side panel or a popup, get a client (`debuggerClient`) that forwards each call to the background as a runtime message (`{ __cdpEmulation: "call", op, args }`, hidden from the add-on's listeners) and hears events and detaches on a `BroadcastChannel` named `__cdpEmulation`. So all pages agree on what is attached, as in Chrome. Content scripts get no `chrome.debugger`, as in Chrome.

- There is one session per tab. A target is `{ tabId }`, or a `targetId` or `sessionId` of the form `tab-<id>`; an extension target is refused. `attach` accepts protocol versions 1.0 to 1.3.
- `attach` refuses pages Firefox won't let add-ons script: any scheme other than http, https, file, data, blob, ftp, ws and wss; `about:` pages other than `about:blank` and `about:srcdoc`; and the hosts in Firefox's `extensions.webextensions.restrictedDomains` (addons.mozilla.org, accounts.firefox.com and the rest). A session whose tab navigates to such a page ends with `target_closed`.
- Closing the tab ends the session with an `onDetach` reason of `target_closed`. A `detach()` the add-on calls fires nothing, as in Chrome.
- Sessions, with the domains each has enabled, are saved in `storage.session` under `__cdpEmulation:sessions`. When a suspended event page starts again, it restores them for the tabs that still exist and reports `target_closed` for the rest. While any session is attached, the background calls `runtime.getPlatformInfo()` every 20 seconds to stay awake.
- Errors use Chrome's messages (`Another debugger is already attached to the tab with id: 3.`, `Debugger is not attached to the tab with id: 3.`). Protocol errors arrive as an `Error` whose message is the JSON error object, such as `{"code":-32601,"message":"'Foo.bar' wasn't found"}`, which is what Chrome puts in `runtime.lastError`.

### How commands reach the page

Two functions run in the tab through `scripting.executeScript({ func, args, injectImmediately: true })`, which serializes their source, so neither may use anything from the enclosing scope:

- `cdpMain` runs in the page's own world (`world: "MAIN"`): evaluation, the object registry, DOM inspection, and the console and dialog hooks. Objects handed out by `objectId` live in a registry on the page's `window` under `__cdpEmulation_<hash>`, with the hash derived from the add-on's ID so two converted add-ons driving one tab keep apart. Object groups are released together.
- `cdpIsolated` runs in the content-script world: input, layout metrics, and the relay that carries the page's reports to the background.

A point or the focus inside an `<iframe>` continues in that frame, one hop per call and at most ten deep, using the frame ID that Firefox's `runtime.getFrameId(element)` gives a content script. Cross-origin frames are reached only this way.

### Commands

| Domain | Commands | Done with |
|---|---|---|
| `Page` | `enable`, `disable`, `captureScreenshot`, `getLayoutMetrics`, `getFrameTree`, `navigate`, `reload`, `bringToFront`, `close`, `handleJavaScriptDialog` | `tabs.captureTab`; metrics read in the page; `webNavigation.getAllFrames`; `tabs.update`, `reload` and `remove`; `windows.update` |
| `Runtime` | `enable`, `disable`, `evaluate`, `callFunctionOn`, `getProperties`, `awaitPromise`, `releaseObject`, `releaseObjectGroup` | `cdpMain` in the page's world |
| `Input` | `dispatchMouseEvent` (pressed, released, moved, wheel), `dispatchKeyEvent` (keyDown, rawKeyDown, char, keyUp), `insertText` | Synthetic DOM events from `cdpIsolated` |
| `Network` | `enable` (honoring `maxPostDataSize`), `disable` | `webRequest` listeners, present while any session has Network on |
| `DOM` | `getDocument`, `describeNode` (depth 1 by default, as in Chrome), `querySelector`, `querySelectorAll`, `resolveNode`, `requestNode`, `getBoxModel`, `getContentQuads`, `scrollIntoViewIfNeeded`, `focus`, `getOuterHTML`, `getAttributes` | The page's DOM, through the registry |
| `Emulation` | `setDeviceMetricsOverride` (only `deviceScaleFactor`, which sets the screenshot scale), `clearDeviceMetricsOverride` | Session state |
| `Target` | `getTargets`, `getTargetInfo`, `createTarget`, `closeTarget`, `activateTarget` | `tabs`, `windows.create` |
| `Accessibility` | `getFullAXTree` | Roles and names read from tags and ARIA attributes, up to 4,000 nodes |

Any other `enable` or `disable`, and the settings Firefox has no counterpart for (focus, media, touch, scrollbar, background color, dark mode, user agent and vision emulation; the cache and service worker switches; lifecycle events; `stopLoading`; `runIfWaitingForDebugger`; target discovery and auto-attach), succeed and change nothing (`CDP_NOOP_RE`). Real methods without a Firefox counterpart fail with a reason (`CDP_UNSUPPORTED`):

| Method | Reason given |
|---|---|
| `Network.getResponseBody` | Response bodies aren't available to add-ons in Firefox |
| `Network.getRequestPostData` | Request bodies are only reported in `Network.requestWillBeSent` |
| `Network.getCookies`, `Network.getAllCookies` | Use the cookies API instead |
| `Network.setExtraHTTPHeaders` | Use declarativeNetRequest instead |
| `Page.printToPDF` | Firefox can only save a tab as PDF to a file (`tabs.saveAsPDF`) |
| `Page.addScriptToEvaluateOnNewDocument` | Firefox can't register script source at runtime |
| `Page.setBypassCSP` | Firefox can't lift a page's content security policy for add-ons |
| `Fetch.enable` | Use webRequest instead |

The refused methods are checked first, so an `enable` among them (`Fetch.enable`) is refused rather than taken as a no-op (`4784c3e`). Anything else gets `'<method>' wasn't found`, code -32601.

### Events

| Events | From |
|---|---|
| `Page.frameStartedLoading`, `frameNavigated`, `domContentEventFired`, `loadEventFired`, `lifecycleEvent` (`DOMContentLoaded`, `load`), `frameStoppedLoading`, `navigatedWithinDocument` | `webNavigation`, while Page is enabled |
| `Runtime.executionContextCreated`, `executionContextsCleared` | Top-frame commits, while Runtime is enabled |
| `Runtime.consoleAPICalled`, `Runtime.exceptionThrown` | The console and error hook in the top frame |
| `Page.javascriptDialogOpening`, `javascriptDialogClosed` | The dialog hook |
| `Network.requestWillBeSent` (with `redirectResponse` after a redirect), `requestWillBeSentExtraInfo`, `responseReceived`, `loadingFinished`, `loadingFailed` | `webRequest`: `onBeforeRequest`, `onSendHeaders`, `onBeforeRedirect`, `onResponseStarted`, `onCompleted`, `onErrorOccurred` |

Network events carry real methods, statuses and headers, and `postData` up to `maxPostDataSize`; response bodies aren't available. Reports from the page travel from its own world as a `CustomEvent` named after the registry key, to a relay in the content-script world, which sends them to the background as `{ __cdpEmulation: "report" }` messages in batches every 50 ms (a dialog goes at once).

### Runtime.evaluate and V8's REPL mode

Clients are written against V8 and read its answers closely. Claude in Chrome's javascript_tool evaluates code in REPL mode and, only when V8 reports a compile-time "Illegal return statement", runs it again wrapped in an async function. The emulation reproduces what such clients depend on:

- The code is compiled first without running: `(0, eval)("if (0) {\n" + code + "\n}")` parses it the way the real evaluation will and never executes it. A `SyntaxError` there comes back as a compile error, whose `exceptionDetails` carry no `stackTrace`. That is how V8 marks one, and how clients tell it from a runtime error, which does carry a stack.
- Firefox words two common syntax errors differently, so they are reworded to V8's: "return not in function" becomes "Illegal return statement", and Firefox's "await is only valid in async functions…" becomes V8's "await is only valid in async functions and the top level bodies of modules".
- With `replMode`, code with a top-level `await` runs the way V8's REPL mode runs it, as an async function whose value is that of the code's last expression statement (`replFunction`, which finds statement boundaries outside strings, templates, comments and regular expressions, and unwraps a body enclosed in a single block first).
- Results are DevTools remote objects: `type`, `subtype`, `className`, `description`, an `objectId` for objects, and `unserializableValue` for `NaN`, `-0`, the infinities and BigInts. `returnByValue` serializes through JSON and fails with V8's message on a cycle.
- Code can't be stopped from outside the page. With a `timeout`, the caller gets V8's "execution was terminated" answer when time runs out, while the code keeps running.
- A page whose content security policy forbids `eval` can't run `Runtime.evaluate` or `callFunctionOn` at all.

### Input

Input events are built in the content-script world and dispatched on the page's elements.

Mouse input fires pointer and mouse events with the hover transitions (over, out, enter, leave). A press moves focus and puts the caret at the point; a double click selects a word and a triple click a block, or the whole value in a text field. A right press fires `contextmenu`. The release fires `click` (and `dblclick` on a double click) or `auxclick` on the nearest element that contains both the press and the release targets. A wheel event scrolls the nearest scrollable ancestor unless the page prevents it. Shadow roots are entered with `openOrClosedShadowRoot()`.

Key input fires `keydown`, `keypress` and `keyup`. Text goes in through `document.execCommand("insertText")`, which runs through Firefox's editor, so frameworks see an ordinary edit and undo works; the native value setter with `beforeinput` and `input` events is the fallback. The editing commands clients send in `commands` (macOS names such as `selectAll`, `deleteWordBackward` and `moveToEndOfLine`) map to selection changes and edits, and the usual keys map to the same commands when none are sent. Tab moves focus, Space activates a button or checkbox on key up or scrolls the page, and the arrow keys step through a `<select>`.

These events are synthetic. `isTrusted` is false, so a page that checks can tell, and they carry no user activation, so a popup a click handler opens is blocked. A click on a link that would open a new tab (a middle click, a Ctrl or Cmd click, or a `target` other than `_self`, `_parent` and `_top`) is caught in the page, and the background opens the link with `tabs.create`, next to the tab and with it as the opener.

### Dialogs, console and screenshots

`alert`, `confirm` and `prompt` are replaced in every frame of an attached tab, because a dialog Firefox showed would block the page and every later command. They answer at once (`confirm` returns true, `prompt` its default) and report `Page.javascriptDialogOpening`; `Page.handleJavaScriptDialog` then reports `Page.javascriptDialogClosed`. While Runtime is enabled, the top frame's `console` methods and its `error` and `unhandledrejection` events report as `Runtime.consoleAPICalled` and `Runtime.exceptionThrown`, with Firefox's `fn@url:line:col` stack lines turned into DevTools call frames. Detaching puts the page's originals back. The hooks are in a document before its own scripts run, because the emulation holds the document's response body back until they are (see [[Firefox Quirks]] H5), so a dialog or console call made while the page loads is reported like any other.

`Page.captureScreenshot` uses `tabs.captureTab`, which takes a clip and works on background tabs. Chrome's screenshot is in device pixels, CSS pixels times the page's `devicePixelRatio`, and a clip is a rectangle of the document in CSS pixels times its `scale`. `captureTab` multiplies its own scale by the tab's zoom, so the emulation passes `devicePixelRatio × clip.scale ÷ zoom`. A `deviceScaleFactor` set through `Emulation.setDeviceMetricsOverride` takes the place of the page's ratio. JPEG quality defaults to 80, and WebP is converted from the PNG with an `OffscreenCanvas` where the context has one.

## The debug log

A converted add-on runs where its errors are hard to see: a suspended event page, a sidebar, a content script in someone else's page. `--debug` builds a shim that keeps a log inside the add-on, and `--logs` reads that log back out of the Firefox profile.

### What a --debug build records

`--debug` sets `__SHIM_DEBUG__`, so the shim's own traces (`dbg()`) print to the console with a `[compat-shim]` prefix, and splices `debug-ring.js` in ahead of every other block. The ring:

- turns each traced line into `{ t, ctx, msg }`, where `ctx` is `background` (the top-level background page), `page` (any other `moz-extension:` document) or `content`;
- batches entries behind one timer that fires after a second, so logging can't hammer storage, and on each flush appends them to `storage.local` under `__viaduct_debug_log__`, keeping the last 2000. One entry's text is cut to 4,000 characters with a `... [N more chars]` note, so a logged response body can't make every flush rewrite megabytes (`ea67172`);
- records uncaught errors (`[uncaught] <message> @<file>:<line>:<col>`) and unhandled rejections on the global, in the background and extension pages. An uncaught error in the add-on's script stops the rest of that script (a background stops registering its listeners) and is otherwise the hardest thing to see. Content scripts are left out: there `self` is the web page's window, which hears the page's own errors and rejections, and Firefox never dispatches a content script's there, so every entry would be the site's (`9c9dcdf`);
- copies `console.error` and `console.warn` calls (`[console.error] …`), where the add-on's own caught failures usually end up. `console.log` is left alone; the shim's traces go there and into the ring directly. The tee holds on to the console object it was installed on, because LavaMoat's scuttling (MetaMask's content script) turns `globalThis.console` into a throwing getter after startup. Before `c805fe6` every `console.warn` from MetaMask's content script threw out of its stream code in a `--debug` build only, and pages' `window.ethereum` requests went unanswered;
- sets `globalThis.__pageBridgeDebug`, which the page bridge scripts check before they log.

The key keeps viaduct's name, `__viaduct_debug_log__`, as viaduct's Safari shim does. The ring came over from viaduct-cli in `18321aa`, and `d8947c5` adapted its context detection to Firefox. A release build contains none of this code and leaves `console` untouched; a `--debug` conversion ends its note about the build with "Don't ship this build."

### Reading it back

`lavaduct --logs <name|id>` prints the log of the add-on in `--profile` (by default the selected Firefox's default profile), one line per entry: `<ISO time> [<ctx>] <message>` (`f4af135`). `printLogs` in `cli.ts` finds the add-on by name or ID in the profile, and takes an argument shaped like an ID as it is, because a temporary install never appears in `extensions.json` while its storage stays. `readDebugLog` in `src/firefox/storage.ts` then:

1. looks up the add-on's internal UUID in the profile's `prefs.js` (`extensions.webextensions.uuids`);
2. finds its `storage.local` database, `storage/default/moz-extension+++<uuid>^userContextId=4294967295/idb/3647222921wleabcEoxlt-eengsairo.sqlite`, the file IndexedDB names after `webExtensions-storage-local`;
3. copies the database and its `-wal` to a scratch directory and reads the copy, copying again if Firefox wrote in the meantime. Firefox holds an exclusive lock on the live file on macOS and Linux, and opening it would leave a `-shm` file in the profile, so this works while Firefox runs and never writes to the profile;
4. decodes the value: Snappy in the row, or framed Snappy in the database's `.files` directory when IndexedDB moved a large value out of the row, then Firefox's structured clone format.

[[Install and Profiles]] covers the storage formats, and [[Testing and Debugging]] the debugging workflow.

### Caveats

- The ring writes through `storage.local`, which Firefox exposes only to an add-on with the `storage` permission. The conversion doesn't add the permission for `--debug`, so a debug build of an add-on without it logs to the console only.
- The page-world half of the page bridge reads its flag from the page's own `window`, where the shim never runs, so it stays quiet. The bridge relay's content-script entry carries no shim, so it logs only when one of the add-on's own content scripts brings the shim into the same frame, whose sandbox the two share.
- Logging can't be turned on in an existing build; convert again with `--debug`.

## Templates that ship beside the shim

The page bridge is three staged files rather than part of the shim, because each piece runs somewhere the shim isn't: the page's own world, a relay on matched sites, and a receiver that has to load before the add-on's background code. `applyOAuthBridge` (`src/runtime/oauth-bridge.ts`) writes them only for an add-on with `externally_connectable.matches`, fills in their placeholders, and splices in the frame code at a marker only when the add-on frames a bridged site; otherwise the marker is dropped, so a bridge without framed sites never ships that code. [[OAuth Bridge]] documents the message path. The frame parts are documented here.

| Template | Staged as | Runs in | Placeholders and markers | Commit |
|---|---|---|---|---|
| `page-bridge.js` | `lavaduct-page-bridge.js` | The page's world on matched sites (`world: "MAIN"` content script), every frame | `__EXTENSION_ID__`, `__BRIDGE_CHANNEL__`, `// __FRAME_VIEW__` | `4964200` |
| `page-bridge-cs.js` | `lavaduct-page-bridge-cs.js` | Isolated content script on matched sites, every frame, ahead of the page-world half | `__BRIDGE_CHANNEL__`, `// __FRAME_VIEW__` | `4964200` |
| `page-bridge-bg.js` | `lavaduct-page-bridge-bg.js` | Background, ahead of the add-on's own code | `// __FRAME_GRANTS__` | `4964200` |
| `frame-view-page.js` | Spliced into `lavaduct-page-bridge.js` | The page's world in a framed site | Uses the host script's channel and Chrome ID | `c9265c8` |
| `frame-view-cs.js` | Spliced into `lavaduct-page-bridge-cs.js` | Isolated world in a framed site | Uses the host script's channel | `c9265c8` |
| `frame-grants-bg.js` | Spliced into `lavaduct-page-bridge-bg.js` | Background | `__FRAME_SITES__`, `__EXTENSION_ID__` | `c9265c8` |

The surfaces these touch:

| Surface | Kind | Where | What | Commit |
|---|---|---|---|---|
| `chrome.runtime.sendMessage`, `runtime.lastError`, `runtime.connect` | backfill | The page's world on matched sites | Chrome's external messaging for the page; `connect` returns an inert port | `4964200` |
| `runtime.onMessageExternal`: `addListener`, `removeListener` (or the whole event, when its methods can't be replaced) | wrap | Background | Captures the add-on's listeners to feed them page messages; they stay registered with Firefox | `4964200` |
| `frame-ancestors` acceptance of the Chrome origin | emulate | Background (`webRequest.onHeadersReceived` and session rules) | Lets the add-on's own frames load a site that allows its Chrome origin | `c9265c8` |
| `MessageEvent.prototype.origin`, `MessageEvent.prototype.source`, `window.parent`, `String.prototype.match`, `RegExp.prototype.test` | wrap | The page's world in a site framed by the add-on | The parent reads as `chrome-extension://<id>` | `c9265c8` |

### Frame grants

A site that lets an extension embed it names the extension's Chrome origin in its `frame-ancestors` policy. claude.ai's `/cic/new` sends `frame-ancestors 'self' chrome-extension://fcoeo… chrome-extension://dngcp…`, and Claude in Chrome's side panel is that page in a frame (`docs/design.md`). The converted add-on's pages are `moz-extension://<uuid>`, so Firefox refuses the frame.

`framedSites(stageDir, manifest)` decides which sites need help. It collects `http` and `https` URL literals on a site `externally_connectable.matches` lists, found in the add-on's own pages and scripts that make frames (an `<iframe` tag or an `"iframe"` string), skipping content scripts and lavaduct's own files. Each becomes a `<scheme>://<host>/*` pattern. It runs only when the Chrome ID is known, since without it there is no Chrome origin to extend, and a URL built at runtime isn't seen. For those sites the conversion adds `webRequest`, `webRequestBlocking`, `declarativeNetRequestWithHostAccess` (unless the add-on already has `declarativeNetRequest`) and host access to each site, and prints a line naming what it relaxes (`grantFramePermissions`, `c9265c8`).

At runtime `frame-grants-bg.js` listens to `webRequest.onHeadersReceived`, blocking, for `sub_frame` loads of those sites:

1. It acts only on a frame loaded by this add-on's own page with only this add-on's pages above it (`originUrl` and every `frameAncestors` entry), and never on a redirect. Top-level loads, other add-ons' frames, frames under web pages, and navigations the framed page starts itself are left alone.
2. If every `frame-ancestors` in the response lists `chrome-extension://<chrome id>`, it adds a session rule for that exact URL (`regexFilter`, `sub_frame`, this add-on as initiator, that tab) that replaces the response's `Content-Security-Policy` with the site's own `frame-ancestors` plus this add-on's origin, its `object-src` and its `base-uri`. It then answers with `redirectUrl` set to the same URL, so the frame loads again under the rule.
3. The rule goes when the second response arrives, on a load error, or after 60 seconds. Rule IDs come from `2147480100` to `2147480199`, just above the shim's own, and a background that starts again clears any that were left over. A response that already lets this add-on in only has old rules for its URL removed.

The rule replaces the policy because an MV3 add-on can't edit one in place. webRequest can only add policies, and an added policy only ever makes a page stricter. A declarativeNetRequest rule sets a fixed value before any webRequest listener sees the response, and a fixed copy of a policy with a per-response script nonce would stop the page's own scripts. So for that one frame the rest of the site's policy, `script-src` included, is dropped. `X-Frame-Options` needs nothing, since Firefox ignores it once `frame-ancestors` is present. Cookies need nothing either: according to the design notes, measured in Firefox 153, a frame under an extension page with access to the site gets the site's first-party cookies.

### Frame view

In Chrome a framed page can tell its parent by the `chrome-extension://<id>` origin: the parent's messages carry it, `location.ancestorOrigins` lists it, and the page posts back to it. claude.ai checks `location.ancestorOrigins[0]` against a Chrome extension origin to learn the extension's ID. In Firefox the parent is `moz-extension://<uuid>`.

`frame-view-cs.js` runs first in each frame of a matched site. In a frame whose `location.ancestorOrigins[0]` is this add-on's own origin, it puts that origin on the page's real window (`window.wrappedJSObject`) under a name specific to the channel, before any of the page's scripts run. `frame-view-page.js`, in the page's world, takes the value and deletes it, and from then on, in that frame only:

- `MessageEvent.prototype.origin` reads the Chrome origin for messages from the parent's real origin;
- `MessageEvent.prototype.source` and `window.parent` give a proxy of the parent whose `postMessage` sends a message addressed to the Chrome origin to the parent's real one;
- `location.ancestorOrigins` itself can't be changed, so `String.prototype.match` and `RegExp.prototype.test` answer for the Chrome origin when the string is exactly the parent's real origin and the pattern's source mentions `chrome-extension`.

Nothing changes in another frame, for another origin, or without a Chrome ID (`c9265c8`). `test/firefox-framed-site.test.js` runs the whole arrangement in a real Firefox: the framed site finds the Chrome ID in its parent's origin, messages the add-on through the bridge, gets an answer after the add-on sets a rule built from Chrome's enum objects, and trades a `MessagePort` with its parent.

## Opting out

| Flag | Effect |
|---|---|
| `--no-shim` | No shim file and no injection into pages, background scripts or content scripts; no `chrome.debugger` emulation and none of its permissions. For extensions that already run in Firefox as they are. |
| `--no-oauth-bridge` | No page bridge and no frame grants ([[OAuth Bridge]]) |
| `--panel-query <q>` | Replaces the derived window-mode query; `""` for none |
| `--debug` | Builds the shim with the debug ring. Refused together with `--no-shim` |

See [[CLI Reference]].

## Tests

| Test | What it pins |
|---|---|
| `shim-sidepanel.test.js` | `open()` calls `sidebarAction.open` before returning; the click behavior survives a restart; tab panels; `open()` while already open; members Firefox has are never replaced |
| `shim-panel-query.test.js` | The window-mode query and the panel page read off a bundle |
| `shim-offscreen.test.js` | The hidden frame, one at a time, keep-alive, background only, no `clients` global without a worker |
| `shim-identity.test.js` | The `getAuthToken` flow, the cache, callbacks, `getProfileUserInfo` |
| `shim-favicon.test.js` | The `fetch` wrapper and the `<img>` fixer |
| `shim-sw-scope.test.js` | `ServiceWorkerGlobalScope` in the background only |
| `shim-firefox-gaps.test.js` | Runtime DNR rules, `getContexts`, `setAccessLevel`, `AccountStatus`, `window.chrome`, `storage.managed`, userScripts, webpack chunks, `self.registration`, `navigator.serviceWorker`, Web Lock names |
| `shim-enums.test.js` | Chrome's enum objects and key spellings, `CHROME_UPDATE` |
| `shim-backend-origin.test.js`, `firefox-backend-origin-host-access.test.js` | The `Origin` rule, and in Firefox that it applies only where the add-on has host access |
| `shim-sw-lifecycle.test.js`, `shim-sw-controller.test.js`, `shim-sw-state-minified.test.js`, `shim-manifest-service-worker.test.js`, `shim-worker-storage-global-assign.test.js` | The worker's lifecycle events, `controller`, minified state reads, `getManifest().background.service_worker`, assignable storage globals |
| `shim-chrome-urls.test.js`, `shim-external-ids.test.js`, `shim-injected-scripts.test.js`, `shim-declarative-content.test.js` | `chrome://` pages, the external sender filter, the shim in injected files, `declarativeContent` |
| `shim-dnr-own-id-domain.test.js`, `shim-dnr-domain-not-host.test.js` | Runtime rules naming the add-on's own ID, and domains that are no host name |
| `shim-storage-clone-fallback.test.js`, `shim-storage-accessor-values.test.js`, `shim-session-content-scripts.test.js` | `storage.set` values Firefox can't clone or reads past, the `storage.session` stand-in |
| `shim-proxy-settings.test.js`, `firefox-proxy-settings.test.js` | The `proxy.settings` emulation, and a page proxied in Firefox |
| `shim-promise-only-callback.test.js`, `shim-userscript-import-base.test.js`, `shim-listener-falsy-filter.test.js`, `shim-browser-action-alias.test.js`, `shim-menus-browser-action-context.test.js`, `shim-default-cookie-store.test.js` | Promise-only methods, user-script imports, falsy listener filters, `browserAction`, the menu context, the default cookie store |
| `shim-content-json-realm.test.js`, `firefox-content-json-realm.test.js`, `shim-custom-event-detail.test.js`, `firefox-custom-event-detail.test.js` | `json()` and `CustomEvent` details across realms |
| `shim-own-id-selector.test.js`, `firefox-own-id-selector.test.js` | Selectors built from the add-on's own ID |
| `shim-own-chrome-id-messages.test.js`, `shim-tabs-query-frozen.test.js`, `shim-event-has-listeners.test.js`, `shim-downloads-determining-filename.test.js`, `shim-management-homepage-url.test.js`, `shim-dnr-action-count-options.test.js` | Messages to the add-on's own Chrome ID, `tabs.query`'s `frozen`, `hasListeners()`, `onDeterminingFilename`, `homepageUrl`, `setExtensionActionOptions`; the first two also run in Firefox |
| `shim-webrequest-error-names.test.js`, `firefox-webrequest-error-names.test.js` | Chrome's error names for blocked and aborted requests, and in Firefox which events get them |
| `shim-injected-paths-from-root.test.js`, `firefox-injected-paths-from-subfolder.test.js` | Injected files and stylesheets resolve from the add-on's root, from MV3 and MV2 pages in a subfolder |
| `shim-own-chrome-urls.test.js`, `firefox-own-chrome-urls.test.js` | Requests to the add-on's Chrome origin, and its shipped manifest |
| `shim-content-window-builtins.test.js`, `firefox-content-window-builtins.test.js`, `firefox-content-window-globals.test.js`, `firefox-content-window-method-receiver.test.js`, `firefox-content-console-assign.test.js`, `firefox-content-prototype-assign.test.js` | The content-script `window` parts: built-ins, declared globals, method receivers, assignable console, DOM prototype and window methods |
| `shim-webnavigation-filters.test.js`, `firefox-webnavigation-filter.test.js`, `shim-port-disconnect-last-error.test.js`, `firefox-port-disconnect-last-error.test.js`, `shim-last-error-undefined.test.js`, `firefox-last-error-undefined.test.js`, `shim-onmessage-listener-released.test.js` | `webNavigation` filters, a port's error as `lastError`, `lastError` undefined without an error, and removed `onMessage` listeners let go |
| `firefox-user-script-tab-message.test.js`, `firefox-user-script-world-event-detail.test.js` | Tab messages to the USER_SCRIPT world, its CustomEvent details and missing `cloneInto` |
| `firefox-identity-loopback.test.js` | `getAuthToken`'s loopback flow end to end in Firefox, against a stand-in provider |
| `shim-debugger-hold-document.test.js`, `firefox-debugger-dialog-during-load.test.js` | Documents held until the debugger hooks are in |
| `shim-debug-console-scuttled.test.js` | The debug ring's console tee after LavaMoat scuttles `console` |
| `shim-oninstalled.test.js` | Repeated installs on temporary loads |
| `shim-debugger.test.js` | The debugger emulation, with a `node:vm` context standing in for the tab |
| `shim-debug.test.js` | The debug ring, and that a release build has none |
| `shim-html-inject.test.js` | The page injection |
| `background-wire.test.js`, `background-wire-importscripts-indirect.test.js`, `background-wire-sentry-debug-id-chunks.test.js`, `background-wire-webpack-unreachable-chunks.test.js` | `wireBackground`: hoisting (indirect calls and forwarders too), module workers, webpack chunks |
| `frame-grants.test.js` | Frame grants and frame view |
| `firefox-debugger.test.js`, `firefox-sidebar-tab.test.js`, `firefox-framed-site.test.js` | The same paths in a real headless Firefox; they skip when no Firefox is installed |

`test/shim-sandbox.js` runs the generated shim in `node:vm` against a fake Firefox API. [[Testing and Debugging]] has the details.

## Where the docs and the code disagree

- README drift: the README says the add-on's own requests to the hosts it has access to carry its Chrome origin. The shim adds that rule only when the Chrome ID is known and the add-on already holds a declarativeNetRequest permission (`installBackendOrigin` returns early without `declarativeNetRequest.updateSessionRules`), and the conversion adds none for it.
- The `sidePanel` advice in the compat table and in the manifest analysis says `open()` outside a user action is refused. Since `332d83b` it resolves when the sidebar is already open in that window.
- `debug-ring.js` says it lights up the page bridge scripts wherever the shim runs. The page-world half and the relay don't run with the shim (see the debug log caveats).

## Related pages

- [[OAuth Bridge]]: `chrome.identity`, the Chrome ID, and the page bridge's message path.
- [[Manifest Transform]]: `sidebar_action`, the permissions the shim's parts need, the static DNR rules.
- [[Conversion Pipeline]]: where `writeShim`, `applyOAuthBridge` and `wireBackground` run.
- [[Firefox Quirks]]: the Firefox behaviors behind each part of the shim.
- [[Testing and Debugging]]: running the shim tests and reading a `--debug` log.

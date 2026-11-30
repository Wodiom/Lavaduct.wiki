# Limitations and FAQ

What conversion can't fix, what you need to run lavaduct, and answers to the problems people actually hit. Most limits here come from Firefox, AMO or the extension's own servers, and no change to lavaduct would remove them. The [[Firefox Quirks]] page covers the Firefox behaviors lavaduct does work around.

If a symptom here matches yours, it's working as designed. Read the remedy before filing an issue.

---

## Contents

- [Limitations](#limitations)
  - [1. Release Firefox installs only signed add-ons](#1-release-firefox-installs-only-signed-add-ons)
  - [2. AMO signing is Mozilla's process](#2-amo-signing-is-mozillas-process)
  - [3. A temporary add-on lasts until Firefox quits](#3-a-temporary-add-on-lasts-until-firefox-quits)
  - [4. The sidebar isn't Chrome's side panel](#4-the-sidebar-isnt-chromes-side-panel)
  - [5. chrome.debugger is an emulation](#5-chromedebugger-is-an-emulation)
  - [6. Some declarativeNetRequest rules can't be kept](#6-some-declarativenetrequest-rules-cant-be-kept)
  - [7. Web pages can send messages, not open ports](#7-web-pages-can-send-messages-not-open-ports)
  - [8. Sign-in that depends on the Chrome extension's identity](#8-sign-in-that-depends-on-the-chrome-extensions-identity)
  - [9. Native apps may check who is calling](#9-native-apps-may-check-who-is-calling)
  - [10. User scripts need a one-time grant](#10-user-scripts-need-a-one-time-grant)
  - [11. What the service worker emulation can't do](#11-what-the-service-worker-emulation-cant-do)
  - [12. APIs Firefox doesn't have](#12-apis-firefox-doesnt-have)
  - [13. Android, snap and Flatpak](#13-android-snap-and-flatpak)
  - [14. Add-ons that take their own Firefox branch](#14-add-ons-that-take-their-own-firefox-branch)
  - [15. Content scripts live beside the page, not in their own world](#15-content-scripts-live-beside-the-page-not-in-their-own-world)
  - [16. Proxy add-ons](#16-proxy-add-ons)
  - [17. Smaller conversion edges](#17-smaller-conversion-edges)
  - [18. What hasn't been proven yet](#18-what-hasnt-been-proven-yet)
- [Requirements](#requirements)
- [FAQ](#faq)
- [Filing an issue](#filing-an-issue)

---

## Limitations

Each entry says what breaks, why, and what you can do about it.

### 1. Release Firefox installs only signed add-ons

**What breaks.** Release and Beta Firefox refuse an add-on Mozilla hasn't signed. Turning `xpinstall.signatures.required` off does nothing there.

**Why.** Those builds are compiled with `MOZ_REQUIRE_SIGNING`, which makes the pref inert. Nightly, Developer Edition, ESR and unbranded builds honor it. lavaduct reads the flag out of each install's `omni.ja` (`--doctor` shows it).

**What you can do.** Pick one: set AMO credentials and let `--sign auto` (the default) sign through AMO; install into Nightly, Developer Edition or ESR with `--firefox nightly` and the unsigned route; or accept a temporary add-on (limitation 3). A forced `--sign unsigned` against release Firefox stops with this explanation rather than half-installing. See [[Install and Profiles]].

### 2. AMO signing is Mozilla's process

**What breaks.** Several things lavaduct can't control:

- Unlisted add-ons are signed automatically but stay under [Mozilla's add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/) and can be reviewed after signing. Obfuscated or minified code may be rejected, and a signed add-on can be disabled later.
- From 2026-12-01 the policies require the source code of any machine-generated or minified code. Most Chrome Web Store extensions contain such code, and lavaduct can't supply the source for you.
- Signing uploads the extension's code to Mozilla under your developer account. Only submit extensions you're allowed to redistribute.
- AMO takes about ten submissions an hour, never accepts a version number twice for the same add-on, and gives an add-on ID to whoever submits it first.
- AMO asks new add-ons for `data_collection_permissions`, which only the extension's author can answer truthfully.
- As of late October 2026, AMO answers 404 when a client polls an unlisted version for its signing status ([web-ext#3913](https://github.com/mozilla/web-ext/issues/3913)).
- AMO's validator refuses a `.js`, `.json`, `.html` or other text file of 5 MiB or more. LastPass, Loom and Honey ship bundles that size. lavaduct doesn't split bundles, so the amo route stops before uploading anything ([[AMO Signing]]); use the unsigned route (Nightly, Developer Edition, ESR) or the temporary one.

**Why.** These are AMO's rules and AMO's servers.

**What you can do.** lavaduct waits out the rate limit, adds a fourth version component when contents change under the same version (or asks for `--addon-version` when there are already four), and derives an add-on ID with a per-user salt so yours never collides with anyone else's. Pass `--data-collection none` (or the real categories) if you know the answer. While web-ext#3913 lasts, the amo route can fail to fetch a file AMO did sign: the run ends with "AMO lost track of version ...", and running it again submits a new version. Download the signed file from the Developer Hub instead. lavaduct prints a policy reminder the first time it uses AMO. See [[AMO Signing]].

### 3. A temporary add-on lasts until Firefox quits

**What breaks.** The temporary route, the default without AMO credentials on release Firefox, loads the add-on until Firefox quits. Firefox reads it from the output folder, so deleting or moving that folder breaks it. A temporary add-on is never in `extensions.json`, so `--list` doesn't show it and `--verify` doesn't apply.

**Why.** That's what a temporary add-on is in Firefox. lavaduct loads it through Firefox's devtools server, the way `web-ext run` and about:debugging do.

**What you can do.** Keep the output folder while Firefox runs, and use limitation 1's options for something permanent. Know what the route turns on: whatever connects to the devtools server controls that Firefox completely, and it asks for no password. On macOS and Linux it listens on a socket in a folder only you can open. On Windows Firefox can only listen on a local TCP port, which other programs on the computer can reach while that Firefox runs. That's why the route uses its own `lavaduct` profile by default instead of yours.

Firefox also fires `runtime.onInstalled` with `reason: "install"` on every temporary load. The shim turns a repeat into an update. Firefox keeps a temporary add-on's storage and internal UUID when it quits, so this works across restarts too, and the add-on's data, a sign-in included, is still there when it's loaded again ([[Firefox Quirks]] A11, M7).

### 4. The sidebar isn't Chrome's side panel

**What breaks.** A converted side panel becomes Firefox's sidebar, which:

- is one per window and stays put as you switch tabs;
- opens only from a user action, so `chrome.sidePanel.open()` from a timer or a message handler is refused unless the sidebar is already open;
- starts closed after install;
- gives add-ons no open or close events (the shim reconstructs them, but a suspended background misses them), and `getLayout()` always answers left.

**Why.** Firefox has no side panel API, only `sidebarAction`, and it enforces the user-action rule.

**What you can do.** Open the sidebar from the toolbar button or Firefox's sidebar menu. For an extension that gives each tab its own panel, the shim keeps a tab's panel in the sidebar and gives a tab without one its panel, the way a toolbar click would ([[Firefox Quirks]] G5).

### 5. chrome.debugger is an emulation

**What breaks.** Firefox gives add-ons no DevTools protocol. lavaduct emulates the commands extensions drive tabs with, and the emulation has hard edges:

- Input is synthetic: `isTrusted` is false and there's no user activation, so a `window.open` triggered by a "click" is blocked by the popup blocker.
- On a page whose CSP forbids `eval`, evaluating code fails.
- Response bodies aren't available, and evaluation, DOM access and console capture stay in the top frame.
- Dialogs are answered in the page (`confirm` returns true) before the client can choose. Dialogs a page opens while it loads are caught too, but only in documents that come from the network; `about:blank`, `srcdoc` and `data:` documents get the hooks after their first scripts ran.
- A "Leave site?" (`beforeunload`) check never stops a navigation the client starts. Typing through the emulation gives the page no user activation, so Firefox skips the prompt and navigates, and unsaved input is lost. In Chrome the same typing counts as user input, and Claude in Chrome's navigate tool reports "Navigation was blocked by a Leave site? dialog". If a person has interacted with the page, Firefox shows its own prompt instead, which the emulation doesn't report.
- Pages Firefox protects from all add-ons (addons.mozilla.org among them) can't be attached.
- Some commands have no Firefox counterpart at all; the list is in [[Firefox Quirks]] H8.
- The emulation needs access to every site, so the converted add-on asks for `<all_urls>`.

**Why.** Everything has to go through `scripting`, `tabs`, `webNavigation` and `webRequest`, which are the APIs Firefox does give add-ons.

**What you can do.** Nothing at the add-on level. Clients that drive ordinary pages with clicks, typing, screenshots and evaluation work; Claude in Chrome's browser tools do ([[Tested Extensions]]).

### 6. Some declarativeNetRequest rules can't be kept

**What breaks.** Rules conditioned on response headers or top domains, rules whose only resource types are `webbundle` or `webtransport`, and rules whose `regexFilter` needs RE2 syntax are dropped with a note. A rule the extension adds at runtime with a `data:` redirect is left out, since no file can be written then. Domain entries that are no host name (`<id>@lavaduct*`, a partial IP) are left out, and a rule that names only such domains goes with them. Firefox enables at most 20 static rulesets (Chrome allows 50) and 1,000 regex rules per add-on. Firefox 160's DNR code is unchanged from 159's, so none of this moved in that release. `declarativeNetRequest.getMatchedRules` doesn't exist in Firefox.

A `regexFilter` that uses RE2 syntax JavaScript also parses, but differently, is kept and matches something else in Firefox: `\A` and `\z` (a literal `A` and `z` there), POSIX classes such as `[[:alpha:]]`, `\pL` and `\Q…\E`. Firefox compiles `regexFilter` as a JavaScript RegExp without the `u` flag and accepts these without a word. None of the large rulesets checked (uBlock Origin Lite, AdBlock, Adblock Plus, AdGuard, Privacy Badger) use them. A redirect `transform` with `scheme: "chrome-extension"` or `"ftp"`, which Chrome accepts, is dropped by Firefox, which takes `http`, `https` and `moz-extension`.

**Why.** Firefox lacks those conditions and types, compiles patterns as JavaScript regular expressions, and refuses `data:` redirect targets ([bug 1622986](https://bugzilla.mozilla.org/show_bug.cgi?id=1622986)). Static `data:` redirects are rewritten to files in the add-on, which covers ad blockers' stand-in resources.

**What you can do.** Read the DNR warnings the conversion prints, or `--analyze --json`, to see what was dropped and which rulesets won't load. For the 30,000-rule static quota, lavaduct raises `extensions.dnr.guaranteed_minimum_static_rules` to 330,000 in the profile when the add-on needs it. That raises the limit for every add-on in that profile, and a higher value you set yourself stays.

### 7. Web pages can send messages, not open ports

**What breaks.** Firefox has no `externally_connectable`. lavaduct's page bridge gives the listed sites `chrome.runtime.sendMessage`, but a port they open with `runtime.connect` never connects.

**Why.** Firefox only delivers `onMessageExternal` from other add-ons. The bridge relays one message and one answer at a time.

**What you can do.** Nothing in the add-on, unless the site can fall back to `sendMessage`. Two more catches: telling messages for this add-on apart from messages for another extension needs the Chrome ID, which comes from the manifest's `key` (a Web Store download has it, a plain `.zip` may not), and `--no-oauth-bridge` turns the bridge off entirely. See [[OAuth Bridge]].

### 8. Sign-in that depends on the Chrome extension's identity

**What breaks.** Anything a server ties to the Chrome extension's origin or ID: an OAuth redirect URI registered as `chrome-extension://<id>/...`, a site that lets only `chrome-extension://<id>` frame it, a backend that accepts only that origin, and Google sign-in through `identity.getAuthToken`, whose OAuth client is registered for the Chrome extension.

**Why.** A Firefox add-on's pages live at `moz-extension://<random UUID>`, different on every install, and the registration is on someone else's server. lavaduct leaves concrete `chrome-extension://<id>` URLs in the code alone for exactly this reason: rewriting a registered redirect URI turns a working flow into "redirect URI not supported".

**What you can do.** lavaduct covers the common shapes when the Chrome ID is known. It sends the Chrome origin on the add-on's own requests to every host it has access to, and lets the add-on's own pages frame a site that allows the Chrome origin. For that one frame, the site's CSP is cut down to its `frame-ancestors` (plus the add-on), `object-src` and `base-uri`; the README's "What the converter relaxes" spells out the trade-off. A `runtime.id` origin the code sends as a referer header becomes the Chrome origin too. A URL to the add-on's own Chrome ID that names one of its packaged files resolves to the add-on in Firefox; one that names a page the add-on doesn't ship is taken for a redirect URI and left alone ([[Firefox Quirks]] D3).

`getAuthToken` doesn't get Google sign-in working. It runs Google's flow through Firefox's loopback redirect (`http://127.0.0.1/mozoauth2/...`), and Firefox completes that flow, but Google refuses the loopback for the Chrome extension OAuth clients that extensions ship in their manifest (`invalid_request`), and refuses Firefox's other redirect address as well (`redirect_uri_mismatch`). The sign-in window shows Google's "Access blocked" page. It would take an OAuth client that allows the loopback, which only the extension's developer can create ([[Firefox Quirks]] F2). Beyond that, the provider has to accept a Firefox redirect.

### 9. Native apps may check who is calling

**What breaks.** An add-on that talks to a native app (`connectNative`, `sendNativeMessage`) can still be refused by the app.

**Why.** Firefox reads its own host manifests and starts the host with the manifest path and the add-on ID as arguments, where Chrome passes the caller's origin. A host that verifies its caller may not accept a Firefox add-on.

**What you can do.** With `--install` (or `--native-hosts`), lavaduct registers the add-on with each native app whose Chrome host manifest on this machine allows the extension, without touching Chrome's manifests. Apps that aren't installed, or whose manifest doesn't list the extension, aren't registered. Claude in Chrome's two hosts answered with Firefox's arguments. If yours doesn't, it's the app's check.

### 10. User scripts need a one-time grant

**What breaks.** Userscript managers (Tampermonkey and the like) install, but scripts don't run until you grant the "user scripts" permission.

**Why.** Firefox treats `userScripts` as optional-only and grants it at runtime, never at install. The shim keeps the extension's listeners waiting until the grant arrives.

**What you can do.** Open about:addons, select the add-on, and turn on the permission under its permissions tab. You only do it once per install.

Even with the grant, userscript managers behave differently in places:

- `@run-at document-start` scripts in Violentmonkey and Tampermonkey often run once the page has loaded. Measured with Violentmonkey 2.50.0 in Firefox 160, such a script ran at `readyState` `complete`, after the page's own inline script. In Chrome both get their scripts synchronously by reading a blob URL the background created. In Firefox a content script or user-script world can't read the add-on's `blob:moz-extension://` URLs, so they wait for a message instead. The data would have to reach the world before the page's first script, which depends on the manager's own registration logic, so lavaduct has no general fix.
- `tabs.connect` ports don't reach user scripts; Chrome's do. `tabs.sendMessage` does since `adb3adf` ([[Firefox Quirks]] F31), which is how Violentmonkey's `GM_xmlhttpRequest` answers arrive. Tampermonkey's works too, for `http://` hosts since `84661ba` ([[Firefox Quirks]] B12).

### 11. What the service worker emulation can't do

**What breaks.** A Chrome background is a service worker; in Firefox it's an event page. The shim gives pages `navigator.serviceWorker` and the background `clients`, `registration` and the `message` event, but:

- `navigator.serviceWorker.controller` is the worker, except when the worker handles `fetch`: nothing can answer the pages' fetches the way a worker's fetch handler does, so it stays null there;
- there's no Push API, and a bundle that uses `pushManager` gets no registration stand-in (it still gets the worker's `state`). Firebase Cloud Messaging refuses to start in a converted background ("messaging/only-available-in-sw", "messaging/unsupported-browser"), so push-driven features don't arrive (Avira Password Manager);
- content scripts and the add-on's pages framed in a site get `storage.session` only through a stand-in the background answers, and only for an add-on whose code calls `setAccessLevel`. Each call is a message round trip, and an access level the background sets only in `onInstalled` is lost when Firefox suspends the event page; set it at startup, as Chrome's documentation does;
- `importScripts` reached through `bind`, an alias or `self["importScripts"]` isn't hoisted, and neither is a call through `apply` or a forwarding function whose URLs aren't string literals the converter can follow (a computed name, a template with an interpolation, a forwarder passed around as a value). The scripts it loads never run, and the analyzer warns. Calls through `call`, `apply` and forwarders like Closure's safe importScripts are hoisted when each URL comes down to one literal ([[Firefox Quirks]] A2). `WorkerGlobalScope` stays undefined in the event page, so code gated on it takes its non-worker branch;
- Firefox suspends an idle event page after about 30 seconds, even with a content script's port open. The shim keeps it awake while an offscreen document is open, while a `waitUntil` promise is pending, while a debugger session is attached, and while the page bridge waits for an answer; anything else has to survive a restart.

**Why.** Firefox runs no service worker for add-ons.

**What you can do.** Nothing at the add-on level.

### 12. APIs Firefox doesn't have

**What breaks.** Calls into APIs Firefox lacks and the shim doesn't cover. `--analyze` lists each one with the Firefox release that added it, or none. The October round's one hard failure was Picture-in-Picture: Firefox offers pages no script API to start picture-in-picture, and rejects the `enterpictureinpicture` media session action. Others seen in November 2026:

- `chrome://` pages other than the new tab and shortcuts pages (settings, history, downloads, extensions) can't be opened by an add-on; `tabs.create` and `tabs.update` refuse them. `tabs.update` can't send a tab to Firefox's new tab page either, unless the add-on has its own.
- `navigator.usb` is undefined, so hardware-wallet flows over WebUSB (Rabby's Ledger code) don't work.
- `notifications.onButtonClicked` isn't implemented (Lightshot, Fireflies, BlockSite), and `navigator.userAgentData` is Chrome-only (HARPA AI).
- `chrome.tabCapture` and `chrome.desktopCapture` don't exist, so screen and tab recorders can't record (Screenity; Otter.ai's meeting capture).
- `declarativeNetRequest.getMatchedRules` doesn't exist, so tracker counters built on it show errors or nothing (Avast Online Security's anti-tracking panel, Stands).
- Firefox fixes a download's filename in `downloads.download()` before the download has an ID, so `downloads.onDeterminingFilename` can't be emulated. The shim defines it as an event that never fires: an add-on that renames downloads there (Image Downloader's folder and rename options) downloads under Firefox's own names ([[Firefox Quirks]] F29).
- Manifest keys Firefox ignores with a warning include `commands.<name>.global` (no global shortcuts), `action.default_state` (the action starts enabled), `chrome_settings_overrides.startup_pages`, `search_provider` `alternate_urls`, `image_url`, `instant_url` and `prepopulated_id`, `storage.managed_schema`, `oauth2`, `tts_engine`, `file_handlers`, `file_browser_handlers`, `input_components`, `version_name`, `offline_enabled`, `cross_origin_embedder_policy` and `cross_origin_opener_policy`.

**Why.** Firefox's API surface, as recorded in `@mdn/browser-compat-data`.

**What you can do.** Read the analyzer's warnings before converting. A missing API is a warning, not an error, so the conversion goes ahead and the extension decides how badly it minds. See [[Analyzer]].

### 13. Android, snap and Flatpak

**What breaks.** `--platforms android` or `all` writes `browser_specific_settings.gecko_android`, but lavaduct never installs onto an Android device. On Linux, snap Firefox only reads folders in your home directory that aren't hidden, and Flatpak Firefox only reads `~/Downloads`. Profiles created only in Firefox's newer profile manager live in a database rather than `profiles.ini`, so lavaduct doesn't list them.

**Why.** Firefox's sandboxing and profile storage.

**What you can do.** For snap or Flatpak, pass `--output` to put the files where Firefox can read them; lavaduct warns when they aren't. For an unlisted profile, pass `--profile <path>`.

### 14. Add-ons that take their own Firefox branch

**What breaks.** Some Chrome builds check whether they run in Firefox, through the user agent, `window.wrappedJSObject` in a content script, or `cloneInto`, and then run code written for the vendor's own Firefox build. That code can need files, permissions or an MV2 API the Chrome package doesn't have. Seen in November 2026:

- Enhancer for YouTube 3.0.19's content scripts switch themselves off on `window.wrappedJSObject`, so videos stay paused.
- Keepa 5.76 waits for consent on a page only its Firefox build ships, and opens an empty tab on install.
- Checker Plus for Gmail expects a script its Chrome manifest only loads in the offscreen document.
- Tab Session Manager 7.4.0 passes `cookieStoreId` to `tabs.create`, which Firefox refuses without the `cookies` permission. The shim covers the default store; a session saved from container tabs still can't restore into its containers.
- Total Adblock reads `contentSettings`, which Firefox doesn't have.
- Touch VPN 5.0.23's Chrome build refuses Firefox itself: after a user-agent check its PAC generation throws "firefox not supported". The vendor ships a separate Firefox add-on.
- MetaMask 13.38.2 picks its Firefox path by user agent and there treats only ports named popup, notification and fullscreen as its UI. The side panel's port (`sidepanel`) is handled as a web page's, so the sidebar waits for an initialization message that never comes and shows "background_init_timeout". The full-screen onboarding page works.

**Why.** The branch was written for another package and another manifest.

**What you can do.** lavaduct leaves those branches alone and doesn't spoof the user agent ([[Firefox Quirks]] D7). It covers a few shapes generally: `browserAction` in MV3 (F17), the `browser_action` menu context (F18), the default cookie store (F21). If the extension is on addons.mozilla.org, install that version instead.

### 15. Content scripts live beside the page, not in their own world

**What breaks.** A Firefox content script sees the page's objects through Xray wrappers, where Chrome gives each content script world its own copies.

- `Object.freeze` or `Object.preventExtensions` on `Crypto`, `TextEncoder` and the other DOM constructors and their prototypes throws "can't prevent extensions on this object". Extensions that harden their content script this way stop at that throw. Rabby 0.94.15 is one: its Warden throws on `Crypto`, the content script never relays, and a page's `window.ethereum` requests time out.
- `postMessage` data a content script receives is built in the page's realm ([[Firefox Quirks]] J9). Reading it works; storing an object into it throws. The shim fixes the same problem for `json()` (J6) and for `CustomEvent` details it hands the page (J7), not for `postMessage`.
- A page window's `Symbol` is opaque, so `parent.Symbol.for` is undefined (Stylus in URL-less frames; J8).
- Add-ons can't run in Firefox's built-in PDF viewer. Firefox shows PDFs in pdf.js (`resource://pdf.js`), and `scripting.executeScript` is refused there ("Missing host permission for the tab") even with `<all_urls>`. Hypothesis can't annotate a PDF opened that way. Chrome's viewer is detected and swapped for the extension's own.

**Why.** Firefox's content-script sandbox.

**What you can do.** Nothing at the add-on level.

### 16. Proxy add-ons

**What breaks.** The shim emulates Chrome's `proxy.settings` on `proxy.onRequest`, which needs no private-window grant ([[Firefox Quirks]] F13), with these exceptions:

- `auto_detect` only Firefox's own setting can do, and that needs the add-on allowed in private windows.
- A PAC script that needs real DNS answers gets them only when the add-on has the `dns` permission; otherwise a lookup fails.
- An add-on whose own sandbox CSP forbids `eval` can't run PAC scripts; its requests go direct.
- PAC scripts need Firefox 154 or later, where manifest sandbox pages exist. On ESR 153 `set()` with `pac_script` is refused with the reason; `fixed_servers` and `direct` work.

**Why.** Firefox's `proxy.settings` takes another config and refuses changes without the private-window grant, and code can only be compiled in a sandbox page.

**What you can do.** For `auto_detect`, allow the add-on in private windows (about:addons → the add-on → Run in Private Windows). Add-ons that detect `browser.proxy.onRequest` and use their own Firefox code (ZeroOmega) need that grant too.

### 17. Smaller conversion edges

- A manifest path's case is matched to the file on disk, but a page or script that loads a file under the wrong case still misses it in a packed add-on.
- An input without a Chrome key gets an add-on ID from its name alone, so two different extensions with the same name collide. Pass `--addon-id`.
- Downloads over 100 MB (Read&Write, Keeper) are refused; download the `.crx` yourself and pass the file.
- A `chrome-extension://` URL built by concatenation (`"chrome-extension://" + id + "/page.html"`) gets only the `moz-extension:` scheme. When `id` is the add-on's `runtime.id` or its Chrome ID rather than its UUID host, the URL still doesn't resolve as an image, a frame or a tab. Template literals are handled ([[Firefox Quirks]] D3), and a `fetch` or XHR the add-on opens at its own Chrome origin is redirected (D10). A URL built inside WebAssembly or another compiled blob isn't seen by the rewrites at all.
- `webRequest.onErrorOccurred` reports network failures other than a block or an abort under Firefox's names (`NS_ERROR_UNKNOWN_HOST`, `NS_ERROR_NET_RESET`, …), not Chrome's `net::ERR_*`, because they don't map one to one. Proxy and VPN add-ons that sort failures by Chrome's names (Browsec's Chromium branch, Hola, Urban VPN) may misfile them ([[Firefox Quirks]] F24).
- webRequest gives no `documentId` for a frame's own navigation request, so an add-on can't inject into the new document before `webNavigation.onCommitted` (F25).

### 18. What hasn't been proven yet

Every real extension tested so far ran on macOS, nearly always loaded temporarily into release Firefox. Real extensions have gone through the unsigned route in Nightly 162, Developer Edition 161 and ESR 153.7, and survived a restart with their settings; Beta 161 has only run a small probe add-on, on the temporary and headless routes. None has been signed by AMO, the prompt routes haven't been run against a visible Firefox that takes the `.xpi` over a forwarded command line, and Windows and Linux have only run the test suite. That's a gap in evidence, not a known breakage. See [[Tested Extensions]] and [[Testing and Debugging]].

---

## Requirements

lavaduct runs on macOS, Windows and Linux with Node.js 22.13 or newer, for Node's built-in `WebSocket` and `node:sqlite`. It has no runtime dependencies.

Converting and analyzing need nothing else. Installing needs a Firefox at least as new as the add-on's `strict_min_version`, which defaults to 153.0, the current ESR; `--min-firefox` changes it, and an install into an older Firefox is refused before the conversion builds anything. `--headless` needs Firefox 138 or newer.

ESR 153.7 meets the default minimum, with one gap: it doesn't know `sandbox` or `content_security_policy.sandbox` (Firefox 154). It warns "unexpected property" and loads sandbox pages as ordinary extension pages, so `eval` there fails, PAC scripts included. The analyzer says so whenever `--min-firefox` is below 154.

The amo route needs AMO API credentials. Create them on AMO's [API credentials page](https://addons.mozilla.org/developers/addon/api/key/) and set `LAVADUCT_AMO_KEY` and `LAVADUCT_AMO_SECRET`; web-ext's `WEB_EXT_API_KEY` and `WEB_EXT_API_SECRET` work too.

`lavaduct --doctor` lists the Firefox installs it finds with their channel, version and whether they can run unsigned add-ons, the profiles, the Node version, whether AMO credentials are set and work, and where lavaduct keeps its files.

---

## FAQ

### The add-on disappeared when I restarted Firefox.

It was a temporary add-on: without AMO credentials, release Firefox can't take anything else (limitation 1). The run's output said "Signing (temporary)" and why. Its data isn't lost: load it again and it finds its storage, so a sign-in usually survives. Set AMO credentials for a signed install, or install into Nightly, Developer Edition or ESR with `--firefox <channel> --sign unsigned`.

### Firefox won't install the `.xpi`; it says it can't verify it.

An unsigned `.xpi` opened in release or Beta Firefox. Same answer as above. `--sign unsigned` against such a Firefox refuses up front with the reason.

### AMO signing is taking forever, or the run says AMO lost track of the version.

lavaduct waits up to 15 minutes, then prints the status URL and exits 1; running the same command again resumes polling that version without uploading again. "AMO lost track of version ..." right after a submission is most likely AMO's 404 bug (limitation 2): get the signed file from the Developer Hub.

### AMO says the add-on ID belongs to someone else.

A 403 on submission means another AMO account submitted that ID first. A derived ID includes a random salt created on your machine, so in practice this happens with an ID you chose. Pick another with `--addon-id`.

### AMO says the version was already used.

AMO never reuses a version number, even a rejected or deleted one. lavaduct adds a fourth component one higher than any it has recorded (1.2.3 becomes 1.2.3.1) and retries. When the version already has four parts there's nothing left to bump: pass `--addon-version`.

### A sign-in page says my browser is automated, or a bot.

Pages see `navigator.webdriver` as true in a Firefox started for WebDriver: a `--headless` run, or a Firefox an earlier lavaduct version left running under its remote agent. The temporary route uses the devtools server, which leaves `navigator.webdriver` false, and it restarts a Firefox it finds under WebDriver control (with `--no-firefox-restart` it refuses instead).

### Firefox's address bar is striped and shows a robot.

That Firefox was started by the temporary route with its devtools server listening. It's expected, and web pages can't see it. It goes away when that Firefox quits.

### My ad blocker loads no filter lists, or resets its settings.

Its default lists need more than Firefox's 30,000 static rules per add-on. lavaduct raises `extensions.dnr.guaranteed_minimum_static_rules` to 330,000 in the profile's `user.js` and says so, but Firefox reads it only at startup: restart Firefox if lavaduct told you a restart is needed. The setting stays in `user.js` after the add-on is gone, and applies to every add-on in that profile.

### Does blocking webRequest work?

Yes. Firefox still gives MV3 add-ons blocking `webRequest`. lavaduct adds `webRequestBlocking` to an MV3 add-on that asks for `webRequest`, because Firefox requires it for blocking listeners and Chrome store manifests never declare it.

### Can I convert an MV2 extension?

Yes. Firefox still runs MV2 add-ons, and an MV2 background page is left as it is.

### The welcome page opens every time Firefox starts.

Firefox reports `install` on every temporary load, and the shim reports a repeat as a browser update, across restarts too (limitation 3). If a welcome page still opens each time, the add-on's storage didn't survive: the profile was changed, or the add-on was removed by hand in about:debugging. A signed or unsigned install doesn't have this problem.

### Tampermonkey (or another userscript manager) runs no scripts.

Grant the user scripts permission in about:addons once (limitation 10).

### The extension's button doesn't open its side panel.

The sidebar opens only from a user action. Click the toolbar button again or open it from Firefox's sidebar menu. An extension that opens its panel from a timer or a message can't do that in Firefox (limitation 4).

### The extension can't reach its native app.

Read the "Native app" lines the conversion printed; a skipped app comes with its reason. Then check, in order: the app is installed for Chrome on this machine; the extension's manifest asks for `nativeMessaging`; the conversion knew the extension's Chrome ID (it comes from the manifest's `key`, which a Web Store download has); the app's Chrome host manifest lists `chrome-extension://<that ID>/` in `allowed_origins`; you ran with `--install` or `--native-hosts`, and not `--no-native-hosts`. Then it's limitation 9.

### Snap or Flatpak Firefox can't open the add-on.

Put the output where the sandbox can read it, with `--output`: a non-hidden folder in your home directory for snap, `~/Downloads` for Flatpak.

### `--logs` can't find my add-on.

For an add-on loaded with `--sign temporary`, pass `--profile lavaduct`, and pass the add-on ID rather than its name, because temporary add-ons aren't in the profile's add-on list. If it says the add-on has no internal UUID, Firefox hasn't saved its prefs yet; wait a moment. After a `--headless` run there may be no log at all: that Firefox quits right after loading the add-on, before the ring's first write. [[Testing and Debugging]] has the details.

### Firefox won't start: "This profile was last used with a newer version".

A newer Firefox, often Nightly or Developer Edition, used that profile last. Most often it's lavaduct's own temporary profile, which every install shares, and lavaduct stops with that message before starting Firefox. Use the newer Firefox (`--firefox`), pass another `--profile`, or delete `<state dir>/profiles/lavaduct` to start fresh. `MOZ_ALLOW_DOWNGRADE=1` forces it, at Firefox's own risk.

### The extension's options open, but it does nothing on pages.

Some Chrome builds check whether they run in Firefox and then take a branch written for the vendor's own Firefox build (limitation 14). Enhancer for YouTube 3.0.19 and Keepa 5.76 do. If the extension is on addons.mozilla.org, install that version instead.

### AMO won't sign it: a file is too large.

AMO refuses text files of 5 MiB or more, and lavaduct stops before uploading (limitation 2). Use `--sign unsigned` with Nightly, Developer Edition or ESR, or the temporary route.

### Which Firefox and profile does lavaduct use?

The release channel if it's installed, otherwise the first install it finds; `--firefox release|beta|nightly|esr|developer-edition|<path>` overrides it. The profile is that Firefox's default profile, except on the temporary route, which uses its own `lavaduct` profile. `--profile` takes a name or a path.

### My profile isn't in the list.

Profiles created only in Firefox's newer profile manager aren't in `profiles.ini`. Pass the profile's folder with `--profile <path>`.

### Why is my add-on ID so long?

Unless you pass `--addon-id`, the ID is the extension's Chrome Web Store ID (or a hash of its name for a local input), a salt created once on your machine, and `@lavaduct`. You get the same ID every time you convert the same extension, so a new conversion updates the add-on you installed before and keeps its data. Don't delete `addon-id-salt.json` from lavaduct's state folder unless you mean it: every derived ID changes, and each conversion then installs as a new add-on with empty storage.

### Does it work on Android?

The add-on can declare Android support (`--platforms android` or `all`), but lavaduct doesn't install onto devices.

---

## Filing an issue

Open an issue at [magicelk235/Lavaduct](https://github.com/magicelk235/Lavaduct/issues) for the command-line tool. Problems with the Lavaduct app itself go to [Wodiom/Lavaduct-app](https://github.com/Wodiom/Lavaduct-app/issues). magicelk235/Lavaduct has no issue templates, so include:

- the lavaduct version (`lavaduct --version`), your OS, and the Firefox version and channel;
- the input: a Web Store link, or the extension's name and version;
- the full command and its terminal output;
- `CONVERSION_REPORT.md` from the output folder;
- for something that goes wrong inside Firefox, the `--logs` output of a `--debug` build ([[Testing and Debugging]]).

Check this page and [[Firefox Quirks]] first: a symptom listed here won't change with a bug report, but a concrete idea for a workaround is welcome.

---

**See also:** [[Firefox Quirks]] · [[Install and Profiles]] · [[AMO Signing]] · [[OAuth Bridge]] · [[Runtime Shim]] · [[Analyzer]] · [[CLI Reference]] · [[Tested Extensions]] · [[Testing and Debugging]]

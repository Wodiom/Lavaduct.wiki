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
  - [14. What hasn't been proven yet](#14-what-hasnt-been-proven-yet)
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

**Why.** These are AMO's rules and AMO's servers.

**What you can do.** lavaduct waits out the rate limit, adds a fourth version component when contents change under the same version (or asks for `--addon-version` when there are already four), and derives an add-on ID with a per-user salt so yours never collides with anyone else's. Pass `--data-collection none` (or the real categories) if you know the answer. While web-ext#3913 lasts, the amo route can fail to fetch a file AMO did sign: the run ends with "AMO lost track of version ...", and running it again submits a new version. Download the signed file from the Developer Hub instead. lavaduct prints a policy reminder the first time it uses AMO. See [[AMO Signing]].

### 3. A temporary add-on lasts until Firefox quits

**What breaks.** The temporary route, the default without AMO credentials on release Firefox, loads the add-on until Firefox quits. Firefox reads it from the output folder, so deleting or moving that folder breaks it. A temporary add-on is never in `extensions.json`, so `--list` doesn't show it and `--verify` doesn't apply.

**Why.** That's what a temporary add-on is in Firefox. lavaduct loads it through Firefox's devtools server, the way `web-ext run` and about:debugging do.

**What you can do.** Keep the output folder while Firefox runs, and use limitation 1's options for something permanent. Know what the route turns on: whatever connects to the devtools server controls that Firefox completely, and it asks for no password. On macOS and Linux it listens on a socket in a folder only you can open. On Windows Firefox can only listen on a local TCP port, which other programs on the computer can reach while that Firefox runs. That's why the route uses its own `lavaduct` profile by default instead of yours.

Firefox also fires `runtime.onInstalled` with `reason: "install"` on every temporary load. The shim turns a repeat into an update, but only when the profile keeps a removed add-on's storage between loads, which lavaduct doesn't arrange. Expect a first-run page on each load otherwise ([[Firefox Quirks]] A11).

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
- Dialogs are answered in the page (`confirm` returns true) before the client can choose.
- Pages Firefox protects from all add-ons (addons.mozilla.org among them) can't be attached.
- Some commands have no Firefox counterpart at all; the list is in [[Firefox Quirks]] H8.
- The emulation needs access to every site, so the converted add-on asks for `<all_urls>`.

**Why.** Everything has to go through `scripting`, `tabs`, `webNavigation` and `webRequest`, which are the APIs Firefox does give add-ons.

**What you can do.** Nothing at the add-on level. Clients that drive ordinary pages with clicks, typing, screenshots and evaluation work; Claude in Chrome's browser tools do ([[Tested Extensions]]).

### 6. Some declarativeNetRequest rules can't be kept

**What breaks.** Rules conditioned on response headers or top domains, rules whose only resource types are `webbundle` or `webtransport`, and rules whose `regexFilter` needs RE2 syntax are dropped with a note. A rule the extension adds at runtime with a `data:` redirect is left out, since no file can be written then. Firefox enables at most 20 static rulesets and 1,000 regex rules per add-on.

**Why.** Firefox lacks those conditions and types, compiles patterns as JavaScript regular expressions, and refuses `data:` redirect targets ([bug 1622986](https://bugzilla.mozilla.org/show_bug.cgi?id=1622986)). Static `data:` redirects are rewritten to files in the add-on, which covers ad blockers' stand-in resources.

**What you can do.** Read the DNR warnings the conversion prints to see what was dropped and which rulesets won't load. For the 30,000-rule static quota, lavaduct raises `extensions.dnr.guaranteed_minimum_static_rules` to 330,000 in the profile when the add-on needs it. That raises the limit for every add-on in that profile, and a higher value you set yourself stays.

### 7. Web pages can send messages, not open ports

**What breaks.** Firefox has no `externally_connectable`. lavaduct's page bridge gives the listed sites `chrome.runtime.sendMessage`, but a port they open with `runtime.connect` never connects.

**Why.** Firefox only delivers `onMessageExternal` from other add-ons. The bridge relays one message and one answer at a time.

**What you can do.** Nothing in the add-on, unless the site can fall back to `sendMessage`. Two more catches: telling messages for this add-on apart from messages for another extension needs the Chrome ID, which comes from the manifest's `key` (a Web Store download has it, a plain `.zip` may not), and `--no-oauth-bridge` turns the bridge off entirely. See [[OAuth Bridge]].

### 8. Sign-in that depends on the Chrome extension's identity

**What breaks.** Anything a server ties to the Chrome extension's origin or ID: an OAuth redirect URI registered as `chrome-extension://<id>/...`, a site that lets only `chrome-extension://<id>` frame it, a backend that accepts only that origin, `identity.getAuthToken` with a Google OAuth client that only knows the Chrome extension.

**Why.** A Firefox add-on's pages live at `moz-extension://<random UUID>`, different on every install, and the registration is on someone else's server. lavaduct leaves concrete `chrome-extension://<id>` URLs in the code alone for exactly this reason: rewriting a registered redirect URI turns a working flow into "redirect URI not supported".

**What you can do.** lavaduct covers the common shapes when the Chrome ID is known. It sends the Chrome origin to the backends the add-on's CSP names, and lets the add-on's own pages frame a site that allows the Chrome origin. For that one frame, the site's CSP is cut down to its `frame-ancestors` (plus the add-on), `object-src` and `base-uri`; the README's "What the converter relaxes" spells out the trade-off. `getAuthToken` runs Google's flow through Firefox's loopback redirect (`http://127.0.0.1/mozoauth2/...`), which works only if the extension's OAuth client allows that redirect. That's the extension developer's setting, not yours. Beyond that, the provider has to accept a Firefox redirect.

### 9. Native apps may check who is calling

**What breaks.** An add-on that talks to a native app (`connectNative`, `sendNativeMessage`) can still be refused by the app.

**Why.** Firefox reads its own host manifests and starts the host with the manifest path and the add-on ID as arguments, where Chrome passes the caller's origin. A host that verifies its caller may not accept a Firefox add-on.

**What you can do.** With `--install` (or `--native-hosts`), lavaduct registers the add-on with each native app whose Chrome host manifest on this machine allows the extension, without touching Chrome's manifests. Apps that aren't installed, or whose manifest doesn't list the extension, aren't registered. Claude in Chrome's two hosts answered with Firefox's arguments. If yours doesn't, it's the app's check.

### 10. User scripts need a one-time grant

**What breaks.** Userscript managers (Tampermonkey and the like) install, but scripts don't run until you grant the "user scripts" permission.

**Why.** Firefox treats `userScripts` as optional-only and grants it at runtime, never at install. The shim keeps the extension's listeners waiting until the grant arrives.

**What you can do.** Open about:addons, select the add-on, and turn on the permission under its permissions tab. You only do it once per install.

### 11. What the service worker emulation can't do

**What breaks.** A Chrome background is a service worker; in Firefox it's an event page. The shim gives pages `navigator.serviceWorker` and the background `clients`, `registration` and the `message` event, but:

- `navigator.serviceWorker.controller` is null, because nothing can answer the pages' fetches the way a worker's fetch handler does;
- there's no Push API, and a bundle that uses `pushManager` gets no registration stand-in at all;
- content scripts never get `storage.session`, even after `setAccessLevel`;
- Firefox suspends an idle event page after about 30 seconds. The shim keeps it awake while an offscreen document is open, while a `waitUntil` promise is pending, and while a debugger session is attached; anything else has to survive a restart.

**Why.** Firefox runs no service worker for add-ons.

**What you can do.** Nothing at the add-on level.

### 12. APIs Firefox doesn't have

**What breaks.** Calls into APIs Firefox lacks and the shim doesn't cover. `--analyze` lists each one with the Firefox release that added it, or none. The October round's one hard failure was Picture-in-Picture: Firefox offers pages no script API to start picture-in-picture, and rejects the `enterpictureinpicture` media session action.

**Why.** Firefox's API surface, as recorded in `@mdn/browser-compat-data`.

**What you can do.** Read the analyzer's warnings before converting. A missing API is a warning, not an error, so the conversion goes ahead and the extension decides how badly it minds. See [[Analyzer]].

### 13. Android, snap and Flatpak

**What breaks.** `--platforms android` or `all` writes `browser_specific_settings.gecko_android`, but lavaduct never installs onto an Android device. On Linux, snap Firefox only reads folders in your home directory that aren't hidden, and Flatpak Firefox only reads `~/Downloads`. Profiles created only in Firefox's newer profile manager live in a database rather than `profiles.ini`, so lavaduct doesn't list them.

**Why.** Firefox's sandboxing and profile storage.

**What you can do.** For snap or Flatpak, pass `--output` to put the files where Firefox can read them; lavaduct warns when they aren't. For an unlisted profile, pass `--profile <path>`.

### 14. What hasn't been proven yet

Every real extension tested so far ran on macOS, nearly always in release Firefox, and always loaded temporarily. No real extension has been signed by AMO or installed through the unsigned route, and Windows and Linux have only run the test suite, where some Firefox tests still fail at v0.1.0. That's a gap in evidence, not a known breakage. See [[Tested Extensions]] and [[Testing and Debugging]].

---

## Requirements

lavaduct runs on macOS, Windows and Linux with Node.js 22.13 or newer, for Node's built-in `WebSocket` and `node:sqlite`. It has no runtime dependencies.

Converting and analyzing need nothing else. Installing needs a Firefox at least as new as the add-on's `strict_min_version`, which defaults to 153.0, the current ESR; `--min-firefox` changes it, and an install into an older Firefox is refused before the conversion builds anything. `--headless` needs Firefox 138 or newer.

The amo route needs AMO API credentials. Create them on AMO's [API credentials page](https://addons.mozilla.org/developers/addon/api/key/) and set `LAVADUCT_AMO_KEY` and `LAVADUCT_AMO_SECRET`; web-ext's `WEB_EXT_API_KEY` and `WEB_EXT_API_SECRET` work too.

`lavaduct --doctor` lists the Firefox installs it finds with their channel, version and whether they can run unsigned add-ons, the profiles, the Node version, whether AMO credentials are set and work, and where lavaduct keeps its files.

---

## FAQ

### The add-on disappeared when I restarted Firefox.

It was a temporary add-on: without AMO credentials, release Firefox can't take anything else (limitation 1). The run's output said "Signing (temporary)" and why. Set AMO credentials for a signed install, or install into Nightly, Developer Edition or ESR with `--firefox <channel> --sign unsigned`.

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

Firefox reports `install` on every temporary load (limitation 3). A signed or unsigned install doesn't have this problem.

### Tampermonkey (or another userscript manager) runs no scripts.

Grant the user scripts permission in about:addons once (limitation 10).

### The extension's button doesn't open its side panel.

The sidebar opens only from a user action. Click the toolbar button again or open it from Firefox's sidebar menu. An extension that opens its panel from a timer or a message can't do that in Firefox (limitation 4).

### The extension can't reach its native app.

Read the "Native app" lines the conversion printed; a skipped app comes with its reason. Then check, in order: the app is installed for Chrome on this machine; the extension's manifest asks for `nativeMessaging`; the conversion knew the extension's Chrome ID (it comes from the manifest's `key`, which a Web Store download has); the app's Chrome host manifest lists `chrome-extension://<that ID>/` in `allowed_origins`; you ran with `--install` or `--native-hosts`, and not `--no-native-hosts`. Then it's limitation 9.

### Snap or Flatpak Firefox can't open the add-on.

Put the output where the sandbox can read it, with `--output`: a non-hidden folder in your home directory for snap, `~/Downloads` for Flatpak.

### `--logs` can't find my add-on.

For an add-on loaded with `--sign temporary`, pass `--profile lavaduct`, and pass the add-on ID rather than its name, because temporary add-ons aren't in the profile's add-on list. If it says the add-on has no internal UUID, Firefox hasn't saved its prefs yet; wait a moment. [[Testing and Debugging]] has the details.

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

Open an issue at [magicelk235/Lavaduct](https://github.com/magicelk235/Lavaduct/issues). The repository has no issue templates, so include:

- the lavaduct version (`lavaduct --version`), your OS, and the Firefox version and channel;
- the input: a Web Store link, or the extension's name and version;
- the full command and its terminal output;
- `CONVERSION_REPORT.md` from the output folder;
- for something that goes wrong inside Firefox, the `--logs` output of a `--debug` build ([[Testing and Debugging]]).

Check this page and [[Firefox Quirks]] first: a symptom listed here won't change with a bug report, but a concrete idea for a workaround is welcome.

---

**See also:** [[Firefox Quirks]] · [[Install and Profiles]] · [[AMO Signing]] · [[OAuth Bridge]] · [[Runtime Shim]] · [[Analyzer]] · [[CLI Reference]] · [[Tested Extensions]] · [[Testing and Debugging]]

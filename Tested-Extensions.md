# Tested Extensions

Which real Chrome extensions have been converted with lavaduct and run in Firefox, and what was checked. A row gets a status only from something that ran in Firefox; a clean `--analyze` or a successful build doesn't count.

None of this is a promise. A new version of the extension, or of Firefox, can change any row. When something fails because Firefox can't do it at all, the row points at [[Limitations and FAQ]] instead of explaining it again.

---

## Contents

- [How to read a status](#how-to-read-a-status)
- [Claude in Chrome](#claude-in-chrome)
- [The 46-extension round, October 2026](#the-46-extension-round-october-2026)
- [The 18-extension round, November 2026](#the-18-extension-round-november-2026)
- [The overnight round, November 2026](#the-overnight-round-november-2026)
- [Analyzed or unpacked, not run](#analyzed-or-unpacked-not-run)
- [Couldn't be downloaded](#couldnt-be-downloaded)
- [What hasn't been tested](#what-hasnt-been-tested)
- [Adding a result](#adding-a-result)

---

## How to read a status

| Status | Meaning |
|---|---|
| **Works** | Installed and enabled, its UI renders, and its main job was seen happening on a real page (a page restyled, ad hosts blocked). Errors left open are listed in the row. |
| **Loads** | Installed and enabled, its UI renders, and nothing unexplained turned up. Its main job sits behind an account, a keystroke or a page the run didn't visit, so nobody saw it work. |
| **Open** | Installed and enabled, but the run saw something nobody has explained: errors no one traced, or a page that came up nearly empty. The row says what. |
| **Needs a grant** | Works after a one-time step in Firefox that no converter can take for the user. |
| **Blocked** | Firefox lacks something the extension needs. |

"Version" is the version of the Chrome extension that was converted. "Not recorded" means nobody wrote it down.

---

## Claude in Chrome

Claude in Chrome is the extension lavaduct was built against, and most of its Firefox-specific machinery exists because of it: the `chrome.debugger` emulation, the per-tab sidebar, the framed claude.ai panel, the enum objects and the move of temporary installs from WebDriver to the devtools server.

Version 1.0.106 (Web Store ID `fcoeoabgfenejglbffodgkkbkcdhcgfn`), converted from the Web Store with `--debug` and loaded temporarily over the devtools server into headless release Firefox 160.0 on macOS, at lavaduct `fc77f0c`. Earlier rounds used 1.0.102 on release Firefox 158.0.1 and 159.0, and one frame reproduction used a headless Firefox 153. In the November 2026 hunt, 1.0.72 was also installed through the unsigned route into Nightly 162.0a1, where both native host manifests were registered for its add-on ID and removed again by `--uninstall`. Status: **Works**, with the gaps listed below the table.

| What | How it was checked | Result | Fix |
|---|---|---|---|
| Startup | `--debug` build loaded temporarily in headless Firefox, log read back | The background crashed on `chrome.debugger.onEvent` until the emulation existed; clean afterwards | `c372485` |
| Side panel | The real sidebar in headless Firefox | The classic panel renders its sign-in screen. Claude declares no `side_panel`, so it needed a sidebar made from its `setOptions` page | `3207f90` |
| Sign-in | The maintainer's own Firefox, real account | Sign-in flagged the browser as a bot while temporary loads went through WebDriver BiDi. After they moved to the devtools server, the maintainer's screenshots show the panel signed in | `2f42a38` |
| claude.ai panel frame | Reproduced headless, logged out | Firefox refused the frame (`frame-ancestors` names the Chrome origin); afterwards it loads and posts its ready and auth messages | `c9265c8` |
| "Can't reach the Claude extension" | Headless Firefox 159, signed-in state faked in storage | `RuleActionType` was undefined; afterwards the background answers the frame and creates its session rules | `5fa69a9` |
| Bridge WebSocket | Live handshake to `wss://bridge.claudeusercontent.com` | 403 for the `moz-extension:` origin; opens with the Chrome origin | `c372485` |
| claude.ai to add-on messaging | Live on claude.ai, logged out | `ping` answered, and `oauth_redirect` reached the background's handler | `4964200` |
| "Am I the worker?" | Live | The background answers its own token check instead of messaging itself | `3207f90` |
| Native messaging | `sendNativeMessage` to both Anthropic hosts | Both answered `pong`, also when started with Firefox's arguments | `b57f22f` |
| Browser tools | Headless Firefox 160.0, the real 1.0.106 bundle driven over native messaging by a stand-in for Claude Code's host, against local pages | Every tool that doesn't need Claude's model worked: `tabs_context_mcp` (it makes a Firefox tab group), `navigate` (URL, back and forward), every `computer` action (`screenshot`, `zoom`, `left_click` by coordinate and by ref, `double_click`, `right_click`, `triple_click`, `hover`, `left_click_drag`, `type`, `key`, `scroll`, `scroll_to`, `wait`), `read_page`, `form_input` (text, select, checkbox, range), `get_page_text`, `javascript_tool` (top-level `await`, a `return` statement, thrown and syntax errors), `read_console_messages`, `read_network_requests` (methods and statuses), `gif_creator` (record, stop, export as a download), `file_upload`, `upload_image`, `resize_window`, `tabs_create_mcp`, `tabs_close_mcp`, `shortcuts_list` and `browser_batch`. `confirm`, `alert` and `prompt` from a click were answered in the page. A `confirm` the page opened while loading showed Firefox's own dialog until `fc77f0c`. Earlier, on Firefox 159: "No tab available" when the sidebar came up from Firefox's menu or after a tab switch, until `332d83b` | `332d83b`, `fc77f0c` |
| Chat | The maintainer's own Firefox | Claude answered in the sidebar | |

Not exercised against the real extension: `find`, which needs Claude's model and so a signed-in account; voice (only its DNR setup ran); sharing a GIF with claude.ai (only exporting it as a download ran); and the 1.0.106 claude.ai side panel frame (`CIC_IFRAME_*`), which needs a signed-in account and a server feature flag. Signed out, the sidebar shows the classic "Log in" panel. Driving Firefox from Claude Desktop or Claude Code beyond the stand-in host wasn't tried either. One difference from Chrome: a "Leave site?" check never blocks `navigate`, so unsaved input is lost without a warning (see [[Limitations and FAQ]] #5). The maintainer reported the extension working in their own Firefox after the October round; which tools were tried then isn't recorded. See [[Firefox Quirks]] sections G, H and K for the behaviors behind each fix.

---

## The 46-extension round, October 2026

Forty-eight popular extensions were picked from the Chrome Web Store, and 46 could be downloaded (see [below](#couldnt-be-downloaded)). Each was converted straight from its Web Store URL and loaded temporarily, over Firefox's devtools server, into a fresh headless release Firefox 159.0 on a throwaway profile. For each one the run read the background console, opened the popup, options, sidebar and new-tab pages as tabs and took screenshots, and loaded a real page with and without the add-on: a YouTube video for the YouTube extensions, theverge.com for blockers and cookie tools, and a Wikipedia article for the rest.

The fixes the round produced landed in `eeb2c63`, `a9d5aeb`, `09b12c0` and `4473416` and shipped in v0.1.0 (see [[Release History]]). After them every extension installed and stayed enabled. Before them, DeepL and DuckDuckGo Privacy Essentials didn't install at all, AdBlock and Adblock Plus reset their settings and loaded no lists, and Bitwarden, LastPass, Grammarly and Stylus opened to a spinner or a blank popup.

Keep these in mind when reading the rows:

- Popups were opened as tabs, so a popup's "active tab" was the popup itself. Errors like "Missing host permission for the tab" from a popup are artifacts of that.
- "Fewer hosts" counts the third-party hosts that loaded on the test page without the add-on and didn't load with it. For blockers that is the blocking. For cookie tools it is only consistent with consent being refused.
- The run's scripts, screenshots and logs were scratch files and weren't kept; the rows come from the round's written results.

| Extension | Version | Status | What the round saw | Needed |
|---|---|---|---|---|
| 1Password | not recorded | **Loads** | Popup shows only the logo, its normal state with no account; the welcome page renders | `clients` in the background (`4473416`); lodash's `Function("return this")` (`eeb2c63`) |
| AdBlock | 6.51.0 | **Works** | Popup and options render; 51 fewer hosts on theverge.com. Left open: 18 CSP errors from jQuery inline scripts on the options page | `data:` redirects and the static rule limit (`09b12c0`) |
| Adblock Plus | not recorded | **Works** | Popup without the reset banner; options render in their frame; 49 fewer hosts | Same as AdBlock (`09b12c0`) |
| Auto Tab Discard | not recorded | **Loads** | Popup and options render, no errors | `storage.managed.get()` returning its defaults (`4473416`) |
| Bitwarden | not recorded | **Loads** | Onboarding, then the login screen after Skip. One background error left, a message the background sends itself | Webpack chunks ahead of the worker (`4473416`) |
| ColorZilla | 4.1, from its welcome URL | **Works** | Re-run in November on Firefox 160 with the real popup over a page: the eyedropper injects into the page and a pick lands in its color history. The October errors were the popup opened as a tab, and a message sent before injection, as in Chrome | |
| Consent-O-Matic | not recorded | **Loads** | Popup and options render; 25 fewer hosts | |
| Cookie-Editor | 1.13.0 | **Works** | Re-run in November on Firefox 160 through its background messages: list, create (host-only, domain, httpOnly, secure, every sameSite value, expiry), edit and delete, with `document.cookie` matching. The "Promised response from onMessage listener went out of scope" error is the extension's own: its `optionsChanged` handler returns `true` and never answers, and Chrome closes such a channel with an error too | |
| Dark Reader | 4.9.134 | **Works** | Popup and options render; the Wikipedia page turns dark. In November, 4.9.125 was installed through the unsigned route into Nightly 162 and stayed enabled across a restart with its settings and a marker in `storage.local` kept; it also ran temporarily in ESR 153.7, Developer Edition 161 and Nightly 162 | |
| DeepL | 1.107.0 | **Loads** | Re-run in November on Firefox 160: popup, options and sidebar render and the background is clean. A first-run script and a font are missing from DeepL's own package | `chrome-extension://` pattern in `web_accessible_resources` (`a9d5aeb`) |
| DuckDuckGo Privacy Essentials | not recorded | **Works** | Popup and options render; 81 fewer hosts. Left open: 41 background errors, mostly "tried to detect trackers before rules were loaded" | Remote search-engine icon (`a9d5aeb`); IPv6 in runtime rules (`4473416`) |
| Enhancer for YouTube | 3.0.19 | **Open** | Re-run in November on Firefox 160. Its isolated content scripts start with `window.wrappedJSObject \|\| (...)`, a Firefox test, so in Firefox they do nothing and its player script never gets its preferences: no control bar, and videos stay paused because its `play()` override refuses playback until they arrive. That is the extension's own Firefox branch (its Firefox build is a different MV2 package; see [[Limitations and FAQ]]). With only that test bypassed, the control bar, loop, speed by wheel and buttons, volume booster, cinema mode, video filters and screenshot all worked on YouTube | The page couldn't read the preferences either, until CustomEvent details were cloned for the page (`d0515d8`) |
| Evernote Web Clipper | 7.44.0 | **Loads** | Re-run in November on Firefox 160. The background never started: it boots from the worker's `install` and `activate` events. With those fired, options render and the button opens Evernote's sign-in | Worker install and activate (`e88cb75`) |
| Ghostery | 10.6.12 | **Works** | Re-run in November on Firefox 160: onboarding; blocking (on bbc.com only `www.bbc.co.uk` loads besides the site); tracker stats in the badge and the popup's whotracks.me wheel; Never-Consent refused a cookie banner by itself; pause and resume add and remove the site's `allowAllRequests` rule. Pausing stored `paused: {}` and did nothing until `6639665`. Left: the popup's "Trackers blocked" count stays near 0, because Firefox reports a DNR block as `NS_ERROR_ABORT`, not `net::ERR_BLOCKED_BY_CLIENT`, and its early scriptlet injection logs "Invalid documentId" | `webtransport` in runtime rules (`4473416`); its 91,719-rule tracking list and the static rule limit (`09b12c0`); getter values in storage (`6639665`) |
| GoFullPage | 8.11 | **Works** | Re-run in November on Firefox 160: the real popup captured the page. The October errors came from the popup opened as a tab | |
| Google Dictionary | 4.2.6 | **Open** | Re-run in November on Firefox 160. Every lookup waits on templates that need mustache.js, which its worker loads with an indirect `importScripts` the converter can't hoist (the analyzer warns), so lookups answer "No definition found" without asking the API. With mustache.js added to `background.scripts` by hand, a popup lookup shows the definition: the API accepts the Chrome-origin referer (200) and refused the `moz-extension:` one (403) | Referer header (`f7b0a2b`) |
| Google Docs Offline | not recorded | **Loads** | No pages to open; background clean | `self.window = self` (`eeb2c63`); `author` object (`a9d5aeb`) |
| Google Keep | not recorded | **Loads** | No pages to open; background clean | `identity.AccountStatus` (`4473416`); `author` object (`a9d5aeb`) |
| Google Translate | 2.0.18 | **Loads** | Re-run in November on Firefox 160: the real popup renders and the background is clean; the October page errors were the popup opened as a tab | `author` object (`a9d5aeb`) |
| Grammarly | 14.1343.0 | **Loads** | Popup reads "Grammarly is active", sidebar renders. Its background now runs far enough to log 16 errors: refused `eval`, probes for other extensions, 401s while signed out. Not compared with Chrome | `storage.session.setAccessLevel`, `window.chrome` in content scripts (`4473416`) |
| I don't care about cookies | not recorded | **Loads** | Popup and options render; 48 fewer hosts | |
| LastPass | not recorded | **Loads** | Popup shows the login form. Two CSP errors from jQuery's `globalEval` left | `webRequestBlocking` (`a9d5aeb`) |
| Lighthouse | not recorded | **Loads** | Popup renders; no background | |
| Loom | 5.5.216 | **Loads** | Re-run in November on Firefox 160. About 76 "Receiving end does not exist" were its background messaging itself, because it didn't recognize itself as the worker. The popup closes itself and opens Atlassian sign-up while signed out, as in Chrome. Its permissions-check frame and fonts use `chrome-extension://` URLs built from `runtime.id`, which aren't rewritten. AMO won't sign it: it ships a text file over 5 MiB | `getManifest().background.service_worker` (`63b1c54`) |
| Momentum | not recorded | **Loads** | New tab page renders | `self.registration` (`4473416`) |
| Notion Web Clipper | not recorded | **Loads** | Popup renders | |
| OneTab | not recorded | **Loads** | Popup and options render | |
| Picture-in-Picture | not recorded | **Blocked** | On YouTube: `enterpictureinpicture` is not a valid `MediaSessionAction`. Firefox gives pages no script API to start picture-in-picture | |
| Privacy Badger | 2026.9.15.2 | **Works** | Re-run in November on Firefox 160: 10,663 seeded domains; with local learning on, five news sites taught it 70 new trackers; moving a slider to block adds a priority-40 dynamic block rule and the frame is blocked on reload; `navigator.globalPrivacyControl` is true and `doNotTrack` is "1" | `author` object (`a9d5aeb`) |
| React Developer Tools | not recorded | **Loads** | Popup renders; the devtools panel wasn't opened | |
| Redux DevTools | not recorded | **Loads** | Popup and options render | |
| Return YouTube Dislike | not recorded | **Loads** | Popup and options render; two fewer hosts on YouTube | |
| Session Buddy | not recorded | **Loads** | Background clean. The first conversion logged refused `eval`s; which fix removed them isn't recorded | |
| SponsorBlock | 6.1.6 | **Works** | Re-run in November on Firefox 160: segments, auto-skip, unskip, per-category settings, the submission UI, navigation between videos and export/import all work. The XrayWrapper error came from `json()` building its oEmbed answer in the page's realm; it's gone, and the popup's channel (ID and author) resolves | `json()` in the content script's realm (`e92b14c`) |
| Stylus | 2.4.17 | **Works** | Re-run in November on Firefox 160: a style written in the editor applies to a local page with no flash before the first paint, and inside iframes; live preview updates the page before saving; backup export downloads. Installed through the unsigned route into Nightly 162 it stays enabled across a restart. In URL-less same-origin frames its content script logs `apply_parent.Symbol.for is not a function` on every Firefox tested ([[Firefox Quirks]] J8) | Service worker messaging, `clients`, Web Lock names, runtime rule filter (`4473416`) |
| Tampermonkey | 5.5.1 | **Needs a grant** | Popup and options render; user scripts run once the `userScripts` permission is granted in about:addons. In November, GM storage and style worked, and `GM_xmlhttpRequest` to an `http://` host was upgraded to https and failed until `84661ba`; afterwards a request from the background to `http://lavaduct.test` reaches the server over http. See [[Limitations and FAQ]] | User-script events and world (`4473416`); Chrome's default page CSP (`84661ba`) |
| Todoist for Chrome | 12.21.10 | **Loads** | Re-run in November on Firefox 160: the real popup shows Todoist's login in its frame. The `postMessage` refusals happen before the frame navigates, as in Chrome | |
| uBlock Origin Lite | 2026.1110.1816 | **Works** | Re-run in November on Firefox 160: six default rulesets, 311,055 static rules available; CNN loads 35 hosts with filtering on and 71 with it off for the site; Complete mode for the site registers five content scripts and blocks three more hosts; per-site mode survives an add-on reload. Eight static `responseHeaders` rules and 26 regex rules using them are left out. Installed through the unsigned route into ESR 153.7 with 70,405 static rules, the limit pref raised, it stayed enabled across a restart | |
| Unhook | not recorded | **Loads** | Popup renders; eight fewer hosts on YouTube | |
| Video Speed Controller | not recorded | **Loads** | Popup and options render | |
| Vimium | 2.4.2 | **Works** | Re-run in November on Firefox 160: scrolling (`j`), link hints (`f`, and following one to its link), the Vomnibar (`o`, typing a URL and Enter), find (`/` then `n`) and tab commands (`t`, `yt`, `x`, `X`, `J`/`K`) all work. Before `28fdbcd` no key worked: its content scripts found no `storage.session`. One "response is undefined" error from `vimium_frontend.js` at startup, not traced | `storage.session` stand-in (`28fdbcd`) |
| Volume Master | not recorded | **Loads** | Popup renders | `runtime.getContexts` with `OFFSCREEN_DOCUMENT` (`4473416`) |
| Vue.js devtools | not recorded | **Loads** | Popup renders | |
| Wappalyzer | 6.12.8 | **Works** | Re-run in November on Firefox 160: wordpress.org (13 technologies), react.dev (12), allbirds.com (21), cloudflare.com (16), techcrunch.com (41); the badge count matches per tab, and header-based detections (Nginx, Cloudflare, HTTP/3) are there | |
| Web Developer | not recorded | **Loads** | Popup and options render | |
| WhatFont | not recorded | **Loads** | No pages to open; background clean | |

---

## The 18-extension round, November 2026

Part of the 2026-11-11 bug hunt. Eighteen Chrome Web Store extensions, picked to cover features the October round didn't (an offscreen document, a side panel, a DNR-heavy blocker, sandbox pages, ES-module workers, native messaging, identity, wasm), were converted with `--debug` and loaded temporarily over the devtools server into a fresh headless release Firefox 159.0.1 on macOS, one throwaway profile each. The run opened each add-on's popup, options, sidebar and override pages as tabs, opened the real sidebar, loaded a Wikipedia article, collected every console error naming the add-on, and read the `--debug` log back with `--logs` while Firefox ran. The same caveats as October apply: popups were opened as tabs, nothing behind a login was exercised, and no keystrokes, context-menu clicks or devtools panels were driven.

The first pass ran v0.1.1 and found seven lavaduct bugs. They were fixed on the hunt's branches and shipped in v0.1.2 (see [[Release History]]), and the affected extensions were converted and run again from the merged `main`. All 18 installed and stayed enabled both times. Rows the overnight round re-tested say so.

| Extension | Version | Status | What the round saw | Needed |
|---|---|---|---|---|
| AdGuard AdBlocker | 5.5.4.58 | **Works** | Its filtering engine first failed to start ("Cannot be started"). Re-run in November on Firefox 160: hosts that answered on four news sites, without and with AdGuard: speedtest.net 39 → 25, cnn.com 40 → 33, theverge.com 91 → 30, dailymail.co.uk 60 → 31; doubleclick, amazon-adsystem, googlesyndication, criteo and id5 are refused and the pages still load; generic element hiding applies. Its update check gets HTTP 400 because it sends the add-on's Firefox ID to AdGuard's backend. The options page's "XML Parsing Error" is its own deliberate parse of `'<'`, which Firefox logs ([[Firefox Quirks]] F23) | `extraHeaders` and `onErrorOccurred`'s spec (`2156217`, `82860d9`) |
| Angular DevTools | 1.22.1 | **Loads** | Clean; the devtools panel wasn't opened | |
| Awesome Screen Recorder | 4.4.44 | **Loads** | 15 page errors from a protocol-relative font URL in its own SVG, which fails in Chrome too | |
| Dashlane | 6.2646.1 | **Loads** | The background's `ApplicationRequestError` is its analytics calling a command (`getCommonAppSetting`) its own bundle doesn't have, traced in the overnight round. The popup shows Log in. Its vault posted files to `navigator.serviceWorker.controller` and threw while that was null | Worker as `controller` (`197b19b`) |
| Honey | 19.8.0 | **Loads** | Clean apart from page errors the debug log used to file under its content script | Debug log (`9c9dcdf`) |
| Immersive Translate | 1.34.4 | **Works** | Every context menu was refused: its Firefox branch, picked by user-agent sniffing, passes MV2's `browser_action` context to an MV3 add-on. Re-run in the overnight round: a German Wikipedia article translated bilingually through its `toggleTranslatePage` command (168 blocks, 243 after scrolling), the page menu's "Translate to English" shows, and side panel, popup and options render; same-origin frames translate too. `Promise resolved after context unloaded` is Firefox's own message when a frame unloads. Each new tab logs four frame-bridge timeouts from the web iframe in Firefox's own new tab page ([[Firefox Quirks]] J10) | Menu context (`8dc99c2`), Chrome origin on its own requests (`a2ec0f7`), `json()` realm (`e92b14c`) |
| JSON Formatter | 0.10.2 | **Loads** | Clean | |
| KeePassXC-Browser | 1.10.4.1 | **Needs a grant** | Can't reach its native app, which wasn't installed (see [[Limitations and FAQ]]) | |
| LanguageTool | 11.5.0 | **Loads** | ES-module worker runs; one missing i18n key is the extension's own | |
| Monica | 9.0.24 | **Loads** | Slow signed-out startup: its content script answers the popup only after its own startup finishes, with 403s while signed out. Opened then, the popup closes itself and Monica's sidebar opens in the page at its sign-in screen; opened earlier, the popup asks to refresh the page. It builds `chrome-extension://${runtime.id}/…` image URLs, which the analyzer warns about | |
| Phantom | 26.38.1 | **Loads** | Popup and sidebar redirect to onboarding without a wallet | |
| Proton Pass | 1.43.0 | **Loads** | Sign-in screen renders | |
| Read Aloud | 2.28.1 | **Blocked** | `chrome.tts` doesn't exist in Firefox | |
| Save to Google Drive | 3.0.9 | **Open** | Its options page's `js/rpc.js.compiled` was refused by Firefox; after the fix it runs. `chrome.printerProvider` doesn't exist in Firefox | Script file names (`7bc4f18`) |
| Sider | 5.35.7 | **Loads** | `eval` probes refused by the MV3 CSP, as in Chrome; the sidebar renders. Installed through the unsigned route into ESR 153.7 in the overnight round, its pages lost the manifest CSP over a leftover `http://localhost:8097/` source and `WebAssembly.compile()` was blocked; after `3a32c9e` the same install keeps `script-src 'self' 'wasm-unsafe-eval'` and compiles wasm. It also went through the unsigned route into Developer Edition 161 and stayed across a restart | Localhost CSP source removed (`3a32c9e`) |
| Speechify | 14.14.0 | **Loads** | Its offscreen document was never created, and about 2,000 "Receiving end does not exist" rejections filled the debug log. After the fixes the document is created; what remains is Chrome-only APIs (`chrome.system`, `navigator.userAgentData`) | `ContextType.OFFSCREEN_DOCUMENT` (`13ab7b0`), `permissions.contains` (`d809d50`), JSON messages (`39a4079`) |
| Toggl Track | 4.11.26 | **Loads** | `notifications.onButtonClicked` isn't implemented in Firefox | |
| Zotero Connector | 5.0.217 | **Works** | Translator `eval` was refused in its sandbox page, and the page's polyfill threw `chrome is not defined`; after the fixes the sandbox page runs clean. In the overnight round, Embedded Metadata was detected on a page with `citation_*` tags (journalArticle). Without the desktop app a save shows Zotero's own "Is Zotero Running?" prompt offering the online library (account needed, not tested) | Sandbox CSP (`4ab5141`), `chrome` in sandbox pages (`07b88a6`) |

---

## The overnight round, November 2026

The second half of the 2026-11-11 hunt ran overnight in parallel slices, each converting with `--debug` at lavaduct v0.1.2 plus its own fixes, and loading the add-on temporarily over the devtools server into headless release Firefox 160.0 on macOS, one throwaway profile per run, unless the row names another Firefox or route. Beyond the pages-as-tabs pass of the earlier rounds, the runs clicked the toolbar button through Firefox's own action code, so popups opened in their panel with the real active tab, right-clicked pages, selections and links and clicked the add-on's menu items, dispatched each keyboard command, typed omnibox keywords, and drove some extensions through their main job on real or local pages. The fixes are listed under Unreleased in [[Release History]]. Rows of extensions the earlier rounds had already run were updated in place above; this table has the rest. A fix in the last column was re-run against the extension unless the row says otherwise.

The manifest fuzz of the same night put 664 manifests through the conversion and into Firefox 160, ESR 153.7 and Nightly 162: the 52 Web Store packages in the corpus and the hunt's CRX cache (50 converted; two cached downloads were empty), and 612 Chrome-valid and invalid variations of every key in Chrome's manifest docs. The static rulesets of uBlock Origin Lite, AdBlock, Adblock Plus, AdGuard, Privacy Badger, Requestly and Immersive Translate were each enabled in turn, and Firefox accepted every rule lavaduct kept. Three inputs Chrome accepts were refused or mishandled by Firefox and are fixed ([[Firefox Quirks]] B13, B14, B15); every other refusal was of a manifest Chrome refuses too.

| Extension | Version | Status | What the round saw | Needed |
|---|---|---|---|---|
| Augmented Steam | 5.0.0 | **Works** | Store app pages get IsThereAnyDeal price history and lowest price, regional prices, HowLongToBeat, player counts and the extra links; community profiles get their link list, and badge pages their sort and view menus. Changing the currency to EUR shows converted prices after a reload. Wishlists weren't checked: the ones tried were private | |
| axe DevTools | 4.140.0 | **Loads** | Popup renders; the devtools panel wasn't opened | |
| Browsec | 4.1.1 | **Loads** | Popup renders. Its servers' checks were blocked by a CSP source Firefox drops, until `0ef0348`. Its Chrome build sets a PAC script through `proxy.settings`, which the shim now emulates; the popup asks to accept its Terms of Service before connecting, which the run didn't do. A PAC script in Browsec's own shape, set from its background, sent a page through a local proxy, honoured its `DIRECT` rules, failed over from an unreachable HTTPS proxy, and kept routing after the event page was stopped | CSP wildcard port (`0ef0348`), `proxy.settings` (`d41cded`) |
| Capital One Shopping | 0.1.1402 | **Loads** | The module background stopped at `self.localStorage = …`, then at a `self.window = self` in a module it imports; it runs after both fixes | Assignable storage globals (`78b1480`), window alias in imports (`5a74ca5`) |
| Checker Plus for Gmail | 36.6 | **Open** | Popup, options and sidebar render. Its user-agent-sniffed Firefox branch expects a script its Chrome manifest only loads in the offscreen document (`myOffscreenListener is not defined`); see [[Limitations and FAQ]] | |
| Chrome extension source viewer | 1.7.0 | **Loads** | `chrome.declarativeContent` was undefined in its `onInstalled` handler, so its button stayed enabled everywhere. With the emulation the button is enabled on a Web Store detail page and disabled on example.com, as in Chrome | `declarativeContent` (`e3ea558`) |
| Chrome Remote Desktop | 2.1 | **Needs a grant** | Background clean; its native host wasn't installed | |
| Clockify | 2.13.0 | **Open** | Popup renders and its shortcut was dispatched; 49 "Receiving end does not exist", not traced | |
| ColorPick Eyedropper | 0.0.3.3 | **Loads** | Popup and options render | |
| Enpass | not recorded | **Needs a grant** | Needs the Enpass desktop app | |
| Extension Source Downloader | 0.1.5 | **Loads** | Popup renders | |
| FireShot | 2.1.4.18 | **Loads** | Popup and options render; no capture taken | |
| floccus | 5.13.0 | **Works** | A WebDAV profile against a local server: the first sync uploads the folder as XBEL, and a remote rename and add and a local edit merge both ways | |
| HARPA AI | 17.0.0 | **Loads** | Sidebar renders. Its rule removing `X-Frame-Options` from its harpa.ai login frame was refused over its own ID until `fadaefb`; now it's accepted, and the context-menu items in its submenu run. `navigator.userAgentData` is Chrome-only | DNR rule naming its own ID (`fadaefb`) |
| Helperbird | not recorded | **Loads** | Popup, options and sidebar render | |
| Hola VPN | 1.261.958 | **Open** | The background told itself apart by `location.pathname` being its worker script, then loaded its pages' webpack chunks, which share the worker's chunk global, and ran UI code. After both fixes the background runs and the popup shows its home screen (location picker, Connect). Left: `be_set_pac_err` from its proxy settings, not re-run since the `proxy.settings` emulation, and a `tabs.sendMessage(-1, …)` that throws in Chrome too | Background checks in hoisted files (`b945d78`), worker-only chunks (`805c18f`) |
| Hypothesis | 1.1769.0.0 | **Works** on web pages; PDFs blocked | The badge shows annotation counts (132 on web.hypothes.is), the action injects the sidebar, and 30 highlights anchor. A later sweep of `main` found the sidebar no longer injecting on any page: once `839aea3` gave its injected `boot.js` a `window.chrome`, it built a selector from `runtime.id` that Firefox's add-on ID breaks ([[Firefox Quirks]] D9). With `aaea09f` the sidebar injects again on Firefox 160. A PDF opens in Firefox's own viewer, where no add-on may inject ("Missing host permission for the tab"); see [[Limitations and FAQ]] | Own-ID selectors (`aaea09f`) |
| Infinity New Tab | 11.0.43 | **Loads** | New tab and popup render | |
| JSON Viewer | 1.0.3 | **Loads** | Options render, clean | |
| Keepa | 5.76 | **Works** | On an Amazon product page the "Keepa" button opens the price-history box, the chart renders, and its range buttons redraw it. The box doesn't open by itself, and an empty tab opens on install: its Firefox branch waits for consent on a page only its AMO build ships ([[Limitations and FAQ]]). Its options page is one line of text, in Chrome too | |
| Language Reactor | 6.0.1 | **Works** | On a TED talk on YouTube: subtitles in the player and the side list, a clicked word opens the dictionary, `d`/`a` step between subtitles, and auto-pause stops at the end of the sentence. Its sidebar is empty, as in Chrome: 6.0.1 never loads the file that fills it. The background's "Could not establish connection" is its own uncaught `tabs.sendMessage` to a tab with no listener, which Chrome reports the same way | |
| Lightshot | 7.0.1 | **Loads** | `notifications.onButtonClicked` isn't implemented in Firefox | |
| Mate Translate | 11.2.0 | **Loads** | Popup and options render; inline-handler CSP errors, as in Chrome | |
| Merlin | 8.4.2 | **Loads** | The toolbar button and its shortcut open the sidebar | |
| MetaMask | 13.38.2 | **Loads** | Onboarding up to "Create a new wallet"; on example.com `window.ethereum` answers `eth_chainId` (0x1) and `eth_accounts` ([]). Before the fixes the background never booted (it starts from its worker's `install` event and reads `self.serviceWorker.state` through an alias), a `--debug` build's content script threw on every warning, and Alt+Shift+M fired `onCommand` instead of opening the popup. The side panel stays on its spinner: its user-agent-sniffed Firefox path doesn't treat the side panel's port as UI ([[Limitations and FAQ]]) | Worker lifecycle (`e88cb75`), worker state (`e19fe9c`), debug console tee (`c805fe6`), reserved commands (`850e636`) |
| NordPass | 7.12.15 | **Loads** | The toolbar button opens its consent page | |
| Octotree | 9.3.2 | **Loads** | Clean; GitHub not visited | |
| Poper Blocker | 8.12.2 | **Loads** | Popup renders; two static rules with partial IPs dropped | |
| Postman Interceptor | 3.2.1 | **Needs a grant** | Popup renders; it looks for the Postman app on localhost and natively, absent | |
| Rabby Wallet | 0.94.15 | **Blocked** | Onboarding renders. Its content-script hardening can't freeze `Crypto` in Firefox, so the injected provider never gets answers ([[Limitations and FAQ]]). Its security-engine rules weren't stored until `b058e85` | Storage values (`b058e85`) |
| Raindrop.io | 6.8.2 | **Works** | The context menu's save opens the popup at its add-bookmark page, shortcuts and the side panel command work, and omnibox `rd` opens its search; stops at login | |
| Rakuten | 26.21.0 | **Loads** | The toolbar button opens sign-up; clean | |
| Refined GitHub | 26.11.6 | **Works** | Signed out: features re-apply after every in-page navigation without duplicates, an options toggle survives a reload, and a granted Enterprise origin gets its content script. Token features need a sign-in | |
| Requestly | 26.6.10 | **Works** | A redirect rule and a request-header rule, saved in the web app's record format, became DNR rules and applied (example.com redirected; httpbin showed the header). Rules weren't created through app.requestly.io | |
| Stands AdBlocker | 2.1.75 | **Loads** | Popup renders; `declarativeNetRequest.getMatchedRules` is missing in Firefox | |
| Surfingkeys | 1.19.3 | **Works** | Hints, omnibar, help, tab commands, find, visual-mode copy and the vim editor all work, and remapped keys survive a reload. With `userScripts` granted, advanced-mode snippets register, load the add-on's `api.js` and run in pages, and a key a snippet maps (`api.mapkey`) fires. One "uncaught exception: Object { message }" remains, before and after the fixes, not traced. Its PDF viewer is Chrome-only by its own check, so Firefox's viewer is used | Promise-only callbacks (`45d8ff5`), user-script import base (`6b80f0b`), CustomEvent detail copy (`d0515d8`) |
| Tab Session Manager | 7.4.0 | **Works** | A saved window of five tabs restores into a new window with all five, and a session survives a restart on the same profile. Restores opened empty windows until `37529a8`: its Firefox branch passed `cookieStoreId: "firefox-default"` to `tabs.create`, which Firefox refuses without `cookies` | Default cookie store (`37529a8`) |
| Tabliss | 2.6.0 | **Loads** | New tab renders | |
| Tactiq | 3.1.7495 | **Loads** | Popup and options render. Its `onInstalled` stopped at an unguarded `declarativeContent` call, which the emulation now answers; its action is enabled everywhere, as in Chrome, because it adds a rule with an empty matcher | `declarativeContent` (`e3ea558`) |
| Tampermonkey BETA | 5.5.6237 | **Loads** | Popup and options render; `userScripts` wasn't granted in the run | |
| Toby | 2.0.0.16 | **Loads** | Popup, sidebar and new tab render; omnibox `to/` works | |
| Total Adblock | not recorded (CRX of 2026-11-11) | **Loads** | Its engines refused to start ("called from a non-background context"), then its Redux store took the page path in the background ("store has not been created"), then every rule in an `updateDynamicRules` call was lost over a `${chrome.runtime.id}*` domain. After the fixes its popup shows "Ad Blocking is ON". Its Firefox branch also reads `contentSettings`, which Firefox doesn't have | Background checks (`b945d78`, `5474479`), non-host DNR domains (`50da451`) |
| TWP – Translate Web Pages (MV2, unpacked) | 10.1.1 | **Loads** | Options render; the corpus copy lacks two scripts its pages load | |
| uBlock Origin (MV2) | 1.71.0 | **Works** | The dashboard loads 670,912 network filters; theverge.com dropped from 96 to 22 hosts. Its signed `.xpi` from AMO, as input, installs through the unsigned route into Nightly and is active; before `8ded232` its stale `META-INF` marked the signature broken | Signature files left out (`8ded232`) |
| Urban VPN Proxy | 5.12.6 | **Open** | The popup says "Registration error": its backend kept answering 429 "Too many requests!" to its anonymous registration, so connecting wasn't tried. Its Chrome build uses `proxy.settings`, which the shim now emulates | `proxy.settings` (`d41cded`), not re-run |
| Video DownloadHelper | 10.7.1.2 | **Loads** | Sidebar and popup render; shortcuts dispatched | |
| Violentmonkey | 2.50.0 | **Needs a grant** | With `userScripts` granted, `.user.js` install, GM storage, `GM_addStyle`, menu commands and `unsafeWindow` work and survive a restart. Its background stopped at a listener filter passed as `false` until `6cb88a9`. `GM_xmlhttpRequest` never answers ([[Limitations and FAQ]]) | Falsy listener filter (`6cb88a9`) |
| Web Scraper | 1.111.13 | **Works** | Its Firefox branch read `chrome.browserAction`, which an MV3 add-on doesn't have, so the toolbar button did nothing; now it opens the sidebar. Devtools panel, sitemap import, data preview, a paginated scrape (21 rows) and CSV export work, and the webscraper.io page bridge answers `ping` | `browserAction` alias (`c87e1db`) |
| Windscribe | not recorded | **Open** | Popup renders. Connecting sets a Chrome-shaped PAC config, which the shim now emulates; not re-run since | `proxy.settings` (`d41cded`), not re-run |
| Wordtune | 9.20.0 | **Loads** | Popup and sidebar render | |
| Workona | 3.1.35 | **Works** | Its shortcuts open its switcher, search and new-workspace views | |
| ZeroOmega | 3.5.2 | **Needs a grant** | Uses Firefox's own proxy API and asks for "Run in Private Windows" | |
| Zoom | 1.9.17 | **Loads** | Popup and options render | |
| Zoom Scheduler | 1.9.13 | **Loads** | Popup and options render; needs a login | |

Eleven extensions picked for this round couldn't be downloaded; they are listed [below](#couldnt-be-downloaded).

---

## Analyzed or unpacked, not run

The maintainer keeps a local corpus of Chrome extension archives, shared with the Safari engine. It isn't in the repository: the README and `docs/design.md` say the large corpus stays local, and `.gitignore` excludes a `test extensions/` folder.

- `--analyze --json` on the corpus copies of Dark Reader, MetaMask and Tampermonkey, and on `dark reader.crx`, found each convertible with nothing blocking. MetaMask has since run in Firefox ([the overnight round](#the-overnight-round-november-2026)).
- 26 corpus archives were extracted and repacked while the zip reader and writer were written (`bf53fd0`), and the output checked with `unzip -t`.
- `test/input-extract.test.js` extracts `dark reader.crx` and `Lighthouse.zip` from the corpus when it's present, and checks the CRX's public key reaches the manifest. The path is hardcoded to the maintainer's machine, so the test skips everywhere else.

---

## Couldn't be downloaded

Two of the 48 extensions picked for the October round, two picked for the 18-extension round and eleven picked overnight never arrived from the Web Store:

| Extension | Web Store ID | What happened |
|---|---|---|
| JSON Viewer | `gbmdgpbipfallnflgajpaliibnhdgobh` | The CRX download endpoint answered 204 with no package. lavaduct reports this as the store declining the extension, which happens for delisted, region-blocked or policy-gated extensions |
| MetaMask | `nkbihfbeogaebaoehlefnkodbbgdhbmn` | `clients2.google.com/service/update2/crx` answered 404 |
| Perplexity, Pocket | not recorded | The store answered 204 with no package, November round |
| ModHeader, EditThisCookie, Web Vitals, Nimbus, ZenMate, SmartUp Gestures | not recorded | The store answered 204, overnight round |
| Read&Write, Keeper | not recorded | Larger than the 100 MB download cap, overnight round; download the `.crx` yourself and pass the file |
| QuillBot, Screencastify, MaxAI | not recorded | Google's CDN reset the connection, overnight round |

See [[Input Handling]] for how downloads work.

---

## What hasn't been tested

Nearly every run above used release Firefox on macOS and loaded the add-on temporarily. In the overnight round, Nightly 162, Developer Edition 161 and ESR 153.7 ran real extensions headless, both temporarily and through the unsigned route (Dark Reader, Stylus, Claude, Sider, uBlock Origin Lite and a signed uBlock Origin `.xpi`), and the unsigned installs survived a restart with their settings. Beta 161 only ran a small probe add-on. Nothing has been signed by AMO, the prompt routes haven't been run against a visible Firefox that takes the `.xpi` over a forwarded command line, and no extension has run on Windows or Linux, where CI runs only fixtures (see [[Testing and Debugging]]).

Apart from Claude in Chrome, nothing behind a login was exercised either: 1Password, Bitwarden and LastPass stopped at their sign-in screens, and Grammarly ran signed out.

---

## Adding a result

Record a result once you can say what you did and what happened, the way the rows above do. Note the extension's version, the Firefox version and channel, the OS, the install route and the lavaduct version.

For a failure, open an issue at [magicelk235/Lavaduct](https://github.com/magicelk235/Lavaduct/issues) with the `CONVERSION_REPORT.md` from the output folder, and the `--logs` output of a `--debug` build if you can get it. [[Testing and Debugging]] explains how.

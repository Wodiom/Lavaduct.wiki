# Tested Extensions

Which real Chrome extensions have been converted with lavaduct and run in Firefox, and what was checked. A row gets a status only from something that ran in Firefox; a clean `--analyze` or a successful build doesn't count.

None of this is a promise. A new version of the extension, or of Firefox, can change any row. When something fails because Firefox can't do it at all, the row points at [[Limitations and FAQ]] instead of explaining it again.

---

## Contents

- [How to read a status](#how-to-read-a-status)
- [Claude in Chrome](#claude-in-chrome)
- [The 46-extension round, October 2026](#the-46-extension-round-october-2026)
- [The 18-extension round, November 2026](#the-18-extension-round-november-2026)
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

Version 1.0.102 (Web Store ID `fcoeoabgfenejglbffodgkkbkcdhcgfn`), converted from the Web Store, on macOS with release Firefox 158.0.1 and then 159.0. One frame reproduction ran in a headless Firefox 153. Status: **Works**, with the gaps listed below the table.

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
| Browser tools | Headless Firefox 159, the real bundle, a local stand-in for claude.ai's frame | "No tab available" when the sidebar came up from Firefox's menu or after a tab switch; afterwards the tab-context, navigate, screenshot and click tools worked | `332d83b` |
| Chat | The maintainer's own Firefox | Claude answered in the sidebar | |

Not exercised against the real extension: voice (only its DNR setup ran), sharing a GIF, the dialog, console and network tools (a fixture covers those in `test/firefox-debugger.test.js`), and driving Firefox from Claude Desktop or Claude Code beyond the `pong`. The maintainer later reported the extension working in their own Firefox; which tools were tried then isn't recorded. See [[Firefox Quirks]] sections G, H and K for the behaviors behind each fix.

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
| ColorZilla | 4.1, from its welcome URL | **Open** | Popup and options render; six background errors (host permission, "Receiving end does not exist"), probably from the popup-as-tab setup, not traced | |
| Consent-O-Matic | not recorded | **Loads** | Popup and options render; 25 fewer hosts | |
| Cookie-Editor | 1.13.0 | **Open** | Popup, options and sidebar render; the popup logs "Promised response from onMessage listener went out of scope", not traced | |
| Dark Reader | 4.9.134 | **Works** | Popup and options render; the Wikipedia page turns dark | |
| DeepL | not recorded | **Open** | Installs, and popup, options and sidebar render. Eight background errors and one page error (missing context-menu items, its analytics, a sidebar font) not traced | `chrome-extension://` pattern in `web_accessible_resources` (`a9d5aeb`) |
| DuckDuckGo Privacy Essentials | not recorded | **Works** | Popup and options render; 81 fewer hosts. Left open: 41 background errors, mostly "tried to detect trackers before rules were loaded" | Remote search-engine icon (`a9d5aeb`); IPv6 in runtime rules (`4473416`) |
| Enhancer for YouTube | not recorded | **Loads** | Options render; two fewer hosts on YouTube | |
| Evernote Web Clipper | not recorded | **Open** | No errors, but the options page shows only its title | |
| Ghostery | not recorded | **Works** | Popup and options render; 83 fewer hosts | `webtransport` in runtime rules (`4473416`); its 91,719-rule tracking list and the static rule limit (`09b12c0`) |
| GoFullPage | not recorded | **Open** | Popup and options render; five popup messaging errors, not traced | |
| Google Dictionary | not recorded | **Open** | Popup and options render; three background errors, one from Google Analytics, not traced | |
| Google Docs Offline | not recorded | **Loads** | No pages to open; background clean | `self.window = self` (`eeb2c63`); `author` object (`a9d5aeb`) |
| Google Keep | not recorded | **Loads** | No pages to open; background clean | `identity.AccountStatus` (`4473416`); `author` object (`a9d5aeb`) |
| Google Translate | not recorded | **Open** | Popup and options render; one background and two page errors left, the page ones from the popup-as-tab setup | `author` object (`a9d5aeb`) |
| Grammarly | 14.1343.0 | **Loads** | Popup reads "Grammarly is active", sidebar renders. Its background now runs far enough to log 16 errors: refused `eval`, probes for other extensions, 401s while signed out. Not compared with Chrome | `storage.session.setAccessLevel`, `window.chrome` in content scripts (`4473416`) |
| I don't care about cookies | not recorded | **Loads** | Popup and options render; 48 fewer hosts | |
| LastPass | not recorded | **Loads** | Popup shows the login form. Two CSP errors from jQuery's `globalEval` left | `webRequestBlocking` (`a9d5aeb`) |
| Lighthouse | not recorded | **Loads** | Popup renders; no background | |
| Loom | not recorded | **Open** | 23 background errors, mostly "Receiving end does not exist"; the run couldn't open the popup | |
| Momentum | not recorded | **Loads** | New tab page renders | `self.registration` (`4473416`) |
| Notion Web Clipper | not recorded | **Loads** | Popup renders | |
| OneTab | not recorded | **Loads** | Popup and options render | |
| Picture-in-Picture | not recorded | **Blocked** | On YouTube: `enterpictureinpicture` is not a valid `MediaSessionAction`. Firefox gives pages no script API to start picture-in-picture | |
| Privacy Badger | not recorded | **Works** | Popup and options render; 70 fewer hosts | `author` object (`a9d5aeb`) |
| React Developer Tools | not recorded | **Loads** | Popup renders; the devtools panel wasn't opened | |
| Redux DevTools | not recorded | **Loads** | Popup and options render | |
| Return YouTube Dislike | not recorded | **Loads** | Popup and options render; two fewer hosts on YouTube | |
| Session Buddy | not recorded | **Loads** | Background clean. The first conversion logged refused `eval`s; which fix removed them isn't recorded | |
| SponsorBlock | 6.1.6 | **Open** | Popup and options render. On YouTube the content script logs "Not allowed to define cross-origin object as property on [Object] or [Array] XrayWrapper"; it happened with the pre-fix build too, not traced | |
| Stylus | not recorded | **Loads** | Popup renders; its sidebar page is blank without an `?id=`, as in Chrome | Service worker messaging, `clients`, Web Lock names, runtime rule filter (`4473416`) |
| Tampermonkey | 5.5.1 | **Needs a grant** | Popup and options render; user scripts run once the `userScripts` permission is granted in about:addons. See [[Limitations and FAQ]] | User-script events and world (`4473416`) |
| Todoist for Chrome | not recorded | **Open** | Options render; the popup comes up empty, with a `postMessage` to `https://app.todoist.com` refused for its origin, not traced | |
| uBlock Origin Lite | not recorded | **Works** | Options render; 84 fewer hosts | |
| Unhook | not recorded | **Loads** | Popup renders; eight fewer hosts on YouTube | |
| Video Speed Controller | not recorded | **Loads** | Popup and options render | |
| Vimium | not recorded | **Loads** | Popup and options render; no keystrokes were sent | |
| Volume Master | not recorded | **Loads** | Popup renders | `runtime.getContexts` with `OFFSCREEN_DOCUMENT` (`4473416`) |
| Vue.js devtools | not recorded | **Loads** | Popup renders | |
| Wappalyzer | not recorded | **Loads** | Popup and options render | |
| Web Developer | not recorded | **Loads** | Popup and options render | |
| WhatFont | not recorded | **Loads** | No pages to open; background clean | |

---

## The 18-extension round, November 2026

Part of the 2026-11-11 bug hunt. Eighteen Chrome Web Store extensions, picked to cover features the October round didn't (an offscreen document, a side panel, a DNR-heavy blocker, sandbox pages, ES-module workers, native messaging, identity, wasm), were converted with `--debug` and loaded temporarily over the devtools server into a fresh headless release Firefox 159.0.1 on macOS, one throwaway profile each. The run opened each add-on's popup, options, sidebar and override pages as tabs, opened the real sidebar, loaded a Wikipedia article, collected every console error naming the add-on, and read the `--debug` log back with `--logs` while Firefox ran. The same caveats as October apply: popups were opened as tabs, nothing behind a login was exercised, and no keystrokes, context-menu clicks or devtools panels were driven.

The first pass ran v0.1.1 and found seven lavaduct bugs. They were fixed on the hunt's branches (see [[Release History]], Unreleased), and the affected extensions were converted and run again from the merged `main`. All 18 installed and stayed enabled both times.

| Extension | Version | Status | What the round saw | Needed |
|---|---|---|---|---|
| AdGuard AdBlocker | 5.5.4.57 | **Loads** | Its filtering engine first failed to start ("Cannot be started"); after the fixes it starts, and only its update check's HTTP 400 and an XML warning on the options page remain | `extraHeaders` and `onErrorOccurred`'s spec (`2156217`, `82860d9`) |
| Angular DevTools | 1.22.1 | **Loads** | Clean; the devtools panel wasn't opened | |
| Awesome Screen Recorder | 4.4.44 | **Loads** | 15 page errors from a protocol-relative font URL in its own SVG, which fails in Chrome too | |
| Dashlane | 6.2646.1 | **Open** | Background `ApplicationRequestError: a is not a function` in its legacy framework, before and after the fixes; not traced | |
| Honey | 19.8.0 | **Loads** | Clean apart from page errors the debug log used to file under its content script | Debug log (`9c9dcdf`) |
| Immersive Translate | 1.34.4 | **Open** | Every context menu refused: its Firefox branch, picked by user-agent sniffing, passes MV2's `browser_action` context to an MV3 add-on. Not changed | |
| JSON Formatter | 0.10.2 | **Loads** | Clean | |
| KeePassXC-Browser | 1.10.4.1 | **Needs a grant** | Can't reach its native app, which wasn't installed (see [[Limitations and FAQ]]) | |
| LanguageTool | 11.5.0 | **Loads** | ES-module worker runs; one missing i18n key is the extension's own | |
| Monica | 9.0.24 | **Open** | Mostly 403s while signed out; it builds `chrome-extension://${runtime.id}/…` image URLs, which the analyzer warns about | |
| Phantom | 26.38.1 | **Loads** | Popup and sidebar redirect to onboarding without a wallet | |
| Proton Pass | 1.43.0 | **Loads** | Sign-in screen renders | |
| Read Aloud | 2.28.1 | **Blocked** | `chrome.tts` doesn't exist in Firefox | |
| Save to Google Drive | 3.0.9 | **Open** | Its options page's `js/rpc.js.compiled` was refused by Firefox; after the fix it runs. `chrome.printerProvider` doesn't exist in Firefox | Script file names (`7bc4f18`) |
| Sider | 5.35.7 | **Loads** | `eval` probes refused by the MV3 CSP, as in Chrome; the sidebar renders | |
| Speechify | 14.14.0 | **Loads** | Its offscreen document was never created, and about 2,000 "Receiving end does not exist" rejections filled the debug log. After the fixes the document is created; what remains is Chrome-only APIs (`chrome.system`, `navigator.userAgentData`) | `ContextType.OFFSCREEN_DOCUMENT` (`13ab7b0`), `permissions.contains` (`d809d50`), JSON messages (`39a4079`) |
| Toggl Track | 4.11.26 | **Loads** | `notifications.onButtonClicked` isn't implemented in Firefox | |
| Zotero Connector | 5.0.217 | **Loads** | Translator `eval` was refused in its sandbox page, and the page's polyfill threw `chrome is not defined`; after the fixes the sandbox page runs clean | Sandbox CSP (`4ab5141`), `chrome` in sandbox pages (`07b88a6`) |

---

## Analyzed or unpacked, not run

The maintainer keeps a local corpus of Chrome extension archives, shared with the Safari engine. It isn't in the repository: the README and `docs/design.md` say the large corpus stays local, and `.gitignore` excludes a `test extensions/` folder.

- `--analyze --json` on the corpus copies of Dark Reader, MetaMask and Tampermonkey, and on `dark reader.crx`, found each convertible with nothing blocking. MetaMask has never run in Firefox (see the next section).
- 26 corpus archives were extracted and repacked while the zip reader and writer were written (`bf53fd0`), and the output checked with `unzip -t`.
- `test/input-extract.test.js` extracts `dark reader.crx` and `Lighthouse.zip` from the corpus when it's present, and checks the CRX's public key reaches the manifest. The path is hardcoded to the maintainer's machine, so the test skips everywhere else.

---

## Couldn't be downloaded

Two of the 48 extensions picked for the October round, and two picked in November, never arrived from the Web Store:

| Extension | Web Store ID | What happened |
|---|---|---|
| JSON Viewer | `gbmdgpbipfallnflgajpaliibnhdgobh` | The CRX download endpoint answered 204 with no package. lavaduct reports this as the store declining the extension, which happens for delisted, region-blocked or policy-gated extensions |
| MetaMask | `nkbihfbeogaebaoehlefnkodbbgdhbmn` | `clients2.google.com/service/update2/crx` answered 404 |
| Perplexity, Pocket | not recorded | The store answered 204 with no package, November round |

See [[Input Handling]] for how downloads work.

---

## What hasn't been tested

Every run above used release Firefox on macOS, except one Claude in Chrome frame reproduction in a Firefox 153 whose channel wasn't recorded, and every one loaded the add-on temporarily. No real extension is known to have run in Nightly, Developer Edition or ESR, and none has run on Windows or Linux, where CI runs only fixtures (see [[Testing and Debugging]]). None has gone through the unsigned route or been signed by AMO.

Apart from Claude in Chrome, nothing behind a login was exercised either: 1Password, Bitwarden and LastPass stopped at their sign-in screens, and Grammarly ran signed out.

---

## Adding a result

Record a result once you can say what you did and what happened, the way the rows above do. Note the extension's version, the Firefox version and channel, the OS, the install route and the lavaduct version.

For a failure, open an issue at [magicelk235/Lavaduct](https://github.com/magicelk235/Lavaduct/issues) with the `CONVERSION_REPORT.md` from the output folder, and the `--logs` output of a `--debug` build if you can get it. [[Testing and Debugging]] explains how.

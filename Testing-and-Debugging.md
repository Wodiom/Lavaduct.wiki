# Testing and Debugging

How the test suite is laid out, which tests need a real Firefox and how they get out of the way when there isn't one, what CI runs, and how to debug a converted add-on once it's loaded in Firefox.

Unlike viaduct-cli's, lavaduct's suite is committed: every file under `test/` is tracked in git, and a fresh clone runs all of it.

---

## Contents

- [Running the tests](#running-the-tests)
- [What the suite covers](#what-the-suite-covers)
- [The helpers](#the-helpers)
- [Tests that need a real Firefox](#tests-that-need-a-real-firefox)
- [CI](#ci)
- [Writing a test](#writing-a-test)
- [Debugging a converted add-on](#debugging-a-converted-add-on)

---

## Running the tests

```bash
npm test            # build, then run every test file under node:test
npm run typecheck   # tsc --noEmit, types only
```

`npm test` is `npm run build && node --test "test/*.test.js"`.

The build has to come first, because every test imports from `dist/`, not `src/`. Running `node --test` after editing `src/` without building tests the old code. `scripts/build.mjs` deletes `dist/`, runs `tsc`, then copies `src/runtime/` and `src/templates/` (the plain-JS shim, debugger emulation and bridge templates) next to the compiled output.

The glob is quoted on purpose: `node --test` expands `test/*.test.js` itself instead of leaving it to the shell, so the same script works in Windows shells, which don't expand globs.

The runner is Node's built-in `node:test` with `node:assert/strict`; there's no other test dependency. Node 22.13 or newer is required, as for the CLI: the `--logs` tests need `node:sqlite` and the BiDi tests need the global `WebSocket`.

To run part of the suite, build once and point `node --test` at a file or a name pattern:

```bash
npm run build
node --test test/shim-sidepanel.test.js
node --test --test-name-pattern "sidebar" "test/*.test.js"
```

At v0.1.0 the suite had 54 test files and 342 tests as `node --test` counts them (a few tests are generated in loops). After the November 2026 hunt, main had 195 test files and 683 `test(` calls, counted with grep as the table below counts them; after the round of 2026-11-14 it has 225 and 759.

---

## What the suite covers

| Area | Files | How they run |
|---|---|---|
| Manifest and DNR | `manifest-transform` (19), `manifest-analysis` (12), `manifest-compat-table` (5), `manifest-version` (6), `manifest-port-wildcard` (5), `manifest-sandbox-default-csp` (5), `manifest-url-overrides-unsupported` (4), `manifest-optional-dnr-permission` (3), `manifest-search-provider-http` (3), `manifest-war-chrome-extension-ids` (3), `manifest-war-dynamic-url-only` (3), `manifest-empty-exclude-matches` (2), `dnr-firefox-rules` (12), `dnr-empty-rule-resources` (2), `dnr-uppercase-domains` (2), `compat-offscreen-get-contexts` (3), `compat-version-compare-prerelease` (2), `analyze-scan` (8), `report-summary` (6), `report-missing-version` (1). From the November 2026 hunt: `manifest-csp-wildcard-host-path` (5), `manifest-csp-localhost-source` (4), `manifest-extension-pages-default-csp` (3), `manifest-omnibox-keyword` (5), `manifest-reserved-commands` (5), `manifest-gecko-max-below-min` (3), `dnr-domain-not-host` (3), `analyze-importscripts-indirect` (3), `analyze-no-shim-not-shimmed` (3), `analyze-placeholder-icons-claim` (2), `analyze-symlink-outside-input` (2), `analyze-timer-persistent-background` (2), `analyze-external-ids-claim` (2). From the round of 2026-12-16: `report-markdown-escape` (1) | Plain function calls on manifests and temp folders; most of the newer files also load the result into a real Firefox through `firefox-load.js` and read its verdict |
| Staging and the background | `background-wire` (9), `background-wire-outside-paths` (2), `input-stage` (7), `input-extract` (3), `input-extract-wrapped-repo-root` (2), `stage-loaded-excluded-assets` (2), `stage-script-file-extension` (3), `stage-sourcemap-remote-and-root-refs` (1), `stage-ancestor-origins-complex-receiver` (1), `stage-symlinked-source-dir` (1), `icons-placeholder-keeps-existing-files` (1), `zip-read` (8), `zip-read-cp437-names` (2), `zip-read-file-folder-clash` (2), `zip-read-zip64-prepended` (2), `zip-write` (4). From the hunt: `background-wire-webpack-ui-chunks` (2), `stage-locale-catalog-firefox-json` (3), `stage-locale-folder-without-catalog` (3), `stage-manifest-path-case` (2), `stage-runtime-id-origin-header` (3), `stage-background-context-shared` (2), `stage-background-predicate-nested` (2), `stage-window-alias-module-imports` (1), `stage-secrets-left-out` (2), `stage-signed-xpi-leftovers` (1), `icons-page-action-and-sidebar` (4), `zip-read-resource-caps` (4), `input-download-connect-error` (2). From the round of 2026-11-14: `background-wire-importscripts-indirect` (3), `background-wire-sentry-debug-id-chunks` (2), `background-wire-webpack-unreachable-chunks` (2), `stage-self-url-in-template` (6), `stage-self-url-own-chrome-id` (4), `stage-window-alias-global-param` (2), `stage-background-pathname-param` (2), `stage-mv3-worker-branch` (1). From the round of 2026-12-16: `background-wire-chunk-prefix-many-comments` (1) | Temp folders; CRX3 and zip archives are built in the test (`zip-fixtures.js`) |
| Shim and bridges | `shim-sidepanel` (14), `shim-firefox-gaps` (15), `shim-debugger` (12), `shim-debugger-*` (9 files, 13), `shim-favicon` (9), `shim-identity` (8), `shim-identity-interactive-inflight` (1), `shim-offscreen` (7), `shim-offscreen-without-storage` (1), `shim-getcontexts-incognito` (1), `shim-getcontexts-offscreen-enum` (2), `shim-panel-query` (7), `shim-oninstalled` (4), `shim-html-inject` (4), `shim-html-inject-bom` (2), `shim-html-inject-encoding` (2), `shim-html-inject-fragment` (1), `shim-permissions-removed` (5), `shim-message-json-fallback` (5), `shim-webrequest-extraheaders` (2), `shim-webrequest-empty-spec` (1), `shim-sandbox-page-chrome` (2), `shim-dnr-uppercase-domains` (1), `shim-enums` (4), `shim-sw-scope` (2), `shim-backend-origin` (1), `shim-debug` (2), `shim-debug-entry-size` (1), `shim-debug-content-page-errors` (2), `oauth-bridge` (13), `oauth-bridge-*` (3 files, 6), `page-bridge-json-response` (2), `frame-grants` (4). From the hunt: `shim-sw-lifecycle` (3), `shim-sw-controller` (2), `shim-sw-state-minified` (3), `shim-manifest-service-worker` (5), `shim-worker-storage-global-assign` (3), `shim-chrome-urls` (4), `shim-external-ids` (3), `shim-injected-scripts` (4), `shim-declarative-content` (4), `shim-sidepanel-undeclared` (2), `shim-reserved-session-rules` (2), `shim-dnr-own-id-domain` (3), `shim-dnr-domain-not-host` (2), `shim-storage-clone-fallback` (4), `shim-storage-accessor-values` (4), `shim-session-content-scripts` (5), `shim-proxy-settings` (11), `shim-promise-only-callback` (3), `shim-userscript-import-base` (2), `shim-listener-falsy-filter` (4), `shim-browser-action-alias` (4), `shim-menus-browser-action-context` (3), `shim-default-cookie-store` (11), `shim-content-json-realm` (3), `shim-custom-event-detail` (4), `shim-debugger-hold-document` (3), `shim-debug-console-scuttled` (1), `page-bridge-long-reply` (3), `shim-own-id-selector` (3). From the round of 2026-11-14: `shim-webrequest-error-names` (6), `shim-own-chrome-id-messages` (4), `shim-tabs-query-frozen` (4), `shim-injected-paths-from-root` (4), `shim-content-window-builtins` (6), `shim-own-chrome-urls` (4), `shim-dnr-action-count-options` (2), `shim-event-has-listeners` (3), `shim-downloads-determining-filename` (2), `shim-management-homepage-url` (3). From the round of 2026-12-16: `shim-webnavigation-filters` (3), `shim-port-disconnect-last-error` (3), `shim-last-error-undefined` (3), `shim-onmessage-listener-released` (1) | The generated shim, run in `node:vm` against a fake `browser`; the debugger files through `debugger-sandbox.js` |
| Finding and driving Firefox | `firefox-platform` (9), `firefox-profiles` (8), `firefox-install` (8), `firefox-locate` (5), `firefox-cityhash` (3), `firefox-extensions-json` (2), `firefox-launch` (1), `firefox-rdp` (6), `firefox-userjs-block-comments` (3), `firefox-linux-xdg-legacy-root` (3), `firefox-linux-relative-xdg-profile-roots` (1), `firefox-linux-symlink-only-lock` (2), `native-hosts` (6), `native-hosts-machine-manifest-relative-path` (1), `native-hosts-shared-manifest-cleanup` (1). From the hunt: `firefox-profile-downgrade` (6). From the round of 2026-12-16: `bidi-stalled-handshake` (1) | Fixture files under a fake home; a fake devtools server; a shell script standing in for Firefox |
| `--logs` | `storage-read-debug-log` (9), `storage-wal-shrinks-during-copy` (1), `storage-snappy` (5), `storage-structured-clone` (7), `storage-idb-key` (2) | Files captured from a headless Firefox 158 |
| AMO | `amo-sign` (20), `amo-sign-connection-drop` (1), `amo-sign-mozilla-disabled` (2), `amo-state-concurrent-runs` (1), `addon-id-derive` (5), `addon-id-salt-concurrent-first-run` (1), `amo-credentials` (3), `amo-jwt` (2). From the hunt: `amo-text-file-too-large` (3) | `amo-sign` talks to a fake AMO on a local HTTP server; no test reaches the real AMO. The two concurrency files race worker threads or child processes |
| CLI | `cli-convert` (6), `cli-analyze` (4), `cli-analyze-json-unreadable-input` (2), `cli-analyze-report-unwritable` (1), `cli-config` (4), `cli-config-opposite-flag` (3), `cli-help-version-broken-config` (1), `cli-input-archive-kept` (3), `cli-output-inside-input-unresolved` (3), `cli-batch-same-name` (1), `cli-app-name-combining-marks` (2), `cli-app-name-windows-reserved` (1), `cli-route` (4), `cli-profile-commands` (4), `cli-temporary-install` (4). From the hunt: `cli-analyze-build-notes` (3) | `dist/cli.js` in a child process; `cli-route` calls `chooseRoute` directly |
| Real Firefox | `firefox-bidi` (3), `firefox-debugger` (1), `firefox-debugger-enter-on-input-button` (1), `firefox-framed-site` (1), `firefox-sidebar-tab` (1), `firefox-page-bridge-onconnect` (2, one live). From the hunt: `firefox-backend-origin-host-access` (1), `firefox-content-json-realm` (1), `firefox-custom-event-detail` (1), `firefox-debugger-dialog-during-load` (1), `firefox-proxy-settings` (1), `firefox-temporary-install-waits-for-window` (1), `firefox-temporary-other-install` (1), `firefox-unsigned-pref-unread` (2), `firefox-own-id-selector` (1). From the round of 2026-11-14: `firefox-webrequest-error-names` (1), `firefox-identity-loopback` (1), `firefox-self-url-in-template` (1), `firefox-injected-paths-from-subfolder` (2), `firefox-user-script-tab-message` (1), `firefox-user-script-world-event-detail` (1), `firefox-own-chrome-urls` (1), `firefox-content-console-assign` (1), `firefox-content-window-globals` (2, one live), `firefox-content-window-builtins` (1), `firefox-content-window-method-receiver` (1), `firefox-content-prototype-assign` (2, one live). From the round of 2026-12-16: `firefox-webnavigation-filter` (1), `firefox-port-disconnect-last-error` (1), `firefox-last-error-undefined` (1) | Headless Firefox on a throwaway profile |

The counts are the `test(...)` calls in each file. The [[Firefox Quirks]] page names the test behind each workaround.

---

## The helpers

Eight files in `test/` aren't tests themselves.

**`test/shim-sandbox.js`** runs the generated shim in a `node:vm` context that looks like a Firefox extension context. `buildShim(config, files)` calls the real `writeShim` with a shim config and optional staged files and returns the source. `fakeBrowser()` builds a `browser` namespace whose `runtime.lastError` is a getter like Firefox's, with `makeEvent`, `makeStorageArea` and `makeLocalStorage` (pass the same instance twice to simulate a restart). `runInContext(source, { browser, href, globals })` picks the kind of context from `href`: the default is the generated background page, another `moz-extension:` URL is an extension page, and an `http(s)` URL is a content script, where passing your own `window` in `globals` stands in for the Xray. This is how a shim fix gets proved before anyone loads Firefox.

**`test/cli-helpers.js`** runs the built CLI in a child process. It strips `LAVADUCT_AMO_*` and `WEB_EXT_API_*` from the environment, so a developer's own AMO credentials never reach AMO from a test, and points `LAVADUCT_STATE_DIR` and `LAVADUCT_CACHE_DIR` at a temp folder. Passing `home` makes profile discovery read that folder instead of the real Firefox profiles. `sampleExtension()` is a small MV3 extension with a classic worker that imports a library, a side panel, a content script and two permissions Firefox handles differently. `runCliAsync` keeps the event loop free for tests that serve pages to Firefox while the CLI runs.

**`test/firefox-fixtures.js`** has `withFakeHome(fn)`, which points `HOME`, `USERPROFILE` and `APPDATA` at a temp folder with an empty profile root and a fake install, and clears `XDG_CONFIG_HOME` and `MOZ_LEGACY_HOME`, then restores everything afterwards.

**`test/firefox-devtools.js`** has `startPrivilegedFirefox(install, profile)`. It starts a headless Firefox with its devtools server, connects, and returns `chrome(js)`, which evaluates `js` in Firefox's parent process and resolves with the result, plus `installAddon(dir)` and `close()`. That's how a test reaches Firefox's own UI (the sidebar, the selected tab), which neither add-on APIs nor WebDriver BiDi can. It also closes the onboarding dialog a new profile shows, which otherwise blocks tab switching. `close()` asks Firefox to quit, kills it after ten seconds, and then waits until the profile is released. On Windows `firefox.exe --headless` is the launcher process, and the browser it started can hold the profile for a moment after the launcher is gone (`bc8064b`).

**`test/firefox-load.js`** is built on `startPrivilegedFirefox` and exports `firefox` (the install the tests use, or none), `loadAddon(manifest, files, inspect)`, which loads a manifest and files as a temporary add-on and hands the running Firefox to `inspect`, and `firefoxRefusal(manifest, files)`, which returns Firefox's own error for a manifest it won't install. The manifest tests use it to prove that Firefox refuses the input and accepts the converted output. `firefoxInstalledManifest(manifest, files)` reads the manifest the way Firefox reads a signed or unsigned install rather than a temporary one (`ExtensionData` with `temporarilyInstalled: false`) and returns Firefox's `{ errors, warnings, manifest }`. Use it for values Firefox takes only from temporary loads, which `firefoxRefusal` can't see, such as a localhost CSP source (`3a32c9e`).

**`test/debugger-sandbox.js`** holds the fake Firefox the `chrome.debugger` tests run against. Its `executeScript` behaves like Firefox's (`ExtensionContent.sys.mjs`): it awaits a result only when it is a native promise of the page, fails the whole call when a result can't be cloned, supports several frames per tab, and gives frames a content script's `runtime.sendMessage`.

**`test/firefox-debugger-driver.js`** converts a probe extension and drives it in a real Firefox through the emulated `chrome.debugger`, for the live debugger tests.

**`test/zip-fixtures.js`** has `buildZip`, which writes zip archives with chosen flags, zip64 records and prepended bytes for the reader tests.

**`test/fixtures/storage/`** is a profile captured from a headless Firefox 158 with three temporary add-ons: a `prefs.js` with their UUIDs, and their `storage.local` databases, one with a value large enough to live in the `.files` folder, one with its newest rows only in the `-wal`. `types.clone`, `types.snappy` and `types.framed` are the decoder fixtures. The captured `prefs.js` sets `extensions.webextensions.keepStorageOnUninstall` and `keepUuidOnUninstall`, which lavaduct itself never sets and which a temporary add-on doesn't need to keep its storage across a restart ([[Firefox Quirks]] M7).

---

## Tests that need a real Firefox

These find a Firefox with the same code the CLI uses, `selectFirefox(findFirefoxInstalls())` (release if installed, otherwise the first install found), and skip with "no Firefox install found" when there's none. They run Firefox headless on throwaway profiles, never on yours, and take minutes, with per-test timeouts of three to four minutes. On the CI runners that means the release Firefox the macOS and Windows images ship (159.0.1 in November 2026), and Nightly only on Linux, whose image has no Firefox besides the one `setup-firefox` installs.

| File | Tests | What it does in Firefox | Extra skips |
|---|---|---|---|
| `cli-temporary-install` | 4 | `--install --headless`; temporary installs over the devtools server, checking pages and content scripts see `navigator.webdriver` false and that a second install joins the first Firefox; restarting a Firefox left under WebDriver; `--no-firefox-restart` | The WebDriver-restart test skips on Windows (taskkill can't close a windowless Firefox) |
| `firefox-bidi` | 3 | A BiDi session installs and uninstalls an add-on; a quit frees the profile; an `.xpi` isn't handed to another install's profile | Two skip on Windows |
| `firefox-debugger` | 1 | A converted extension drives a local page through the emulated `chrome.debugger` | |
| `firefox-framed-site` | 1 | A site framed in the add-on's page reaches it, gets an answer built from Chrome's enums, and hands its parent a port | |
| `firefox-sidebar-tab` | 1 | The sidebar's page keeps the tab its panel belongs to, opened from the toolbar, from Firefox's menu and after tab switches (through `startPrivilegedFirefox`). It selects tabs by their add-on tab ID, and before switching it waits for the page to pin its panel for the window, read from Firefox's `sidebarAction` | |
| `cli-profile-commands` | 1 of 4 | "--uninstall of an add-on the profile doesn't have fails before starting Firefox" needs an install to resolve, though it never launches it | |
| `firefox-backend-origin-host-access` | 1 | A local server that reflects `Origin` sees the Chrome origin from a host the add-on may access (fetch and WebSocket), `moz-extension://` from one it may not, and the page's origin from a content script | |
| `firefox-content-json-realm` | 1 | `json()` in a content script returns objects of the script's own realm | |
| `firefox-custom-event-detail` | 1 | A `world: "MAIN"` script reads the object an isolated content script put in a `CustomEvent`'s detail | |
| `firefox-debugger-dialog-during-load` | 1 | Inline, `DOMContentLoaded`, `load` and child-frame dialogs, and a console call during parsing, reach the emulated `chrome.debugger` client | |
| `firefox-proxy-settings` | 1 | Chrome's `proxy.settings` sends a page's requests through a local proxy, honours `bypassList`, and runs a PAC script. It waits for each page to load rather than sleeping a fixed time (`583975e`) | |
| `firefox-temporary-install-waits-for-window` | 1 | When `RdpSession.start()` returns, Firefox lists a tab | |
| `firefox-temporary-other-install` | 1 | `--firefox` naming a second install restarts the dedicated profile there instead of joining the install that holds it | Windows (needs a shell script as the second install) |
| `firefox-unsigned-pref-unread` | 2 | The unsigned route restarts a Firefox that started before `user.js` was written | The live test needs a Firefox that runs unsigned add-ons (Nightly, Developer Edition, ESR) |
| `firefox-profile-downgrade` | 2 of 6 | A profile a newer Firefox ran last is refused before Firefox starts, and `MOZ_ALLOW_DOWNGRADE` lets it through | Windows (a shell script plays the binary) |
| `firefox-own-id-selector` | 1 | A file the add-on injects finds elements by `runtime.id` in an unquoted selector | |
| `firefox-webrequest-error-names` | 1 | `onErrorOccurred` gets Chrome's names for a DNR block, a webRequest cancel and an aborted fetch, and Firefox's for a sign-in flow's stopped redirect; a finished and a cancelled download and a redirect report no block | |
| `firefox-identity-loopback` | 1 | `getAuthToken` completes through Firefox's loopback redirect against a stand-in provider reached through a DNR redirect, and a second, silent call comes from the cache | |
| `firefox-self-url-in-template` | 1 | A content script's `<img>` built from `chrome-extension://${runtime.id}` inside a template, inline and through an alias, loads the add-on's file | |
| `firefox-injected-paths-from-subfolder` | 2 | An MV3 and an MV2 page in a subfolder inject, style and register files from the add-on's root. Each waits for its site tab to load (`e16cb5d`) | |
| `firefox-user-script-tab-message` | 1 | `tabs.sendMessage` reaches a USER_SCRIPT world's `onMessage` | |
| `firefox-user-script-world-event-detail` | 1 | The USER_SCRIPT world reads CustomEvent details as its own, its details reach the page, and it has no `cloneInto` | |
| `firefox-own-chrome-urls` | 1 | The background reads its own files and its shipped manifest at its Chrome origin | |
| `firefox-content-console-assign` | 1 | Content scripts wrap console methods again and again, in a release and a `--debug` build | |
| `firefox-content-window-globals` | 1 of 2 | A content script's top-level declarations are readable off `window` | |
| `firefox-content-window-builtins` | 1 | A content script's `window` and `self` give its own built-ins, and a Firefox-aware bundle still gets the page's | |
| `firefox-content-window-method-receiver` | 1 | A window method a content script calls without the window runs on it | |
| `firefox-content-prototype-assign` | 1 of 2 | Two content scripts each wrap DOM prototype and window methods with a Sentry-shaped fill, and the page's methods stay untouched | |
| `firefox-webnavigation-filter` | 1 | A `webNavigation.onCommitted` listener added with `{ frameType }` hears a page load | |
| `firefox-port-disconnect-last-error` | 1 | `onDisconnect` of a `connectNative` port to a missing host and of a `connect` port nobody answers reads the error as `lastError`, in Chrome's words | |
| `firefox-last-error-undefined` | 1 | `lastError` is `undefined` in a callback that succeeded and Firefox's error in one that failed | |

Many files from the hunt in the other areas also have one live test that loads the converted output into Firefox and skips without one: `manifest-csp-wildcard-host-path`, `manifest-csp-localhost-source`, `manifest-extension-pages-default-csp`, `manifest-omnibox-keyword`, `manifest-reserved-commands`, `icons-page-action-and-sidebar`, `stage-locale-catalog-firefox-json`, `stage-locale-folder-without-catalog`, `stage-manifest-path-case`, `shim-dnr-own-id-domain`, `shim-dnr-domain-not-host`, `shim-storage-accessor-values` and `dnr-domain-not-host`, and from the round of 2026-11-14 `shim-own-chrome-id-messages` and `shim-tabs-query-frozen`.

`firefox-debugger` and `firefox-framed-site` share a pattern that's easy to reuse: the probe extension writes its own observations into `storage.local` under `__viaduct_debug_log__`, as `{ t, ctx, msg }` entries, and the test polls them with `readDebugLog` from the profile while Firefox runs. `cli-temporary-install` reports over HTTP to a local server instead.

Other tests skip for reasons of their own:

- **macOS only, needs `/Applications/Firefox.app`:** `firefox-locate` "the local release Firefox requires signing", `zip-read` "reads AppConstants out of Firefox's omni.ja", `firefox-cityhash` "installHash matches this Mac's installs.ini".
- **POSIX only:** three `firefox-platform` Linux tests (symlinks and `PATH` lookup), `firefox-rdp`'s Unix-socket test, and `firefox-launch` (a shell script plays Firefox).
- **The maintainer's corpus:** `input-extract` extracts `dark reader.crx` and `Lighthouse.zip` from a hardcoded path on the maintainer's machine (`/Users/magicelk235/Desktop/Projects/magicelklabs/aqueduct/test extensions`) and skips with "corpus not present" everywhere else.

---

## CI

`.github/workflows/test.yml` runs on every push to `main` and every pull request, on `macos-latest`, `windows-latest` and `ubuntu-latest` with `fail-fast: false`. It installs Node 22 and Firefox Nightly (`browser-actions/setup-firefox`, `latest-nightly`), then runs `npm ci`, `npm run typecheck` and `npm test`. A skipped test passes CI. Each job stops after 30 minutes, so a test file that never exits fails the run instead of holding it for GitHub's six-hour limit (`d7a8966`).

`.gitattributes` checks every file out with LF line endings, Windows included (`c772cab`). The shim and the page bridge are spliced together at marker lines that end in `\n`, and a CRLF checkout drops the spliced code without an error. See [[Architecture]].

`.github/workflows/publish.yml` runs when a GitHub release is published. On `ubuntu-latest` it updates npm (trusted publishing needs a recent one), runs `npm ci` and `npm test`, then `npm publish --provenance --access public`, authenticated through OIDC (`id-token: write`) rather than a stored token. Both workflows came in `f9b5a22`.

For that to work, the package's settings on npmjs.com list a trusted publisher: GitHub Actions, `Wodiom/Lavaduct`, workflow `publish.yml`, no environment, with **Allow npm publish** checked. A new publisher shows "Pending validation" and must publish once within about two days; one that doesn't is marked "Expired" and has to be deleted and added again. The first `@wodiom/lavaduct` publisher, added on 2026-12-11, expired that way before v0.1.7 and was replaced on 2026-12-17. Without the publisher npm refuses the upload with `E404 … could not be found or you do not have permission`. Without **Allow npm publish** the trusted publisher may only run `npm stage publish`, which leaves each version waiting for approval on npmjs.com. The publisher was added on 2026-11-09 for v0.1.1, on `@magicelk235/lavaduct`. npm only lets a trusted publisher be added to a package that already exists, so `@wodiom/lavaduct` needs one first version published by hand before `publish.yml` can take over, and the trusted publisher added to it after that.

**What failed at v0.1.0.** The *Test* run for the tagged commit `7b8cd0c` passed on macOS, failed on Linux, and hung on Windows until GitHub's six-hour limit. There were five separate causes:

- Linux ran the live tests on Nightly 162. Since Firefox 162 (bug 2061903) a structured clone's header carries the format version, and the decoder refused every value Nightly wrote with "invalid scope (589827)". `firefox-debugger` and `firefox-framed-site` read their results back with `readDebugLog`, so both waited a minute and found nothing. Fixed in `c48ff2e`; see [[Firefox Quirks]] O4.
- Git on the Windows runner checked text files out with CRLF. None of the shim's splice markers matched, so every shim built there lacked `cdp-emulation.js` and the frame templates: the debugger probe found no `chrome.debugger`, and the framed site never saw its parent as the Chrome origin. Fixed by `.gitattributes` (`c772cab`). The npm package was never affected, because it's packed from LF files.
- `firefox-sidebar-tab` closed Firefox in a `t.after` hook added after the one that deletes its scratch folder. `node:test` runs after hooks in the order they were added and stops at the first one that throws. On Windows the delete threw `EBUSY` while Firefox still had the profile open, so Firefox was never closed and the test file never exited. That was the six-hour hang (`bc8064b`).
- "with --no-firefox-restart, a temporary install leaves alone a Firefox that has the profile open without remote debugging" killed the Firefox it had started and removed the profile right away. On Windows that process is the launcher, which takes the browser down through a job object when it dies, and the browser still held `cert9.db` when the folder was removed (`126bd63`).
- "Linux: each kind of install reads its own profile root" spelled one expected path with forward slashes, while `linuxProfileRoot` uses `path.join`, which gives backslashes on Windows (`a4dfb3b`).

The release's *Publish to npm* run was cancelled, and 0.1.0 was published by hand; see [[Release History]].

**The sidebar test's tab switch.** The sidebar page pins its tab's panel for the window only after two lookups, the window's active tab and then that tab's record in `storage.session`. A tab switch before the pin still shows Firefox's default page, which asks for a panel for the new tab (see [[Firefox Quirks]] G5). The test used to switch as soon as the page's URL changed. It lost that race once in a while locally, and on every Linux and macOS CI run once the fixes above were in, probably because the other live tests then ran their full workload alongside it. It now waits for Firefox's `sidebarAction` to report the window's panel before switching (`3482e01`). Delaying the pin by 800 ms in a built shim reproduces the old failure.

**The sidebar test's tab lookup.** After the fix above, the same test still failed now and then in a full `npm test` with "couldn't select the tab at /one", and never when run alone. It opened its two tabs with `gBrowser.addTab` and then looked for the tab whose `currentURI` ended in `/one`. A tab's `currentURI` stays `about:blank` until its page commits, and the page commits in a content process Firefox starts for the tab. With many Firefoxes running at once, that took anywhere from 5 seconds to over a minute, while the local server had answered both requests within 200 ms. The test gave up after 50 polls with every tab still at `about:blank`. On Firefox 160 the first tab of a new profile is `about:welcome`, which shows up in the failure output but played no part in it. The test now selects each tab through `tabTracker.getTab` with the ID it already had (`dabda14`). Holding the server's answer back for a few seconds reproduces the old failure. Nothing later in the test reads the pages, so the fixed test passes either way.

**The temporary install that opened no tab.** In a full run, "a temporary install doesn't flag the browser as automated, and the next one joins the same Firefox" once failed with no report at all. Firefox answers on its devtools server before it opens its first window, and an add-on installed in that gap can't open a tab; under load the install finished 60 to 200 ms before the first tab existed. That this race explains the failure is an inference, since 16 runs under load never reproduced it. `RdpSession.start()` now waits for a window (`81b1ae3`, [[Firefox Quirks]] M8), and `firefox-temporary-install-waits-for-window` failed 3 of 3 runs without the fix.

**Where `docs/design.md` is ahead of the suite.** Its Testing section says the integration tests install through the unsigned and temporary routes, and that an opt-in AMO test signs a fixture when `AMO_TEST_KEY` and `AMO_TEST_SECRET` are set. The AMO test doesn't exist; AMO is only tested against the fake server in `amo-sign`. The temporary route is installed into a real Firefox, and since the November 2026 hunt one test runs `--install --sign unsigned` against a Firefox that takes unsigned add-ons (`firefox-unsigned-pref-unread`, which skips when only release or Beta is installed); otherwise the unsigned route is exercised as far as `--sign unsigned --no-launch` (`cli-convert`). The design's source layout also names `scripts/gen-compat.ts`; the file is `scripts/gen-compat.mjs`.

---

## Writing a test

Follow the files around it:

- `import { test } from "node:test"` and `import assert from "node:assert/strict"`, importing the code under test from `../dist/`.
- Temp folders with cleanup: `tempDir(t)` from `cli-helpers.js`, or `mkdtempSync` plus `t.after(() => rmSync(...))`.
- Never touch the real user's state. Use `withFakeHome` for anything that reads profiles, and `runCli(..., { state, home })` or `LAVADUCT_STATE_DIR` and `LAVADUCT_CACHE_DIR` for anything that writes state. Native host manifests can be redirected with `LAVADUCT_NATIVE_HOSTS_DIR`.
- A test that needs Firefox, an OS or a local file takes a `skip` option whose value is the reason string, so the output says why it didn't run.
- Test names are sentences about behavior ("a 429 is waited out for Retry-After and the request retried"). Where a Firefox behavior or a real extension made the test necessary, a comment above it says which.

A behavior that only real Firefox shows gets a live test shaped like `firefox-debugger.test.js`: write a small extension into a temp folder, convert it with `convert()` from `dist/convert.js`, start a headless Firefox on a fresh profile (`BidiSession.start` or `startPrivilegedFirefox`), load the staged folder, have the extension write what it saw to `storage.local` under `__viaduct_debug_log__`, poll it with `readDebugLog`, and close Firefox in a `finally`.

Close Firefox in that `finally`, or at least before the profile's folder is removed, and wait for it to let go of the profile. An after hook added later won't do: `node:test` runs after hooks in the order they were added and skips the rest once one throws, and Windows refuses to delete files Firefox still has open. A Firefox left running keeps the test file's process alive.

---

## Debugging a converted add-on

### Start with the report

`lavaduct <input> --analyze` prints every issue and previews the manifest changes without converting anything. A conversion writes the same findings to `CONVERSION_REPORT.md` in the output folder. Issues tagged `[auto-fixed]` are handled by the conversion and `[shimmed]` by the shim; a warning without either tag is something nobody handles. Many failures are already described there, so read it before anything else. See [[Analyzer]].

### Build with `--debug`

`--debug` builds the shim with its tracing on and splices in a ring buffer (`src/runtime/debug-ring.js`) that persists the trace to the add-on's `storage.local` under `__viaduct_debug_log__`. A release build carries no trace of it: the ring is only spliced in for `--debug`, and the shim's `dbg()` calls do nothing. `--debug` and `--no-shim` contradict each other, and the CLI refuses the pair.

Each entry is `{ t, ctx, msg }`: an epoch-millisecond time, the context (`background` for the generated background page or the manifest's `background.page`, `page` for other extension pages, `content` for content scripts), and the text, cut to 4,000 characters. The ring keeps the last 2000 entries and batches writes behind a one-second timer so logging can't hammer storage. Besides the shim's own traces (which also go to `console.log` with a `[compat-shim]` prefix), it records:

- uncaught errors, as `[uncaught] <message> @<file>:<line>:<col>`, and unhandled rejections, as `[unhandled rejection] <reason>`, in the background and extension pages. An uncaught error in a background script stops it registering its listeners, and this is often the only place it shows. Content scripts don't record them: their global hears only the web page's errors, never the content script's own.
- everything the extension itself sends to `console.error` and `console.warn`, as `[console.error] ...` and `[console.warn] ...`. The tee keeps the console object it was installed on, so LavaMoat's scuttling of `globalThis.console` (MetaMask's content script) doesn't make every warning throw in a debug build (`c805fe6`).
- the page bridge's diagnostics, which turn on in a `--debug` build.
- every part of the shim that failed to install (`dbg("sidePanel shim failed:", ...)`), and every runtime DNR rule the rule filter left out.

A `--debug` build logs URLs and state a shipped add-on shouldn't. Convert again without the flag before you hand the `.xpi` to anyone.

### Read the log back

```bash
lavaduct --logs <name or ID>                       # the selected Firefox's default profile
lavaduct --logs <add-on ID> --profile lavaduct     # an add-on loaded with --sign temporary
lavaduct --logs <add-on ID> --profile /path/to/profile
```

`--logs` reads the database straight from the profile on disk, so Firefox can stay open, and never writes to the profile: it copies the database and its `-wal` file to a temp folder and reads the copy. It prints one line per entry, `<ISO time> [<context>] <message>`. The details of how it finds and decodes the data are in [[Firefox Quirks]] section O.

Things that trip people up:

- `--logs` defaults to the selected Firefox's default profile, like `--uninstall`. The temporary route installs into its own `lavaduct` profile, so pass `--profile lavaduct` for an add-on loaded that way.
- Names are looked up in the profile's `extensions.json`, which never lists temporary add-ons, so pass the add-on ID. A temporary install prints it ("Loaded <id> temporarily"), and it's in `browser_specific_settings.gecko.id` of the output's `staged_extension/manifest.json`; a derived ID looks like `<chromeId>.<salt>@lavaduct`.
- "has no internal UUID" means Firefox hasn't saved its prefs since the add-on first stored something. The UUID comes from `prefs.js`, which Firefox writes shortly afterwards; wait a moment and try again.
- "has no storage.local data" or "has no debug log" means the add-on hasn't logged anything yet, or wasn't built with `--debug`.
- Firefox removes a temporary add-on when it quits, and the add-on's storage goes with it unless the profile keeps uninstalled add-ons' storage. Read the log while that Firefox is still running.

From any console that belongs to the add-on (its background, a popup, the sidebar), the same log is one call away:

```js
browser.storage.local.get("__viaduct_debug_log__").then((r) =>
  console.log((r.__viaduct_debug_log__ || []).map((e) => `${new Date(e.t).toISOString()} [${e.ctx}] ${e.msg}`).join("\n")));
```

### Firefox's own tools

**about:debugging.** Open `about:debugging#/runtime/this-firefox` in the Firefox that has the add-on. It lists temporary and installed add-ons with their ID and internal UUID (the UUID names the add-on's storage folder), shows manifest warnings, and has **Inspect**, which opens devtools on the background page: its console, debugger and storage. **Reload** reloads a temporary add-on from its folder, so after editing files under `staged_extension/` you can reload without converting again. A rebuilt shim, of course, needs a new conversion.

**Consoles.** Content-script errors appear in the web page's own console. The Browser Console (Ctrl+Shift+J, Cmd+Shift+J on macOS) collects errors from every context, the add-on's included. A popup closes, and takes its devtools with it, as soon as it loses focus; opening the popup's page (`moz-extension://<uuid>/popup.html`) in a tab keeps it open, with the caveat that its "active tab" is then itself.

**The robot icon.** A Firefox the temporary route started shows a striped address bar with a robot icon while its devtools server listens. That's expected, and web pages can't see it.

### Driving Firefox from a script

The devtools client lavaduct uses for temporary installs is exported, with type declarations, so other code can drive Firefox through it (`e40b4fd`). `RdpSession.attach(profile)` connects to a Firefox lavaduct started on that profile, using the address recorded in `<profile>/lavaduct-debugger.json`; `RdpSession.start(install, profile, { headless })` starts one. `request(actor, type, params)` sends a packet and waits for the reply, and `watchEvents(type)` with `takeEvent(type, match)` catch events whether they arrive before or after the reply that announces them. See `src/firefox/rdp.ts` (`e070759`, `e40b4fd`).

To read the background page's console, list the add-ons from the root actor, get the add-on's descriptor's watcher, and watch `frame` targets: the generated background page is one of them, with a console actor. In Firefox 159 an add-on descriptor has `getWatcher` but no `getTarget`, and Firefox 160 refuses the request outright ("does not recognize the packet type 'getTarget'"). To evaluate in the background on Firefox 160, the round of 2026-11-14 used an extension tab's `runtime.getBackgroundPage()`, or prepended a probe to a copy of the staged background and asked it over `runtime.sendMessage` from an extension page. A process descriptor's `getTarget` still works: for anything in Firefox's own UI, `startPrivilegedFirefox` in `test/firefox-devtools.js` shows how to evaluate in the parent process (`getProcess` with id 0, then the console actor's `evaluateJSAsync`).

Mind the profile. Whatever connects to the devtools server controls that Firefox completely, which is why the temporary route keeps it in the dedicated `lavaduct` profile by default. And `installTemporaryAddon` needs an absolute path; a relative one fails with `NS_ERROR_FILE_UNRECOGNIZED_PATH`.

### Prove a shim fix outside Firefox first

Reproduce the failing call in `node:vm` with `test/shim-sandbox.js`: give `fakeBrowser()` the Firefox behavior you're working around (a method that rejects the way Firefox does, an enum that's missing, a `lastError` getter), run the built shim with `runInContext`, and assert on what the extension's code sees. Most `shim-*.test.js` files are built this way. Then confirm in a real Firefox with a `--debug` build, and add a live test if the behavior can't be faked.

### Pitfalls seen while debugging

- A popup opened as a tab acts on itself: its "active tab" is its own tab, so host-permission errors and "Receiving end does not exist" from a popup opened that way say nothing about the add-on.
- A new profile's first window shows an onboarding dialog, and tab switches don't take effect until it's closed.
- Firefox suspends an idle event page after about 30 seconds, so a background that looked fine can be gone when the next message arrives. about:debugging shows whether the background script is running.
- WebDriver BiDi allows one session at a time. A second session on the same Firefox is refused, and closing the socket doesn't end the first.
- Pages in a Firefox started with `--remote-debugging-port` see `navigator.webdriver` as true, and sign-in pages may refuse them. Reproduce sign-in problems through the devtools server, which is what `--sign temporary` uses.
- A temporary add-on loads from the output folder, so keep that folder while Firefox runs. The add-on disappears when Firefox quits.
- `--install` writes to a real profile, the real state folder and, for add-ons that talk to native apps, the real native host manifests. When experimenting, use a scratch profile with `--profile`, pass `--no-native-hosts`, or point `LAVADUCT_STATE_DIR` somewhere else.
- When a file injected with `scripting.executeScript` throws an error object Firefox can't structured-clone (a `DOMException`, say), the call rejects with "Script '<last file>' result is non-structured-clonable data", which hides the real exception. Catch and log inside the injected file, or reproduce in a page, to see it ([[Firefox Quirks]] D9).

---

### See also

- [[Firefox Quirks]], for the Firefox behavior behind each test
- [[Runtime Shim]], for the shim's parts and `--debug` gate
- [[Install and Profiles]], for the temporary route and the devtools server
- [[CLI Reference]], for `--debug`, `--logs`, `--list` and `--profile`
- [[Tested Extensions]], for what has been run in Firefox

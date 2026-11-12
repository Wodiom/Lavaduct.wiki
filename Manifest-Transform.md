# Manifest Transform

How lavaduct turns a Chrome `manifest.json` into one Firefox will load, how it rewrites declarativeNetRequest rule files, and where the compatibility data behind both comes from.

The analysis that decides what to strip and what to report lives on [[Analyzer]]. The runtime emulation that stripped permissions lean on is on [[Runtime Shim]] and [[OAuth Bridge]]. Firefox behaviors that need more than a table row are on [[Firefox Quirks]].

Code: `src/manifest/manifest.ts`, `src/manifest/dnr.ts`, `src/manifest/compat-data.ts`, `src/manifest/compat-generated.ts`, `scripts/gen-compat.mjs`, plus the pipeline steps in `src/convert.ts`, `src/runtime/shim.ts`, `src/runtime/oauth-bridge.ts` and `src/input/icons.ts` that edit the manifest object after the main transform.

---

## Where the rewrite happens

No single function owns the rewrite. `buildAddon()` in `src/convert.ts` runs these steps on every conversion, and on a scratch copy for `--analyze`, so the preview and the real output come from the same code:

1. `loadManifest()` reads `manifest.json` with `parseJsonc()`, which accepts a BOM, `//` and `/* */` comments and trailing commas, as Chrome's loader does. A single character scan skips comments and trailing commas without touching look-alikes inside strings, such as the `//` in a URL.
2. `analyzeManifest(m, { minFirefox })` changes nothing. It returns `{ issues, permissionsToRemove }`.
3. `transformManifest(m, permissionsToRemove, opts)` is the core. It deep-clones its input with `JSON.parse(JSON.stringify(m))` and touches no files. Its options carry the add-on ID, minimum Firefox, platforms, version, `--data-collection` values, the shim file to prepend, sidebar inputs and whether the `chrome.debugger` emulation is on (`TransformOptions`).
4. Steps that write files and edit the transformed manifest as they go: `applyDnr()`, `applyOAuthBridge()`, `wireBackground()`, `synthesizePlaceholderIcons()`.
5. `writeManifest()` serializes with two-space indentation and a trailing newline.
6. At pack time `convert.ts` may change `version` once more (the `pack()` helper), when AMO needs a higher version for changed contents ([[AMO Signing]]).

The transform was written in `5ef7a71`, on top of the parser and pattern code copied from viaduct-cli in `18321aa`. `a9d5aeb` later added the fixes for values that make Firefox refuse the whole add-on.

---

## Every key the conversion touches

| Key | What happens | Why | Where | Commit |
|---|---|---|---|---|
| `key` | Deleted. | Chrome's packing key means nothing to Firefox, whose identity is `gecko.id`. It is read before this to derive the Chrome ID ([[Input Handling]]). | `transformManifest` | `18321aa` |
| `update_url` | Deleted. | It points at Chrome's update service. Firefox updates from AMO, or from `gecko.update_url` when self-hosted. | `transformManifest` | `5ef7a71` |
| `minimum_chrome_version` | Deleted. | Replaced by `gecko.strict_min_version`. | `transformManifest` | `5ef7a71` |
| `version` | Replaced with `--addon-version`, or `toFirefoxVersion(manifest.version)`. May be raised again at pack time. | Firefox and AMO take one to four integers of at most nine digits without leading zeros. See [Versions](#versions). | `transformManifest`, `convert.ts` `pack()` | `5ef7a71`, `7420683` |
| `permissions` | Filtered against `permissionsToRemove` and against host patterns Firefox can't parse; gains permissions moved out of `optional_permissions`; loses `userScripts` to `optional_permissions`. Written only if the input had the key or the new list is non-empty. | Firefox rejects permissions it doesn't know with a warning and reads some permissions from one list only. See [Permissions](#permissions). | `transformManifest` | `5ef7a71` |
| `permissions` (MV3 `webRequestBlocking`) | Added when `webRequest` is present and `webRequestBlocking` isn't, in whichever list holds `webRequest`. | Chrome gives blocking webRequest only to policy-installed MV3 extensions, so store manifests never declare it. Code on a Firefox path (LastPass keys it on a `moz-extension://` origin) still registers blocking listeners, and Firefox throws without the permission, which stops the whole script. Firefox grants it to MV3 add-ons without a prompt. | `transformManifest` | `a9d5aeb` |
| `permissions` (debugger emulation) | Adds `scripting`, `tabs`, `webNavigation`, `webRequest`, `webRequestBlocking` and, in MV3, `webRequestFilterResponse` (`DEBUGGER_EMULATION_PERMISSIONS`) and removes them from `optional_permissions`. `debugger` itself is stripped as unsupported. | Chrome's debugger reaches every tab on its own permission; the shim's emulation runs on these APIs. The blocking listener and the response filter hold each document an attached tab loads until the emulation's hooks are in (`fc77f0c`). Only when the shim is on and the code uses `chrome.debugger` (`usesDebugger()`). | `transformManifest` | `3207f90`, `fc77f0c` |
| `permissions` (frame grants) | Adds `webRequest`, `webRequestBlocking`, and `declarativeNetRequestWithHostAccess` unless `declarativeNetRequest` is already there. | The add-on's own pages frame a site that grants the Chrome origin; the grant needs blocking webRequest and a session rule. Only with a known Chrome ID. | `applyOAuthBridge` → `grantFramePermissions` | `c9265c8` |
| `optional_permissions` | Filtered like `permissions`; loses install-time permissions to `permissions`; gains `userScripts`. Deleted when empty. | Firefox ignores install-time permissions here and only grants `userScripts` at runtime. | `transformManifest` | `5ef7a71` |
| `host_permissions`, `optional_host_permissions` | A port wildcard (`host:*`) is dropped from each pattern (`withoutPortWildcard`); patterns `matchPatternError()` still rejects are removed; the key is deleted if nothing is left. | Firefox drops a pattern it can't parse and grants nothing through it. Removing it makes the manifest say what Firefox actually grants. A pattern without a port already matches every port in Firefox, so dropping `:*` keeps its meaning instead of losing the access (`1d3fc44`). | `transformManifest` | `5ef7a71`, `1d3fc44` |
| `host_permissions` (or MV2 `permissions`) | Gains `<all_urls>` for the debugger emulation. | The emulation needs every page. | `transformManifest` | `3207f90` |
| `host_permissions` (or MV2 `permissions`) | Gains `<scheme>://<host>/*` for each framed site not already matched. | Same frame grants as above. | `grantFramePermissions` | `c9265c8` |
| `browser_specific_settings.gecko.id` | Set to the add-on ID, replacing any ID the author wrote. Other gecko keys survive. | Firefox identifies an add-on by this ID, and on AMO an ID belongs to whoever submits it first. The derived ID is stable per user ([[AMO Signing]]). | `transformManifest` | `5ef7a71` |
| `browser_specific_settings.gecko.strict_min_version` | Set to `--min-firefox` (default `DEFAULT_MIN_FIREFOX` = `153.0`, the current ESR). Deleted for `--platforms android`. | Takes the place of `minimum_chrome_version`. For an Android-only build a desktop minimum would gate Firefox for Android too. | `transformManifest` | `5ef7a71` |
| `browser_specific_settings.gecko.strict_max_version` | Deleted when it sorts below the minimum (a lone `*` part counts as above every number); a maximum at or above it is kept. The manifest-changes preview says so. | Firefox refuses an add-on whose maximum is below its minimum or below the running version, so the author's old maximum left no Firefox that installs it. See [[Firefox Quirks]] B16. | `transformManifest`, `compareFirefoxVersions` | `8fbfd2e` |
| `browser_specific_settings.gecko.data_collection_permissions.required` | Set to the `--data-collection` list, only when given. Other members of the object survive. | AMO wants the key for new add-ons, and lavaduct can't know what a third-party extension collects. | `transformManifest` | `5ef7a71` |
| `browser_specific_settings.gecko_android` | Set to `{}` for `--platforms android` or `all`, replacing anything the author wrote; deleted for `desktop`. | Its presence makes the add-on available on Firefox for Android. | `transformManifest` | `5ef7a71` |
| `side_panel` | Always deleted. | Firefox has no side panel; its sidebar takes the panel's place. | `transformManifest` | `5ef7a71` |
| `sidebar_action` | Created when the manifest has none and a panel page is known: `side_panel.default_path`, or (without `side_panel`) the page the code passes to `chrome.sidePanel.setOptions` (`derivePanelPage()`). Gets `default_panel` (with the `--panel-query` query, placed before any `#fragment`), `default_title` (action title, else `name`), `default_icon` (the manifest's `icons`, or the placeholder set when those are generated) and `open_at_install: false`. An author's own `sidebar_action` is kept untouched. A `side_panel` without `default_path` produces no sidebar. | Firefox opens a new sidebar at install unless told otherwise, which Chrome's side panel never does. A `sidebar_action` without a panel would be rejected, and one without an icon shows a generic one ([[Firefox Quirks]] B19). | `transformManifest`, `wireActionIcons` | `5ef7a71`, `3207f90`, icons `91fc132` |
| `page_action.default_icon` | Set to the manifest's `icons` when the page action has none. | Firefox falls back to `icons` only for `action` and `browser_action`; a page action without an icon shows a generic one. See [[Firefox Quirks]] B19. | `wireActionIcons` | `91fc132` |
| `incognito` | Deleted when `"split"`. | Firefox treats `split` as `not_allowed`. Without the key the add-on spans normal and private windows. | `transformManifest` | `5ef7a71` |
| `web_accessible_resources[].use_dynamic_url` | Deleted from every object entry. An entry left with neither `matches` nor `extension_ids` is dropped (`55bb262`). | Chrome-only; Firefox already gives each install a random host. Firefox refuses an entry with neither key, and a `use_dynamic_url`-only entry opened its files to no web page in Chrome either. | `transformManifest` | `5ef7a71` |
| `web_accessible_resources[].matches` | A port wildcard is dropped; patterns Firefox refuses (such as `chrome-extension://<id>/*`) are removed. An entry left with no `matches` is dropped unless it still has non-empty `extension_ids`. | One such pattern makes Firefox reject the whole manifest. The add-on's own pages reach its files without being listed. | `transformManifest` | `a9d5aeb`, `1d3fc44` |
| `web_accessible_resources[].extension_ids` | Keeps only `"*"` and Firefox-style IDs (a `{GUID}` or `name@domain`); Chrome's 32-letter IDs are removed, and an entry left matching nothing is dropped, reported as auto-fixed. | A Chrome ID doesn't match Firefox's add-on ID pattern, and Firefox refuses the whole manifest over it (`405f4d2`). | `transformManifest` | `405f4d2` |
| `content_scripts[].exclude_matches` | Deleted when it is an empty list. | Chrome accepts `[]`; Firefox's schema wants at least one item and refuses the manifest (`dbf93b5`). | `transformManifest` | `dbf93b5` |
| `content_scripts[].matches` and the other pattern lists | A port wildcard is dropped from each pattern before the grammar check. | `http://localhost:*/*` used to be a blocking error, and refused the add-on under `--force`. | `transformManifest` | `1d3fc44` |
| `declarative_net_request` | Deleted when `rule_resources` is an empty list. | Chrome accepts it; Firefox refuses `rule_resources: []` (`minItems: 1`). The permission alone still gives the API (`1caf389`). | `transformManifest` | `1caf389` |
| `chrome_url_overrides` | Every key but `newtab` is removed (`history`, `bookmarks`), reported as auto-fixed, and the key is deleted when nothing is left. | Firefox's schema marks every override but `newtab` unsupported, which refuses the whole add-on (`053f6e1`). | `transformManifest` | `053f6e1` |
| `web_accessible_resources` (redirect files) | Gains `lavaduct-dnr-redirects/*`, for every site (MV3 object with `<all_urls>`, MV2 string). | A page only loads an add-on file it is redirected to when the file is web-accessible. The `data:` URL it replaces was open to every page. | `applyDnr` → `exposeRedirectFiles` | `09b12c0` |
| `chrome_settings_overrides.search_provider.favicon_url` | Deleted in MV3 when it is a web address (`//...` or parseable URL). | Firefox's MV3 schema takes only a file in the add-on there and rejects the manifest otherwise. Firefox shows the add-on's icon instead. | `transformManifest` | `a9d5aeb` |
| `author` | An object becomes its `email` string, or is deleted if it has none. | Chrome accepts `{"email": ...}`; Firefox wants a string and refuses the manifest. | `transformManifest` | `a9d5aeb` |
| `commands[].suggested_key` | A string becomes `{ default: <string> }`. Each chord Firefox would refuse is removed for its platform; an emptied `suggested_key` is deleted. The command stays. | One invalid shortcut makes Firefox refuse the manifest. Users can bind it in about:addons. See [Shortcuts](#shortcuts). | `transformManifest` | `5ef7a71` |
| `content_scripts[].js` | The shim file is put first in every entry that has scripts and isn't `world: "MAIN"`. | Isolated-world scripts need the shim before the extension's code. MAIN-world scripts run in the page, where extension APIs don't exist. | `transformManifest` | `5ef7a71` |
| `content_scripts` (bridge) | Two entries are prepended for the `externally_connectable` sites: an isolated relay and a `world: "MAIN"` script that provides `chrome.runtime.sendMessage`, both `document_start` and `all_frames`. | Firefox gives web pages no `chrome.runtime`. | `applyOAuthBridge` | `4964200` |
| `externally_connectable` | Deleted once the bridge is wired. Kept with `--no-oauth-bridge`, or when there is no background to receive. | Firefox doesn't support the key. | `applyOAuthBridge` | `4964200` |
| `background.service_worker` | Becomes `background.scripts`: `[shim, ...hoisted importScripts targets, ...webpack chunks, worker]` (chunks go after the worker without the shim). A module worker becomes `{ scripts: [shim, worker], type: "module" }` with nothing hoisted. | Firefox has no extension service workers and runs backgrounds as event pages, where `importScripts()` doesn't exist. | `wireBackground` | `80cda35` |
| `background.scripts` | Shim prepended; the bridge receiver inserted right after it. A `service_worker` next to existing `scripts` is deleted. | A manifest that already lists scripts was written with Firefox in mind; Firefox prefers `scripts` anyway. | `wireBackground`, `wireReceiver` | `80cda35`, `4964200` |
| `background.page` | Left alone in the manifest; the shim and receiver go into the HTML instead. | | `injectShimIntoHtmlPages`, `wireReceiver` | `80cda35`, `4964200` |
| `icons` | Set to a generated `icon-48/128/256/512.png` set when the manifest declares none (and no action icon). A name the extension already ships gets `-<n>` appended. | Firefox shows a generic puzzle piece otherwise. | `synthesizePlaceholderIcons` | `bf53fd0`, `731da1a` |
| `action.default_icon`, `browser_action.default_icon`, `page_action.default_icon`, the sidebar's `default_icon` | Set to the same generated set in that case. | Same. | `synthesizePlaceholderIcons` | `bf53fd0`; page action and sidebar `91fc132` |
| `content_security_policy.sandbox` (MV3), `sandbox.content_security_policy` (MV2) | Set to Chrome's default sandbox policy, `sandbox allow-scripts allow-forms allow-popups allow-modals; script-src 'self' 'unsafe-inline' 'unsafe-eval'; child-src 'self';`, when `sandbox.pages` is listed and no sandbox policy is. An explicit policy, and an MV3 string `content_security_policy` (which Chrome refuses too), are left alone. MV2 uses the `sandbox` key because Firefox takes only a string at the top level there. | Without a sandbox policy Firefox applies `script-src 'self'` to sandbox pages, so `eval` and inline scripts fail where Chrome's default allows them (Zotero's translators, `4ab5141`). | `transformManifest` (`lacksSandboxCsp`) | `4ab5141` |
| `sandbox.pages` | Gains `lavaduct-pac.html` for an add-on whose code uses `proxy.settings`, with Chrome's default sandbox policy above when the manifest has none. | The `proxy.settings` emulation runs PAC scripts there, the only kind of add-on page where Firefox lets code be compiled. Firefox supports manifest sandbox pages from 154 on. See [[Firefox Quirks]] F13. | `writePacSandbox`, `src/convert.ts` | `d41cded` |
| `content_security_policy.extension_pages` (MV3, missing) | Set to Chrome's MV3 default, `script-src 'self'; object-src 'self';`, when an MV3 manifest has none. Reported as auto-fixed. | Firefox's own default adds `upgrade-insecure-requests`, which sends the add-on's `http://` requests to other hosts as https. See [[Firefox Quirks]] B12. | `transformManifest` (`lacksExtensionPagesCsp`) | `84661ba` |
| `content_security_policy.extension_pages` (MV3, localhost) | `http(s)://localhost` and `http(s)://127.0.0.1` sources (any port or path) are removed from script-src and worker-src; other directives are kept. Reported as auto-fixed, with the removed sources named. | Chrome accepts them (a packed extension never loads from them); Firefox drops the whole policy for a signed or unsigned install, `'wasm-unsafe-eval'` included. See [[Firefox Quirks]] B13. | `transformManifest` (`splitLocalhostSources`) | `3a32c9e` |
| Every CSP string (MV3 `extension_pages` and `sandbox`, MV2's string and `sandbox.content_security_policy`) | A wildcard host followed by a path (`http://*/api/test`) gets the scheme's default port: `http://*:80/api/test`. 80 for `http` and `ws`, 443 for `https` and `wss`. | Firefox drops such a source and accepts it with a port; a source without a port already means the default port, so it matches the same URLs. See [[Firefox Quirks]] K5. | `mapManifestCsps` (`withWildcardHostPorts`) | `0ef0348` |
| `omnibox.keyword` | Whitespace, colons and leading `?` removed; `omnibox` deleted when nothing is left. A `__MSG_` keyword is kept. Reported as auto-fixed. | Firefox refuses the whole add-on over such a keyword; Chrome takes any non-empty one. See [[Firefox Quirks]] B14. | `transformManifest` (`firefoxOmniboxKeyword`) | `d66251f` |
| `commands` (reserved names) | `_execute_action`, `_execute_browser_action` and `_execute_page_action` removed unless the manifest has `action`, `browser_action` or `page_action` respectively; any other name starting with `_` removed except `_execute_sidebar_action`. Reported as auto-fixed. | Chrome ignores them; Firefox binds them as ordinary commands that can take the action's shortcut. See [[Firefox Quirks]] B15. | `transformManifest` (`commandsChromeIgnores`) | `850e636` |

Kept as written, on purpose: `manifest_version` (no MV2/MV3 conversion), `name`, `description`, `default_locale`, `content_security_policy` apart from the sandbox default, the MV3 default, wildcard host ports and localhost sources above, `action`/`browser_action`/`page_action`, `options_ui`, `devtools_page`, `chrome_url_overrides.newtab`, `sandbox.pages` apart from the PAC page, a non-empty `declarative_net_request`, `oauth2`, `content_scripts[].world: "MAIN"` (Firefox 128+), an author's `sidebar_action`, and `chrome_settings_overrides.search_provider.search_url` and `suggest_url`. Firefox refuses a search URL that isn't `https` (or localhost), which Chrome accepts; lavaduct can't know whether the server speaks https, so the analyzer blocks on it instead of rewriting it (`6046f96`).

Staging also rewrites what Firefox reads beside the manifest: locale catalogs Firefox can't parse become plain JSON, locale folders without a catalog are left out, and each manifest path is respelled the way its file is named on disk. See [[Input Handling]] and [[Firefox Quirks]] B17, B18 and B20.

---

## Permissions

`analyzeManifest()` looks up every permission in `FIREFOX_PERMISSION_SUPPORT`, skipping host patterns and anything not in the table:

- `null` (Firefox doesn't know it) puts the token in `permissionsToRemove`. The issue is a `warning`, or an `info` tagged shimmed when the token is in `SHIMMED_PERMISSIONS` (`debugger`, `favicon`, `identity.email`, `offscreen`, `sidePanel`). Both are `autoFixed`, so neither blocks. The Chrome manifest's permissions still reach the shim as `declaredPermissions`, so `permissions.contains` can answer for a removed one instead of letting Firefox throw on the unknown name ([[Runtime Shim]], `d809d50`).
- A release newer than `--min-firefox` keeps the token and warns that older releases ignore it.

`transformManifest()` then redistributes what is left between the two lists:

- `INSTALL_TIME_PERMISSIONS` (`alarms`, `contextMenus`, `declarativeNetRequest`, `declarativeNetRequestWithHostAccess`, `dns`, `identity`, `storage`, `unlimitedStorage`) move from `optional_permissions` to `permissions`. Firefox grants them only at install and ignores them in the optional list (`PermissionNoPrompt` in its schema; `declarativeNetRequest` is a plain permission there that Firefox reads from `permissions` only), so `permissions.request()` for one of them throws. Each entry's value says whether Firefox prompts for it at install: only `declarativeNetRequest` does, so its analyzer note says the user is asked at install rather than promising no prompt (`e719c3b`). browser-compat-data still lists `contextMenus` as optional, which is why this list is kept by hand.
- `OPTIONAL_ONLY_PERMISSIONS` (`userScripts`) move the other way. Firefox only grants it at runtime.

Host patterns among the API permissions are kept unless `matchPatternError()` rejects them. A rejected `chrome://favicon/` is reported as shimmed, since the shim serves those URLs. Valid patterns in MV3 `permissions` stay where they are with a warning that Firefox ignores them there.

`declarativeNetRequestWithHostAccess` passes through: Firefox 113 knows it. (viaduct-cli has to swap it for `declarativeNetRequest` because Safari doesn't.)

### Match patterns

`matchPatternError()` checks a pattern against Firefox's `MatchPatternRestricted` grammar: `<all_urls>`, or `scheme://host/path` with scheme `http`, `https`, `ws`, `wss`, `ftp`, `file` or `*`, a host that is `*`, `*.domain` or a plain name (empty only for `file`), and a path starting with `/`. Chrome's port wildcard (`host:*`) isn't in that grammar, but a Firefox pattern without a port already matches every port, so `withoutPortWildcard()` drops `:*` wherever patterns appear (content scripts, host permissions, MV2 origins, web-accessible `matches`) and the analyzer reports it as auto-fixed (`1d3fc44`). A concrete port passes the grammar, but `portIssue()` warns that Firefox compares the port as part of the host name and never matches such a pattern. Nothing removes it, so `--strict` blocks on it.

---

## Versions

`toFirefoxVersion(raw)` walks the dot-separated parts of the Chrome version:

- each part keeps its leading digits, with leading zeros stripped (`01` becomes `1`);
- the first part with anything after its digits ends the version, so `1.2.3-beta.1` becomes `1.2.3` and not a `1.2.3.1` that would sort above the final release;
- at most four parts;
- a part longer than nine digits is clamped to `999999999`;
- no leading number at all gives `0.0.0`.

`--addon-version` bypasses this and must already match (`ADDON_VERSION_RE` in `cli.ts`). AMO's fourth-component bump for changed contents happens later, in `convert.ts` and `sign/amo.ts`, and rewrites the staged `manifest.json` before repacking.

## Manifest versions

lavaduct never converts MV2 to MV3 or back; Firefox runs both. A few steps branch on `manifest_version`:

| Behavior | MV2 | MV3 |
|---|---|---|
| `webRequestBlocking` added with `webRequest` | no | yes |
| Where debugger and frame host patterns go | `permissions` | `host_permissions` |
| Redirect files in `web_accessible_resources` | string entry | `{ resources, matches: ["<all_urls>"] }` |
| Remote search `favicon_url` removed | no | yes |
| Host pattern in `permissions` warned about | no | yes |
| `host_permissions` gate (Firefox 127) | no | yes |

A missing `manifest_version` counts as 2 in `manifest.ts` and `dnr.ts`, but as 3 in `oauth-bridge.ts` (`grantFramePermissions`, the CSP note) and in the `manifestVersion` that `--analyze`, the report and the `Loaded "..." (MV3)` line show (`convert.ts`). Chrome refuses a manifest without the key, so this only shows up on broken input.

## Shortcuts

Firefox refuses a manifest containing a `suggested_key` it can't parse (`ShortcutUtils.validate`). `shortcutError()` copies its rules for the `default`, `mac`, `linux` and `windows` chords (Firefox leaves `chromeos`, `android` and `ios` alone):

- modifiers are `Alt`, `Ctrl`, `Command`, `MacCtrl` and `Shift`, where `Ctrl` and `Command` are the same modifier;
- at least one of Ctrl, Alt, Command or MacCtrl, unless the key is F1 to F12; Shift alone isn't enough;
- at most two modifiers, without repeating one;
- the key is A to Z, 0 to 9, `Comma`, `Period`, `Home`, `End`, `PageUp`, `PageDown`, `Space`, `Insert`, `Delete`, an arrow, or F1 to F12; F13 to F19 can only be assigned by the user;
- media keys (`MediaNextTrack`, `MediaPlayPause`, `MediaPrevTrack`, `MediaStop`) are allowed alone.

Unlike viaduct-cli, there is no cap on the number of commands with shortcuts.

---

## DNR rule files (`manifest/dnr.ts`)

`applyDnr(stageDir, manifest)` reads every `declarative_net_request.rule_resources` file in the staged add-on, rewrites the rules Firefox would treat differently, and returns `{ notes, staticRules }`. `buildAddon()` prints each note as a warning. It was written in `df9b28b`; `09b12c0` added data-URL redirects, IPv6 brackets and the static rule pref.

### Per-rule edits (`adaptRule()`)

| Rule shape | Action | Why |
|---|---|---|
| Condition uses `responseHeaders`, `excludedResponseHeaders`, `topDomains` or `excludedTopDomains` | Rule removed | Firefox ignores unknown keys in static rules, so the rule would match more than it does in Chrome. |
| `domains` / `excludedDomains` | Renamed to `initiatorDomains` / `excludedInitiatorDomains` | Firefox only knows the new names; with the old ones the rule loses its scope. |
| Both spellings in one rule | Rule removed | Chrome refuses such a rule too. |
| `webbundle` or `webtransport` in `resourceTypes` / `excludedResourceTypes` | Type removed; a rule whose `resourceTypes` held only those is removed | Firefox rejects a rule listing them and never makes those requests. An emptied `resourceTypes` would match every type. |
| Bare IPv6 address in a domain list (`::1`) | Bracketed (`[::1]`) | Firefox wants the URL form and refuses the rule otherwise. |
| Upper-case letters in a domain (`Example.com`) | Lower-cased | Chrome lower-cases domains; Firefox's `canonicalDomain` refuses the rule and silently drops it from the ruleset (`f5e012f`). The shim does the same for rules added at runtime (`d873092`). |
| A domain that is no host name (`a@b`, `x y`, a partial IP such as `1.2.3`) | Entry left out; a rule whose `requestDomains` or `initiatorDomains` held only such entries is removed | Chrome never matches such an entry; Firefox refuses the rule with "Invalid domain". An emptied positive list would make the rule match everywhere. `inertDomain` is the same check the shim uses for runtime rules (`50da451`). See [[Firefox Quirks]] I12. (`0ab7cf8`) |
| `regexFilter` that JavaScript's `RegExp` can't compile (with `i` unless `isUrlFilterCaseSensitive`) | Rule removed | Chrome compiles RE2, Firefox JavaScript regex. RE2-only syntax such as `(?i)` would be dropped silently by Firefox. |
| Redirect to a `data:` URL | Bytes written to `lavaduct-dnr-redirects/<sha256-16>.<ext>`, rule redirects with `extensionPath` | Firefox refuses `data:` redirect targets (bug 1622986) and drops the rule; ad blockers use them for stand-in scripts, images and video. The extension comes from the MIME type so Firefox serves a script as JavaScript. |

Rules are kept in order. Each removed rule is named in the note (first ten, then a count).

`modifyHeaders` rules pass through. Firefox applies them, so the Safari engine's reason for stripping them doesn't apply.

### File handling

- `resolveInside()` keeps every path inside the staged folder. The path comes from an untrusted manifest and the sanitized rules are written back to it, so an escaping path would be an arbitrary file overwrite. A leading `/` means the add-on root, as in Firefox. An escaping path is left untouched with a note.
- Firefox reads rule files with a strict JSON parser and Chrome tolerates comments and trailing commas. A file that only parses with `parseJsonc()` is rewritten as plain JSON even if no rule changed.
- A missing `path`, a missing file, invalid JSON or a non-array each produce a note and are skipped.

### Limits

After rewriting, `applyDnr()` replays Firefox's start-up over the enabled rulesets, in manifest order, with the defaults from `ExtensionDNRLimits.sys.mjs`:

| Limit | Value | Effect in Firefox |
|---|---|---|
| Enabled static rulesets | 20 (`MAX_ENABLED_STATIC_RULESETS`) | The rest are ignored. |
| Static rules across enabled rulesets | 30,000 (`GUARANTEED_MINIMUM_STATIC_RULES`) | A ruleset that would overflow is skipped whole; later ones still get their turn. |
| Regex rules | 1,000 (`MAX_REGEX_RULES`) | Same, for `regexFilter` rules. |

Chrome guarantees the same 30,000 but lets an extension borrow from a shared pool up to 330,000 (`CHROME_STATIC_RULE_LIMIT`), and ad blockers' default lists need it. Firefox has no pool; the per-add-on quota is the pref `extensions.dnr.guaranteed_minimum_static_rules`. `staticRules` (all rulesets, enabled or not) goes back to `convert.ts`, and when it exceeds 30,000 every install route writes the pref as 330,000 to the profile's `user.js` (`raiseRuleLimit()`, `09b12c0`). See [[Install and Profiles]].

Rules the extension adds at runtime through `updateDynamicRules` and `updateSessionRules` never pass through this file. The shim adapts them instead, and leaves out the ones it can't fix (a `data:` redirect included, since nothing can write a file at runtime), because Firefox refuses the whole call over one bad rule ([[Runtime Shim]]).

---

## Compatibility data

Three files decide what Firefox supports and what lavaduct does about it.

### `scripts/gen-compat.mjs` and `compat-generated.ts`

`npm run gen-compat` writes `src/manifest/compat-generated.ts` from `@mdn/browser-compat-data` (a dev dependency, `^8.1.7`; the checked-in file was generated from 8.1.7). The script was added in `fda9450`. It produces two tables:

- `FIREFOX_API_SUPPORT`: for each namespace in Chrome's API reference (hard-coded in `CHROME_NAMESPACES`, dated 2026-09-11, plus `browserAction` and `pageAction`) and each callable member or constant that Chrome supports, the first Firefox desktop release that has it, or `null`.
- `FIREFOX_PERMISSION_SUPPORT`: the same for every permission in Chrome's permission list (`CHROME_PERMISSIONS`, dated 2026-09-09, plus `webRequestAuthProvider`), checked in both `permissions` and `optional_permissions`.

Details that matter when the data looks wrong:

- Flagged and prefixed statements are ignored. A feature counts only if one statement is current (no `version_removed`); the earliest release among its statements is then used.
- `≤50` is read as 50. `preview` counts as unsupported.
- Chrome's `contextMenus` is filed under Firefox's name `menus`; `findNamespace()` follows `alternative_name` to find it, and members inherit the canonical statement when they have no alias of their own.
- PascalCase keys are types and are skipped.
- `CHROME_MEMBERS_NOT_IN_BCD` lists members Chrome documents that browser-compat-data lacks (`identity.getAuthToken`, `sidePanel.close`, `tabs.createSplit`, ...). Each was checked against Firefox's API schemas and is recorded as `null`.

The output depends only on the inputs. After a dependency bump, regenerate and review the diff. Don't edit the generated file by hand.

### `compat-data.ts`

The hand-kept decisions on top of the generated tables (`fda9450`). The analyzer and the transform both import it, so the report and the output agree.

| Export | Contents |
|---|---|
| `compareFirefoxVersions(a, b)` | Dotted-version compare that follows Firefox's version comparator: a part with letters sorts before the same number without them, so `161.0a1` and `160.0b3` come before `161.0` and `160.0` (`d99ce9a`). |
| `INSTALL_TIME_PERMISSIONS`, `OPTIONAL_ONLY_PERMISSIONS` | The list moves described above. |
| `SHIMMED_PERMISSIONS` | Permissions Firefox lacks that the shim keeps working. |
| `UNSUPPORTED_PERMISSIONS` | Every permission with `null` support, mapped to advice from `PERMISSION_NOTES` or a generic sentence. Derived, not hand-listed. |
| `UNSUPPORTED_APIS` | The analyzer's source-scan table, built by `buildApiTable()`. See [[Analyzer]]. |

`buildApiTable()` turns the generated API data into scan entries:

- an API Firefox lacks becomes a `warning`, with advice from `API_FIXES`, unless its parent namespace is already missing (the namespace entry covers it);
- an API Firefox gained after 109, its first MV3 release (`OLDEST_TRACKED_FIREFOX`), becomes a `warning` with `since`, skipped when it isn't newer than its parent namespace;
- anything in `SHIMMED_APIS` (or under `debugger`, `offscreen`, `sidePanel`) becomes an `info` marked shimmed;
- `DEFINED_BUT_LIMITED` holds APIs browser-compat-data calls unsupported but Firefox's schemas define, so calling them doesn't throw (`tabs.onReplaced`, `notifications.onButtonClicked`, ...);
- `HAND_NOTES` adds what the data can't express: `identity.launchWebAuthFlow`'s different redirect URL, `proxy.settings`' different config shape, and `getContexts()` with `"OFFSCREEN_DOCUMENT"`;
- a key that prefixes another API name gets a trailing `\b` (`apiKey()`), so `chrome.management.uninstall` doesn't fire on `management.uninstallSelf`.

To teach lavaduct about a new gap: if browser-compat-data has it, bump the dependency and regenerate; otherwise add the member to `CHROME_MEMBERS_NOT_IN_BCD`, or a note to `HAND_NOTES` or `DEFINED_BUT_LIMITED`. Advice text goes in `PERMISSION_NOTES` or `API_FIXES`.

Design doc drift: `docs/design.md` calls the generator `scripts/gen-compat.ts` (it is `.mjs`) and describes four outcomes per entry, "native, shimmed, stripped, or blocking". The code has no blocking outcome: unsupported permissions are stripped, and unsupported APIs are warnings or shimmed infos.

---

## Related pages

- [[Analyzer]]: the issues and the `--analyze` preview of these changes.
- [[Input Handling]]: `collectReferencedPaths()`, staging and the CRX key.
- [[Runtime Shim]]: what the stripped `sidePanel`, `offscreen`, `debugger` and identity permissions fall back on.
- [[OAuth Bridge]]: the `externally_connectable` replacement and frame grants.
- [[Conversion Pipeline]]: where these steps sit in a run.
- [[CLI Reference]]: `--min-firefox`, `--addon-version`, `--platforms`, `--data-collection`, `--panel-query`, `--no-shim`, `--no-oauth-bridge`.

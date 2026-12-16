# Analyzer

The analyzer reads a Chrome extension and lists what Firefox will refuse, ignore or run differently. Each finding is an issue with a severity. It runs at the start of every conversion, where errors stop the run, and on its own with `--analyze`, which prints the issues and a preview of the manifest changes without writing an add-on.

Two functions produce the issues:

| Function | File | Looks at |
|---|---|---|
| `analyzeManifest(m, { minFirefox })` | `src/manifest/manifest.ts` | The parsed manifest: match patterns, permissions, version gates, Chrome-only keys, CSP, background, side panel, shortcuts, icons. Also returns `permissionsToRemove`, which the transform uses. |
| `scanExtension(extPath, manifest, { minFirefox })` | `src/analyze/analyze.ts` | Files on disk: missing icons and referenced files, `_locales` consistency, and a scan of every `.js`, `.mjs`, `.html` and `.css` file for Chrome APIs and patterns that break in Firefox. |

`issuesOf()` in `src/convert.ts` concatenates the two. Both run on the extracted input before staging, so the shim, bridge and other files the conversion adds never produce false hits. `issuesOf()` passes `generateShim` and `oauthBridge` along, so under `--no-shim` the emulated APIs, permissions, favicon and newtab issues become warnings without the `[shimmed]` tag, and under `--no-oauth-bridge` the `externally_connectable` issue warns (`27702cd`, `test/analyze-no-shim-not-shimmed.test.js`). The rendering lives in `src/analyze/report.ts`.

The analyzer only reports. [[Manifest Transform]] makes the changes, and several issues exist to tell you a change was made.

## History

The analyzer came over from viaduct-cli in `18321aa`. `27a71a2` retargeted it at Firefox: every message was rewritten, and Safari-only checks were deleted, including the PNG-only icon rule (Firefox renders SVG icons), the blocking-webRequest warnings (Firefox honors blocking webRequest, see the test "a blocking-webRequest ad blocker converts without a blocking issue"), and the Safari 18 `tabs.connect` bug. `e4aad3e` dropped the iOS checks. The manifest checks were rewritten for Firefox in `5ef7a71`, `a9d5aeb` added the manifest values Firefox refuses outright, and `64632d6` made the API scan skip gates the minimum Firefox already meets.

---

## The issue model

```ts
// src/types.ts
type Severity = "error" | "warning" | "info";

interface Issue {
  severity: Severity;
  category: string;    // "api", "manifest", "permission", "content_scripts", "background",
                       // "ui", "icons", "i18n", "resources"; "amo"/"amo-validation" from signing
  message: string;
  file?: string;       // "manifest.json" or a path relative to the extension root
  line?: number;       // 1-based, for source hits
  fix?: string;
  autoFixed?: boolean; // the conversion handles it
  shimmed?: boolean;   // the runtime shim emulates it, so the call won't throw
}
```

### Severity and the blocking gate

One function decides what blocks, so the terminal verdict, the report and the exit code always agree (`report.ts`):

```ts
export function countBlocking(issues: Issue[], strict = false): number {
  return issues.filter(
    (i) => !i.autoFixed && (i.severity === "error" || (strict && i.severity === "warning"))
  ).length;
}
```

| Severity | Meaning | Blocks? |
|---|---|---|
| `error` | Firefox refuses to load the add-on, or AMO validation rejects it. | Yes, unless `--force`. An `autoFixed` error never blocks. |
| `warning` | Something degrades or behaves differently, but the add-on loads. | Only with `--strict`, and never when `autoFixed`. |
| `info` | Background information, often about something the conversion already handled. | No. |

Because an error stops the whole conversion, a check only uses `error` when Firefox would really refuse the add-on. In the current code that is: a content-script match pattern Firefox can't parse, a declared icon or manifest-referenced file missing from the package, and the three `_locales` problems. Everything the transform fixes is `autoFixed`, so it reads as a warning or info but can't block.

### `[auto-fixed]` and `[shimmed]`

- `autoFixed`: the conversion takes care of it, such as a removed `key`, a rewritten version, or a shortcut Firefox would refuse. It also takes the issue out of the blocking count.
- `shimmed`: Firefox lacks the API or permission, but the [[Runtime Shim]] or [[OAuth Bridge]] emulates it.

The counts are disjoint: an issue that is both counts as shimmed (`printIssues()`, `buildReportMarkdown()` and the JSON payload all use `if (i.shimmed) shimmed++; else if (i.autoFixed) autoFixed++;`), and the `[shimmed]` badge wins in the terminal.

---

## Manifest checks (`analyzeManifest`)

`before(v)` is true when `--min-firefox` (default `153.0`) is older than `v`. Commit is where the Firefox version of the check landed.

| Check | Severity | Auto-fixed / shimmed | Why | Commit |
|---|---|---|---|---|
| Content-script `matches` or `exclude_matches` pattern Firefox can't parse (`matchPatternError`) | error | | Firefox refuses the whole manifest over one bad pattern. Nothing removes it, so it blocks. | `18321aa`, `5ef7a71` |
| Chrome's port wildcard (`host:*`) in any pattern list | info | auto-fixed | The transform drops `:*`, since a Firefox pattern without a port matches every port; content scripts no longer block on it, and host permissions keep their access. | `1d3fc44` |
| Valid pattern with a port (`portIssue`), in content scripts, host permissions or API permissions | warning | | Firefox compares the port as part of the host and never matches. Not removed, so `--strict` blocks on it. | `5ef7a71` |
| `content_scripts[].world: "MAIN"` below Firefox 128 | warning | | Older releases run it in the isolated world. | `5ef7a71` |
| Host or optional host permission pattern Firefox can't parse | warning | auto-fixed | Firefox grants nothing through it; the transform removes it. | `5ef7a71` |
| Permission Firefox doesn't know (`FIREFOX_PERMISSION_SUPPORT` is `null`) | warning, or info when shimmed | auto-fixed; shimmed for `debugger`, `favicon`, `identity.email`, `offscreen`, `sidePanel` | Stripped from the manifest. The fix text comes from `UNSUPPORTED_PERMISSIONS`. | `5ef7a71` |
| Permission newer than `--min-firefox` | warning | | Older releases ignore it, so the API is missing there. | `5ef7a71` |
| Install-time permission in `optional_permissions` | warning | auto-fixed | Moved to `permissions`; `permissions.request()` for it throws in Firefox. For `declarativeNetRequest` the note says Firefox asks for it at install. | `5ef7a71`, `e719c3b` |
| `userScripts` in `permissions` | warning | auto-fixed | Moved to `optional_permissions`; the API stays unavailable until the user allows it. | `5ef7a71` |
| Host pattern in `permissions`/`optional_permissions` Firefox can't grant | warning, or info for `chrome://favicon` | auto-fixed; shimmed for favicon | Removed. | `5ef7a71` |
| Valid host pattern in MV3 `permissions` | warning | | MV3 ignores it there; move it to `host_permissions`. | `5ef7a71` |
| Key gates (`KEY_GATES`): module background (112), MV3 `host_permissions` granted at install (127), `optional_host_permissions` (128), `sandbox.pages` (154) | warning | | Each only when `--min-firefox` is older. With the default 153, `sandbox` always warns. | `5ef7a71` |
| `sandbox.pages` without a sandbox CSP | info | auto-fixed | Firefox applies `script-src 'self'` to sandbox pages without one, so Chrome's default sandbox policy is written ([[Manifest Transform]]). | `4ab5141` |
| `chrome_settings_overrides.search_provider` `search_url` or `suggest_url` that isn't `https` or localhost (a `__MSG_` value is skipped, since Firefox checks the localized one) | error | | Firefox refuses the whole add-on; Chrome accepts `http`. lavaduct can't know whether the server speaks https, so nothing rewrites it. | `6046f96` |
| `key`, `update_url`, `minimum_chrome_version` present | info | auto-fixed | Removed. | `5ef7a71` |
| `version` missing | warning | auto-fixed | Packed as `0.0.0` unless `--addon-version`. | `5ef7a71` |
| `version` not a Firefox version | info (digits and dots only) or warning | auto-fixed | Shows the `toFirefoxVersion()` result. | `5ef7a71` |
| CSP `script-src`/`script-src-elem` allows remote origins (`*`, `http(s):`, `//`, `ws(s):`, `*:`, or a bare host name) | warning | | Firefox refuses remote scripts in MV3, and AMO's policies forbid remote code. Only `extension_pages` (or the MV2 string) is read; the sandbox policy is ignored on purpose. | `18321aa` |
| `background.service_worker` without `scripts` or `page` | info | auto-fixed | Runs as an event page, which has a DOM and `window`, so worker-detection code may branch differently. | `5ef7a71` |
| `side_panel` present | info | auto-fixed | Says whether it becomes a sidebar, is replaced by the author's `sidebar_action`, or (no `default_path`) yields none. | `5ef7a71` |
| `incognito: "split"` | warning | auto-fixed | Firefox would treat it as `not_allowed`; removed. | `5ef7a71` |
| `use_dynamic_url` in `web_accessible_resources` | info | auto-fixed | Removed; an entry left with neither `matches` nor `extension_ids` is dropped, since Firefox refuses it. | `5ef7a71`, `55bb262` |
| `web_accessible_resources` matches Firefox refuses | info | auto-fixed | The whole manifest would be refused; the pattern is removed. | `a9d5aeb` |
| Chrome extension IDs in `web_accessible_resources` `extension_ids` | info | auto-fixed | Firefox refuses an ID that isn't a `{GUID}` or `name@domain`; they are removed, and an entry left matching nothing is dropped. | `405f4d2` |
| MV3 search engine `favicon_url` is a web address | info | auto-fixed | Same, for Firefox's MV3 schema. | `a9d5aeb` |
| `author` is an object | info | auto-fixed | Turned into a string. | `a9d5aeb` |
| `externally_connectable.matches` | info | shimmed | Relayed by the page bridge; `runtime.connect` ports never connect. | `5ef7a71` |
| `externally_connectable.ids` (other than `*`) | warning | | The shim keeps other add-ons out and lets a listed extension through only when lavaduct converted it too, since its Firefox build has another ID. Under `--no-shim` the warning says any add-on may message this one (`test/analyze-external-ids-claim.test.js`). | `5ef7a71`, `1c577a3` |
| `nativeMessaging` permission | warning | | Firefox reads host manifests from its own locations and they must name the add-on ID. The fix text points at `--install`/`--native-hosts`. | `5ef7a71`, `3207f90` |
| Shortcut Firefox would refuse (`analyzeCommands`) | warning | auto-fixed | One per platform chord. The chord is removed, the command kept. | `5ef7a71` |
| `chrome_url_overrides` other than `newtab` | warning | auto-fixed | Firefox only lets add-ons replace the new tab page and refuses the whole add-on over the others, so they are removed. | `5ef7a71`, `053f6e1` |
| No `icons` and no action icon | info | auto-fixed | Placeholder icons are generated ([[Input Handling]]). | `5ef7a71`; `b1e5190` |
| No `icons`, but the action declares some | info | | Firefox's add-ons manager shows a generic icon for the add-on; nothing is generated (`test/analyze-placeholder-icons-claim.test.js`). | `b1e5190` |
| A wildcard CSP host followed by a path | info | auto-fixed | The default port is written after it ([[Firefox Quirks]] K5). | `0ef0348` |
| MV3 without an `extension_pages` CSP | info | auto-fixed | Chrome's default is written, since Firefox's upgrades http requests (B12). | `84661ba` |
| `localhost` or `127.0.0.1` in an MV3 `extension_pages` script-src or worker-src | info | auto-fixed | Removed, instead of being reported as a remote origin; the report names the sources (B13). | `3a32c9e` |
| Omnibox keyword with whitespace, a colon or a leading `?` | info | auto-fixed | Rewritten (B14). | `d66251f` |
| Commands Chrome ignores (`_`-names, action commands without their action) | info | auto-fixed | Removed (B15). | `850e636` |

## Source checks (`scanExtension`)

### Disk checks

| Check | Severity | Why | Commit |
|---|---|---|---|
| Icon in `icons` or an action's `default_icon` missing from the package | error | Firefox shows a blank icon and AMO validation rejects the package. | `27a71a2` |
| File referenced by `content_scripts` `js`/`css`, `background.scripts`/`service_worker`/`page`, a `default_popup`, `side_panel.default_path`, `options_page`, `options_ui.page`, `devtools_page` or `sandbox.pages` missing (after cutting `#fragment` and `?query`) | error | The script or page never runs, and AMO rejects the package. | `18321aa` |
| `_locales/` present without `default_locale` | error | Firefox refuses to load the add-on. | `27a71a2` |
| `default_locale` without `_locales/<locale>/messages.json`, or that file isn't valid JSON (lenient parse) | error | The load fails. | `27a71a2` |
| `__MSG_key__` in `name` or `description` not found in the default locale | error | Manifest fields are localized from `default_locale` only. `resolveI18nStringStrict()` checks just that locale, so a key present only in `en` still fails; the lenient resolver used for naming the output would hide it. | `27a71a2` |

### File scan

`walkFiles()` visits each file once. It skips `node_modules`, `.git`, `staged_extension` (lavaduct's own output) and `__MACOSX`, follows symlinks that stay inside the input, skips those whose target lies outside it (staging never ships one; `a431c47`), and tracks real paths to break cycles. HTML and CSS are only read for the once-per-extension checks and are skipped once those have fired.

| Check | Files | Severity | Why | Commit |
|---|---|---|---|---|
| `chrome://favicon` or `_favicon/` (`FAVICON_RE`) | all | info, shimmed | The shim serves those URLs for `<img>` and fetch, not for CSS. Once per extension. | `27a71a2` |
| Hardcoded `chrome-extension://<32 a-p chars>` (`HARDCODED_EXT_URL_RE`) | all | warning | Firefox gives every install a random UUID, so the Chrome ID never resolves. Only the literal ID form matches, not a URL built from a variable. Once per extension. | `27a71a2` |
| Link to a `chrome://` page other than favicon and newtab (`CHROME_PAGE_URL_RE`) | all | warning | Add-ons can't open `chrome://` pages in Firefox. The bare `chrome://` prefix in restricted-URL checks has no host and doesn't match. The fix suggests `commands.openShortcutSettings()` (Firefox 137+) for shortcut links. Once per extension. | `27a71a2` |
| `"chrome://newtab"` as a quoted literal (`NEW_TAB_URL_RE`) | JS | info, shimmed | The shim drops the URL from `tabs.create`, `tabs.update` and `windows.create`, which refuse `chrome://` URLs, so Firefox opens its new tab page. Once per extension. | `64632d6` |
| `world: "MAIN"` or `ExecutionWorld.MAIN` in code (`MAIN_WORLD_RE`) | JS | warning | Only when `--min-firefox` is below 128. Once per extension. | `27a71a2` |
| `chrome.*` or `browser.*` API from `UNSUPPORTED_APIS` | JS | per entry | See below. One issue per API per file, at the first hit. | `fda9450`, `64632d6` |
| User-agent Chrome-version sniff (`UA_CHROME_SNIFF_RE`: `Chrome/`, `Chromium/`, `Chrom(e\|ium)`) | JS | warning | Firefox's UA has no Chrome token, so the match comes back empty. | `27a71a2` |
| `setTimeout`/`setInterval` in a file whose path contains `background` or `service-worker` | JS | warning | Firefox's event page unloads when idle and drops pending timers. Only for MV3 or an MV2 background with `persistent: false`; an MV2 persistent page never unloads in Firefox (`f0d3fc8`, `test/analyze-timer-persistent-background.test.js`). | `27a71a2` |
| `importScripts()` in the manifest's classic service worker | JS | info when every call is static (hoisted); info when a dynamic call is webpack's chunk loader; warning for any other dynamic call, including a forwarded URL that doesn't come down to one literal; warning for `importScripts` reached through `bind`, an alias or `self["importScripts"]` | The worker becomes `background.scripts`, where `importScripts` doesn't exist. Calls are classified by `importScriptsCalls()`, the converter's own classifier: calls by name, through `call` or `apply`, and through a function forwarding its arguments to `importScripts.apply` (Closure's safe importScripts in Google Dictionary), which count as static when each URL comes down to one string literal (`10f7338`). Arguments are cut with the converter's balanced scanner, so `importScripts(o.p+o.u(t))` isn't cut at the first `)`. A bound or aliased `importScripts` can't be found or hoisted, so the scripts it loads won't run (`IS_INDIRECT_RE`; `3f95131`, `test/analyze-importscripts-indirect.test.js`). Module workers and other workers are left alone. | `18321aa`, `27a71a2`, `3f95131`, `10f7338` |

### The API table

`UNSUPPORTED_APIS` is built from browser-compat-data by `buildApiTable()` in `compat-data.ts` ([[Manifest Transform]] describes how). For the scan:

- Plain keys are found with `indexOf`, and a `chrome.` key also matches `browser.`, since webextension-polyfill code writes `browser.*`. Keys with a `\b` (added where one API name prefixes another, such as `chrome.management.uninstall\b`) are compiled to a regex with the same prefix widening.
- An entry with `since` is skipped when `--min-firefox` is at least that release (`64632d6`). Without this, every extension using `tabGroups` would warn even when the minimum is already 139 or later.
- A more specific hit suppresses its namespace: `chrome.identity.getAuthToken` hides a separate `chrome.identity` hit in the same file.
- Shimmed entries (`chrome.debugger`, `chrome.offscreen`, `chrome.sidePanel`, `chrome.declarativeContent`, the identity token APIs, `declarativeNetRequest.setExtensionActionOptions` from `c5272d0`) are `info` with `shimmed: true`; missing APIs are warnings; `HAND_NOTES` adds `identity.launchWebAuthFlow` (info), `proxy.settings` (info, shimmed, with the old warning as its `--no-shim` text; `d41cded`) and `OFFSCREEN_DOCUMENT` (info, shimmed). The last matches both the string and `runtime.ContextType.OFFSCREEN_DOCUMENT`, which the shim adds to Firefox's enum (`bcd1f15`, `831c314`). `declarativeContent` counts as shimmed only with its permission in the Chrome manifest (`e3ea558`).

The scan is substring-based and doesn't parse JavaScript, so it can hit on comments and strings, and a bundle that aliases `chrome` (`const c = chrome; c.tabGroups`) is missed.

---

## Output

### Terminal

`printIssues(issues, strict)` prints to stdout, grouped error, warning, info. Each line shows the category, `file:line`, the badge, the message and the fix (prefixed `fix:` unless auto-fixed). A tally follows, then, when `strict` is passed (as `--analyze` does), the verdict:

```
Convertible: no blocking issues.
3 blocking issue(s) (--strict: warnings count as blocking).
```

`--analyze` then lists "Manifest changes the converter would apply". Progress lines (`›`, `✓`, `!`, `✗`) go to stderr (`util.ts`), so stdout carries only the report.

### What the preview is built from

`analyzeExtension()` in `convert.ts` runs the real `buildAddon()` into a scratch directory with a silent logger, then diffs the original manifest against the built one with `summarizeManifestChanges()`. The preview is therefore the actual output, not a prediction. It covers: dropped Chrome-only keys, the version change, permissions moved between lists (`04ae2d4`, so a move isn't reported as a removal), removed and added permissions and host patterns, the gecko block, `gecko_android`, the service worker conversion, the sidebar mapping, `incognito`, `use_dynamic_url`, and scripts added ahead of the content scripts. It is deliberately not a full diff: the `author`, `favicon_url`, `web_accessible_resources` match and shortcut fixes don't appear in it, though each has its own issue.

### JSON (`--analyze --json`)

One object on stdout, built in `analyzeOnly()` (`cli.ts`):

```json
{
  "name": "Panel Helper",
  "appName": "PanelHelper",
  "addonId": "eimadpbcbfnmbkopoojfekhnkhdbieeh.1a2b3c4d@lavaduct",
  "version": "1.2",
  "manifestVersion": 3,
  "platforms": "desktop",
  "counts": { "error": 0, "warning": 1, "info": 3 },
  "autoFixed": 2,
  "shimmed": 1,
  "blocking": 0,
  "convertible": true,
  "removedPermissions": ["sidePanel"],
  "manifestChanges": [
    "Removed permission(s): `sidePanel`.",
    "Set `browser_specific_settings.gecko`: id `eimadpbcbfnmbkopoojfekhnkhdbieeh.1a2b3c4d@lavaduct`, strict_min_version `153.0`.",
    "Mapped `side_panel` to `sidebar_action` → `panel.html` (not opened on install)."
  ],
  "issues": [
    {
      "severity": "info",
      "category": "permission",
      "message": "Permission \"sidePanel\" is removed (Firefox doesn't know it), but the shim keeps the feature working.",
      "file": "manifest.json",
      "fix": "The side panel's page becomes Firefox's sidebar ...",
      "autoFixed": true,
      "shimmed": true
    }
  ]
}
```

The `issues` array is shortened here.

- `version` is the extension's own version, before conversion.
- `blocking` is `countBlocking(issues, strict)`, and `convertible` is `blocking === 0`, the same gate a conversion uses.
- `removedPermissions` is `permissionsToRemove`: tokens stripped because Firefox doesn't know them. Moves between lists aren't in it.
- If extraction or the manifest fails, the output is still JSON: `{ "error": "<message>", "convertible": false }`, exit 1.
- `--json` without `--analyze` is a usage error (exit 2), and so is `--json` with several inputs.

`docs/design.md` names this payload, with the progress lines and exit codes, as the contract the apps depend on.

### Report files

`--report <file>` (only with `--analyze`, single input) writes the JSON payload with `--json`, otherwise the Markdown from `buildReportMarkdown()`. A file that can't be written fails the analysis with `✗ Could not write report …` and exit `1`.

### Notes from the build

Some issues only the build can find. They reach `--analyze --json`, `--report` and `CONVERSION_REPORT.md` alongside the analyzer's own (`a550013`, `test/cli-analyze-build-notes.test.js`):

- DNR (`category: "dnr"`): warnings for rules or rulesets Firefox won't load, auto-fixed infos for renames, redirect files and domain entries left out ([[Manifest Transform]]).
- Files the manifest names that staging couldn't copy (`category: "staging"`, warning).
- Manifest paths respelled to the file's case on disk (info, auto-fixed; `31559d6`).
- Text files of 5 MiB or more (`.js`, `.mjs`, `.jsm`, `.html`, `.htm`, `.json`, `.properties`, `.ftl`, `.dtd`), which AMO's validator refuses (`category: "amo"`, warning; `acc9489`). The amo route stops before uploading over them, `--force` or not ([[AMO Signing]]).

Under `--strict` a conversion fails after the build when one of these is a warning, as `--analyze` would.

A conversion always writes `CONVERSION_REPORT.md` into the output directory (`writeReportFile()`). The Markdown has a title, a status line that uses the same blocking count (and wording under `--strict`) as the terminal, version, manifest version, platforms and per-severity counts, then "Removed permissions", "Manifest changes", and the grouped issues tagged `_(shimmed, handled at runtime)_` or `_(auto-fixed)_`. The title's name and each issue's message and fix are Markdown-escaped, since they quote the extension's own strings (`__MSG_name__`, `<all_urls>`, `*://*/*`), which would otherwise render as emphasis or HTML or, in a crafted manifest, as links (`30ec8df`, `test/report-markdown-escape.test.js`). When AMO rejects a submission, its validation messages (category `amo-validation`, with AMO's own severities) and errors (category `amo`) are appended and the report is written again ([[AMO Signing]]).

### Exit codes

`--analyze` exits 1 when anything blocks (or the input can't be read), 0 otherwise. A conversion with blocking issues and no `--force` prints the issues and `<n> blocking error(s). Re-run with --force to convert anyway.`, writes nothing to the output directory, and exits 1. In a batch the exit code is 1 if any input failed. See [[CLI Reference]].

---

## Known gaps

- The scan reads the raw extracted input, including files staging later drops (`_metadata/`, test folders that aren't excluded), so issues can point at files that don't ship.
- In `--analyze` output the version is the original one, while `CONVERSION_REPORT.md` from a conversion shows the converted version.

## Related

- [[Manifest Transform]]: the changes the preview shows, and the compat tables.
- [[Runtime Shim]]: what backs each shimmed issue.
- [[Firefox Quirks]]: the Firefox behaviors these checks guard against.
- [[CLI Reference]]: `--analyze`, `--json`, `--report`, `--strict`, `--force`, `--min-firefox`.
- [[Limitations and FAQ]]: what can't be converted at all.

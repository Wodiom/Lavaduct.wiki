# Conversion Pipeline

`src/convert.ts` is the orchestrator. `convert(opts)` runs one conversion from input to installed add-on, and `analyzeExtension(opts)` runs the analysis and build half of it for `--analyze`. Both arrived with the command line in `7420683`. There is no plugin system and no reordering at runtime: the stages below are the order of the statements in `convert.ts`, and most of that order is forced by data one stage produces and a later one reads.

The work is split into three functions:

- `load()` extracts the input and reads its identity.
- `buildAddon()` stages the extension and turns it into a Firefox add-on, ending with the final `manifest.json` on disk. `convert()` and `analyzeExtension()` both call it, which is why the `--analyze` preview always matches what a conversion writes.
- `convert()` wraps these with the blocking gate, route planning, the report, packing, signing and installing.

Everything runs inside `try/finally` around a `mkdtemp` scratch directory (`scratchDir()`), and SIGINT/SIGTERM remove it before exiting `130`. The staged add-on is not in scratch: it goes in `<output>/staged_extension/`, because the temporary route makes Firefox load the add-on from that folder and it has to outlive the run.

## Flow

```mermaid
flowchart TD
  A["load()<br/>extractExtension, loadManifest,<br/>resolveI18nString, deriveChromeId"] --> B["issuesOf()<br/>analyzeManifest + scanExtension"]
  B --> C{"countBlocking > 0<br/>and no --force?"}
  C -- yes --> X1["print issues, exit 1<br/>(nothing written)"]
  C -- no --> D["deriveAddonId"]
  D --> E["planRoute()<br/>route, Firefox, profile"]
  E -- "throws: no Firefox, too old,<br/>unsigned on release,<br/>temporary + --no-launch" --> X2["exit 1"]
  E --> F{"input and output<br/>overlap?"}
  F -- yes --> X3["exit 1"]
  F -- no --> G["--clean, mkdir output"]
  G --> H["buildAddon()<br/>stage, rewrite, shim, transform,<br/>DNR, bridge, background, icons,<br/>sourcemaps, writeManifest"]
  H --> I["writeReportFile<br/>CONVERSION_REPORT.md"]
  I --> J["pack: zipDirectory → Name.xpi<br/>(+ Name.zip with --zip)"]
  J --> K["registerNativeHosts<br/>(nativeMessaging, with --install<br/>or --native-hosts)"]
  K --> L{"route planned?"}
  L -- no --> Z1["done: unsigned .xpi"]
  L -- amo --> M["signWithAmo<br/>Name-signed.xpi"]
  M -- "pending / rejected" --> X4["exit 1"]
  M --> N{"--install?"}
  L -- "unsigned / temporary" --> N
  N -- no --> Z2["done: signed .xpi"]
  N -- yes --> O["installTemporarily / installHeadless /<br/>installByPrompt"]
  O --> P["recordInstall (not temporary)<br/>--verify: waitForAddon"]
  P --> Z3["done"]
```

`--analyze` runs `load()`, `issuesOf()`, `deriveAddonId` and `buildAddon()` on a scratch copy, then stops. It skips the gate, route planning, the output directory and everything after.

## Stages, in execution order

### 1. Extract and identify (`load`)

`info("Extracting <file> …")` is printed first; it is one of the three lines the apps turn into a progress phase (see [Progress lines](#progress-lines)).

- `extractExtension` (`src/input/extract.ts`) uses a directory in place, or detects a zip or CRX by its leading bytes and extracts it into `<scratch>/extension` with the zip reader in `src/zip/read.ts`. lavaduct replaced the `ditto`/`unzip` calls viaduct-cli used, because those are macOS tools and lavaduct runs on Windows and Linux too (`bf53fd0`). For a CRX, the public key from the header goes into `manifest.key` when the manifest has none. Chrome Web Store manifests ship without `key`, and the next step needs it. URL inputs were already downloaded by `cli.ts` before `convert()` runs.
- `loadManifest` parses `manifest.json` leniently: comments, trailing commas and a BOM are tolerated, as Chrome's own loader allows.
- `resolveI18nString` turns a `__MSG_name__` into the real name, used for logging, the output folder name and the add-on ID of a local input.
- `deriveChromeId` (`src/runtime/oauth-bridge.ts`) computes the Chrome extension ID from `manifest.key`. This has to happen here, on the untouched manifest, because `transformManifest` deletes `key` later. The ID feeds the derived add-on ID, the shim's favicon and backend-origin handling, and the page bridge.

`ok('Loaded "<name>" (MV<n>)')` follows.

### 2. Analyze (`issuesOf`)

`analyzeManifest` (`src/manifest/manifest.ts`) and `scanExtension` (`src/analyze/analyze.ts`) both work against `--min-firefox`, so an API Firefox gained before that version is not reported (`64632d6`). `analyzeManifest` also returns `permissionsToRemove`, which the transform reads later. Both read the compatibility tables in `src/manifest/compat-data.ts` and the generated `compat-generated.ts` (`fda9450`), so the report and the output can't disagree. See [[Analyzer]].

### 3. Blocking gate

`countBlocking(issues, opts.strict)` counts `error` issues, plus `warning` issues under `--strict`, leaving out anything `autoFixed`. If the count is above zero and `--force` is absent, `convert()` prints the issues and `<n> blocking error(s). Re-run with --force to convert anyway.`, then returns with `success: false`. Nothing has been written to the output directory. `--force` skips the gate entirely.

### 4. Add-on ID

`opts.addonId ?? deriveAddonId(...)` (`src/sign/addon-id.ts`, `1167358`). The derived form is `<chromeId>.<salt>@lavaduct`. Without a key, the stem is a hash of the extension name written in the Chrome ID's alphabet (letters `a` to `p`). The salt is created once per user in the state directory. A damaged salt file throws rather than silently minting new IDs, since every add-on already installed or on AMO is tied to the old ones. See [[AMO Signing]].

### 5. Plan the route (`planRoute`)

Before any file is written, `planRoute` decides how the add-on will get into Firefox, so a missing Firefox or profile fails at once instead of after a minute of staging and packing.

- Without `--install`, only signing has anything to do. The plan has a route only for `--sign amo`, or `--sign auto` with credentials set. Otherwise it is empty and the run ends at the unsigned `.xpi`. `--sign unsigned` and `--sign temporary` have no effect without `--install`.
- With `--install`, it resolves the Firefox (`findFirefox(--firefox)`) and calls `chooseRoute`. That picks `amo` when credentials are set, then `unsigned` when the install's `MOZ_REQUIRE_SIGNING` is false, then `temporary`. `--headless` with `--sign auto` goes straight to `temporary` (`47bb614`), because a windowless Firefox can't show an install prompt.
- It throws when Firefox is older than `--min-firefox` (Firefox would refuse the add-on; `--platforms android` skips this check), when the route is `temporary` and `--no-launch` is set, or when a forced `unsigned` meets a release or beta build.
- The profile is `--profile` if given. Otherwise the temporary route uses the dedicated `lavaduct` profile (`dedicatedProfile`), so the user's own profile never gets remote debugging turned on, and the other routes use the install's default profile.

See [[Install and Profiles]].

### 6. Output directory and overlap guard

The output directory is `--output`, or `./<Name>_Firefox` where `<Name>` is the extension name composed to NFC and stripped to letters, combining marks, digits, `_` and `-` (with `_` appended to a Windows device name like `CON` or `COM1`). In a batch, a default folder an earlier input already used moves to `./<Name>_Firefox_<n>` (`claimedOutputs`).

Both paths go through `realPathOf`, which resolves the nearest existing ancestor with `realpathSync.native` and appends the rest, so a folder that doesn't exist yet still counts when it sits under a symlink (macOS `/tmp`) or is spelled in another case on a case-insensitive disk. The run stops if the input lives inside the output directory (staging and `--clean` would delete it) or the output is inside the input (a directory can't be copied into itself). An archive input is extracted to scratch, so it gets its own check: the run also stops when the archive would be overwritten by `<Name>.xpi` or `<Name>.zip`, lies inside `staged_extension/`, or lies in the output directory under `--clean`. An archive merely sitting in the output directory still converts. Only then does `--clean` delete the output directory, and `mkdirSync` create it.

### 7. Build the add-on (`buildAddon`)

`info("Staging clean extension assets …")` is printed first. Each sub-step mutates the staged tree or the manifest the next one reads.

| # | Step | Code | What it writes, and why it sits here |
|---|---|---|---|
| 7a | Stage | `stageExtension(extPath, stageDir, collectReferencedPaths(manifest))`, `src/input/stage.ts` | Recreates `staged_extension/` and copies the extension, minus dev files, store metadata and symlinks. Anything the manifest references is copied even when its name matches an exclusion. A referenced file that couldn't be staged is warned about, since it would 404 in Firefox. |
| 7b | Source rewrites | `applySourceRewrites`, `src/input/stage.ts` | Ten text rewrites over the staged sources, in dependency order (listed below). They run before the shim is written because the scheme rewrite would otherwise also change the `chrome-extension://` strings the shim carries on purpose. |
| 7c | Detect side panel and debugger | `derivePanelPage`, `derivePanelWindowQuery`, `usesDebugger`, `src/runtime/shim.ts` | Reads the staged code for a panel page passed to `chrome.sidePanel.setOptions` when the manifest declares no `side_panel` (`3207f90`), the query the extension uses for that page's standalone window (`--panel-query` overrides it), and any use of `chrome.debugger` (emulation `c372485`). Both the shim config and the transform consume these values. |
| 7d | Shim | `stageChromeManifest`, `writeShim`, `injectShimIntoHtmlPages` | First, when a staged script or `.wasm` names `manifest.json`, writes the input's manifest byte for byte as `lavaduct-chrome-manifest.json` and logs "Kept the manifest.json the extension shipped with, which its code reads back", so the add-on can read its own manifest as Chrome serves it ([[Firefox Quirks]] D10, `3570e02`). Then writes `lavaduct-compat-shim.js` from `src/runtime/firefox-compat-shim.js` (`d8947c5`) with a JSON config baked in, splicing in `debug-ring.js` for `--debug` and `cdp-emulation.js` when the debugger is emulated, and adds `<script src="/lavaduct-compat-shim.js">` as the first script of every HTML page. It runs before the transform because the transform prepends the shim's file name to every content script. `--no-shim` skips the whole step, the manifest copy included. |
| 7e | Transform | `transformManifest`, `src/manifest/manifest.ts` (`5ef7a71`) | Works on a deep copy. It deletes `key`, `update_url` and `minimum_chrome_version`; writes the gecko block (ID, `strict_min_version`, optional `gecko_android` and `data_collection_permissions`) and the version; removes `permissionsToRemove`; maps `side_panel` (or the derived panel page) to `sidebar_action`; adds the debugger emulation's permissions; and fixes values Firefox would refuse the whole add-on over (`a9d5aeb`). See [[Manifest Transform]]. |
| 7f | DNR | `applyDnr`, `src/manifest/dnr.ts` (`df9b28b`) | Rewrites static rulesets for Firefox: drops rules it can't evaluate, turns `data:` redirects into files (`09b12c0`), and notes rulesets Firefox's limits would skip. Returns the static rule count, which every install route uses to decide whether to raise the profile's rule limit. |
| 7g | Page bridge | `applyOAuthBridge`, `src/runtime/oauth-bridge.ts` (`4964200`) | Replaces `externally_connectable` with the page bridge, plus the frame grants for sites the add-on's own pages frame (`c9265c8`). With a classic service worker it adds `importScripts("/lavaduct-page-bridge-bg.js")` to the worker, so it has to run before 7h, which hoists that call. `--no-oauth-bridge` skips it. See [[OAuth Bridge]]. |
| 7h | Background | `wireBackground`, `src/runtime/shim.ts` (`80cda35`); then `rewriteHoistedBackgroundChecks` and `rewriteHoistedWindowAssignments`, `src/input/stage.ts` | Firefox has no background service worker, so `background.service_worker` becomes `background.scripts` in an event page, with the shim first and literal `importScripts` targets hoisted ahead of the worker, including calls through `call`, `apply` and forwarding functions (`10f7338`). A webpack worker's async chunks are listed too (`4473416`), only those it can reach when its pages' build shares the chunk names (`1986b1d`). A module worker keeps `type: "module"`. Once the hoisted scripts, chunks and a module worker's static imports (`backgroundModuleImports`) are known, the worker's "am I the background?" checks are corrected in them ([[Firefox Quirks]] A9; `b945d78`, `c42d4e4`, `ca799b8`) and its `window` assignments guarded in the hoisted scripts (A5, `b396dba`). |
| 7i | Icons | `synthesizePlaceholderIcons`, `src/input/icons.ts` | Writes solid-color PNGs when the manifest has no icons at all, so the add-on isn't a generic puzzle piece in the toolbar. |
| 7j | Sourcemaps | `stripDanglingSourcemaps` | Removes `//# sourceMappingURL=` comments whose `.map` file wasn't staged; otherwise Firefox's devtools report a missing map on every load. |
| 7k | Write manifest | `writeManifest(stageDir, out)` | The first time the final manifest reaches disk. |

The source rewrites in 7b, in the order `applySourceRewrites` runs them:

| Rewrite | What Firefox does that forces it | Commit |
|---|---|---|
| `rewriteRuntimeIdUrlMatchers` | `new RegExp(runtime.id + "/popup.html")` never matches: Firefox's `runtime.id` is the gecko ID, while URLs carry a per-install UUID. | `bf53fd0` (ported) |
| `rewriteExtensionOriginFromRuntimeId` | `` `chrome-extension://${runtime.id}` `` origin comparisons fail for the same reason, and become `new URL(<ns>.runtime.getURL("/")).origin`. MetaMask's popup timed out waiting for its background without it. | `bf53fd0` |
| `rewriteChromeSchemeLiterals` | `chrome-extension:` becomes `moz-extension:`, except concrete-host URLs, which are usually OAuth redirect URIs registered with a provider. | `bf53fd0` |
| `rewriteSelfPageExtensionUrls` | Whole-URL `` `chrome-extension://${id}/page.html` `` navigations become `runtime.getURL(...)`. | `bf53fd0` |
| `rewriteSelfUrlHosts` | Firefox has no `chrome-extension:` scheme, so a self URL built inside a larger template, or from an ID held in a variable, fails to load. Each `chrome-extension://${X}` is checked when it's built, and becomes the add-on's origin only when `X` is its own ID. | `9c4dd64`, `7bc5062` |
| `rewriteExtensionIdPlaceholderUrls` | Firefox substitutes `__MSG_@@extension_id__` but leaves the `chrome-extension:` scheme, so CSS fonts and images fail to load. | `bf53fd0` |
| `rewriteBackgroundContextChecks` | Bundles decide "am I the background?" by `typeof window === "undefined"`, and Firefox's event page has a `window`. | `bf53fd0` |
| `rewriteWorkerWindowAlias` | A worker's `self.window = self`, or `window` assigned through a bundler's name for the global, throws in the event page, where `window` is a getter-only accessor. | `eeb2c63`, `b396dba` |
| `guardAncestorOriginsAccess` | Firefox's popup is top level, so `location.ancestorOrigins[0]` is undefined and a trailing `.includes()` throws at load. | `bf53fd0` |
| `rewriteFunctionGlobalLookups` | lodash's `Function("return this")()` fallback runs in Firefox content scripts (where `self` is an Xray) and the content-script CSP refuses it. | `eeb2c63` |

[[Input Handling]] and [[Firefox Quirks]] go into each of these in detail.

`ok("Staged → <dir>")` follows, and `result.stagedPath` is set.

### 8. Report

`writeReportFile` writes `CONVERSION_REPORT.md` into the output directory: name, version, platforms, removed permissions, the manifest changes from `summarizeManifestChanges(original, built)`, and every issue. The AMO route rewrites it later if AMO rejects the add-on (adding AMO's validation messages) or signs a bumped version.

### 9. Pack

`pack(version)` zips `staged_extension/` into `<Name>.xpi` with `zipDirectory` (`src/zip/write.ts`, `bf53fd0`), copies it to `<Name>.zip` under `--zip`, and records the SHA-256. The writer sorts entries, uses fixed timestamps and writes no directory entries or permissions, so identical input packs identical bytes. That determinism is what lets the AMO signed-file cache, keyed by that hash, skip AMO on an unchanged re-run. `pack` is handed to `signWithAmo` so AMO can ask for a repack under a bumped fourth version component; each repack rewrites the staged manifest's `version` first.

### 10. Native messaging hosts

For an add-on whose built manifest asks for `nativeMessaging`, `registerNativeHosts` writes or extends a Firefox host manifest for each native app whose Chrome host manifest allows the extension. It runs when `--native-hosts` is set, or by default with `--install` (`b57f22f`, wired into the pipeline in `3207f90`). It sits before any install because Firefox reads host manifests when the add-on connects, which can be the moment it starts.

### 11. Stop here without a route

If `planRoute` returned nothing, the run prints the issues and ends with `success: true`. The CLI then explains how to install the `.xpi` by hand.

### 12. Sign through AMO

`info("Signing (<route>): <reason>")` names the route and why it was picked. For `amo`, `signWithAmo` (`src/sign/amo.ts`, `5c345ab`) uploads the add-on as unlisted, waits for the signature and writes `<Name>-signed.xpi`. There are three outcomes:

- `pending`: AMO hasn't signed within the wait. The run fails and the next identical run resumes polling instead of uploading again.
- `rejected`: AMO's messages are added to the issues, the report is rewritten, and the run fails.
- signed: `result.signedXpiPath` is set, and the installable file becomes the signed one.

A network or server error from AMO is thrown and fails the run. See [[AMO Signing]].

### 13. Install

Only when `planRoute` returned a target, meaning `--install` was given:

1. `sandboxProblem` warns when a snap or Flatpak Firefox can't read the file it needs (the staged folder for `temporary`, the `.xpi` otherwise).
2. The route runs:
   - `temporary`: `installTemporarily` reuses a Firefox an earlier temporary install started (`RdpSession.attach`), or quits Firefox if the profile is open (unless `--no-firefox-restart`), turns on the devtools server prefs in `user.js`, starts Firefox and loads the staged folder over the Remote Debugging Protocol (`2f42a38`). `--headless` goes to `installHeadless` instead, which uses WebDriver BiDi in a windowless Firefox and quits it.
   - `unsigned` and `amo`: `installByPrompt`. For `unsigned` it first sets `xpinstall.signatures.required = false` in `user.js` and restarts an open Firefox so the pref takes effect. Then `openXpiInFirefox` hands the `.xpi` to Firefox, which shows its install prompt. `--no-launch` stops before opening Firefox.
   - Every route raises `extensions.dnr.guaranteed_minimum_static_rules` when the add-on carries more than 30,000 static rules (`raiseRuleLimit`, `09b12c0`).
3. Errors thrown inside the install are caught and turn into a `failed` outcome rather than an exception.
4. An `installed` outcome records the install (`recordInstall`), except on the temporary route, whose add-on is gone at the next restart.
5. `--verify` polls `extensions.json` for 120 s (not for temporary installs, which Firefox never lists there).
6. A `failed` outcome sets `result.installFailed`.

See [[Install and Profiles]].

## Where each mode stops

| Mode | Runs | Writes | Ends with |
|---|---|---|---|
| `--analyze` | 1, 2, 4, 7 on a scratch copy | nothing in the output directory; `--report <file>` if given | exit `1` if blocking, else `0` |
| Blocked (no `--force`) | 1, 2, 3 | nothing | exit `1` |
| Default (no `--install`, no credentials) | 1 to 11 | `staged_extension/`, `CONVERSION_REPORT.md`, `<Name>.xpi` (and `.zip`) | unsigned `.xpi`, exit `0` |
| Credentials set, no `--install` | 1 to 12 | the above plus `<Name>-signed.xpi` | signed `.xpi`, exit `0` |
| `--install`, route `amo` | 1 to 13 | the above, `user.js` prefs if needed, install record | Firefox install prompt for the signed file |
| `--install`, route `unsigned` | 1 to 11, 13 | the above plus `xpinstall.signatures.required` in `user.js` | Firefox install prompt |
| `--install`, route `temporary` | 1 to 11, 13 | the above plus devtools prefs in `user.js` and the dedicated profile | add-on loaded until Firefox quits; keep `staged_extension/` in place |
| `--install --headless` | 1 to 11, 13 | as `temporary`, in a windowless Firefox | Firefox quits again; a load check |
| `--install --no-launch` | 1 to 13, stopping before Firefox starts | `.xpi` (signed for `amo`), `user.js` for `unsigned` | path to open by hand (`temporary` refuses this in step 5) |

## Errors and `--force`

| Failure | Where | Result | Exit |
|---|---|---|---|
| Missing input, bad download | `cli.ts`, before `convert()` | `✗` message | `1` |
| Unreadable archive or manifest, invalid salt file | thrown from `load()` / `deriveAddonId` | caught in `cli.ts` and printed | `1` |
| Blocking issues | step 3 | `success: false`, issues printed | `1` (`--force` bypasses) |
| No Firefox, Firefox too old, impossible forced route, temporary + `--no-launch` | thrown from `planRoute` | caught in `cli.ts` | `1` |
| Input/output overlap, or the output would overwrite or `--clean` away the input archive | step 6 | `success: false` | `1` |
| AMO pending or rejected | step 12 | `success: false`; the unsigned `.xpi` is already on disk | `1` |
| AMO unreachable or server error | thrown from `signWithAmo` | caught in `cli.ts` | `1` |
| Install failed, `--verify` timed out | step 13 | `success: true`, `installFailed: true`; the CLI prints `Done:` and the artifact paths, then exits non-zero | `1` |

`--force` affects only step 3. It doesn't turn off AMO's validation, the overlap guard or any route check. `--strict` widens what step 3 counts.

In a batch each input goes through `convert()` separately. A thrown error or `success: false` marks that input failed, and the next one starts.

<a id="progress-lines"></a>
## Progress lines

The apps (the Lavaduct app, and Viaduct for Mac up to 1.5) map three stderr lines to phases (`docs/design.md`, "Used by the Viaduct app"): `Extracting ` (unpacking, step 1), and `Loaded "` or `Staging clean` (converting, steps 1 and 7). They set the install phase themselves. These strings, `✗`-prefixed errors, the exit codes and the `staged_extension/` folder name (`STAGE_DIR`) are a contract; change them only on purpose and say so in the release notes.

> Contract gap: `docs/design.md` says `<dir>/staged_extension/manifest.json` "exists exactly when the conversion succeeded". `stageExtension` recreates the folder only when step 7 runs, so a run that stops earlier (blocking gate, failed route planning, overlap guard) leaves an older run's `staged_extension/manifest.json` in place. A run that stops after step 7 (AMO pending or rejected) has a fresh one but exits `1`.

## See also

[[Architecture]] · [[CLI Reference]] · [[Input Handling]] · [[Manifest Transform]] · [[Analyzer]] · [[Runtime Shim]] · [[OAuth Bridge]] · [[AMO Signing]] · [[Install and Profiles]]

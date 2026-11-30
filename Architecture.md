# Architecture

This is the contributor overview: how lavaduct is put together, which rules the code follows, how it is built, and who else depends on its internals. The stage-by-stage walk through a conversion is on [[Conversion Pipeline]]. Everything here was checked against `src/` as it is now. Where `docs/design.md` (the original design, `34b1991`) or `AGENTS.md` has drifted from the code, the code wins and the drift is noted.

## What lavaduct is

lavaduct is a command-line tool that turns a Chrome extension into a Firefox add-on and gets it into Firefox. It takes a `.zip`, `.crx`, `.xpi`, an unpacked directory, a Chrome Web Store link or a direct download link. It extracts the extension, reports what Firefox will refuse, stages a clean copy, rewrites the sources and the manifest for Firefox, prepends a runtime shim for the `chrome.*` APIs Firefox lacks, and packs an `.xpi`. Then it signs it through AMO, installs it unsigned into a Firefox build that allows that, or loads it temporarily through Firefox's devtools server.

It stands on its own as a CLI and is the engine of the Lavaduct app (Windows, Linux, macOS); see [How the apps run lavaduct](#how-the-apps-run-lavaduct). Viaduct for Mac up to 1.5 ran it through viaduct (`@magicelk235/viaduct` 2.x), a thin umbrella that routed `--browser safari` to aqueduct and `--browser firefox` to lavaduct. lavaduct began as a port: `18321aa` copied viaduct-cli's input handling, manifest parser, analyzer and shim wiring, and the following commits adapted each one to Firefox. Fixes to those shared parts in viaduct's Safari converter (aqueduct from 1.18.1 to 1.18.3, back in viaduct since 3.0) still have to be ported by hand.

## Tech stack

| Aspect | Choice |
|---|---|
| Language | TypeScript compiled to ESM (`"type": "module"`, `module: NodeNext`, target ES2022) |
| Runtime dependencies | None. Dev dependencies only: `typescript`, `@types/node`, and `@mdn/browser-compat-data` for `scripts/gen-compat.mjs` |
| Node | `>=22.13`, for the global `WebSocket` (WebDriver BiDi, `src/firefox/bidi.ts`) and `node:sqlite` (reading `storage.local` back out of a profile, `src/firefox/storage.ts`) |
| Platforms | macOS, Windows, Linux, including snap and Flatpak Firefox. No `os` restriction in `package.json` |
| Package | `@wodiom/lavaduct` (published as `@magicelk235/lavaduct` up to 0.1.6), PolyForm-Shield-1.0.0 |
| Binary | `lavaduct` → `dist/cli.js`; published `files` are `dist` and `README.md` |

lavaduct has no runtime dependencies because the apps run it on the Node they bundle with nothing else installed: Viaduct up to 1.5 runs it from `@magicelk235/viaduct` 2.x, which installs it next to itself and keeps a copy of `dist/` as a fallback, the Lavaduct app installs the package alone from npm, and `lavaduct-persist` bundles the modules it imports into one file. So zip reading and writing (`node:zlib`), the AMO JWT (`node:crypto`), the devtools protocol (`node:net`), BiDi (global `WebSocket`), Snappy and SpiderMonkey structured-clone decoding are all written in-tree.

## Source layout

The code is grouped by pipeline concern, with the orchestrator and shared leaves at the `src/` root. Each file below has the commit that created it.

```
src/
├── cli.ts              argv + config parsing, validation, standalone modes, batch loop → convert()
├── convert.ts          the orchestrator: load, analyze, gate, plan route, build, report, pack, sign, install
├── types.ts            Manifest, Issue/Severity, ConvertOptions, ConvertResult, Platforms, SignRoute
├── util.ts             run() (spawnSync wrapper), which(), stderr logging, moveInto()
├── paths.ts            TEMPLATE_DIR, RUNTIME_DIR, PACKAGE_ROOT, resolved from paths.ts itself
├── name.ts             every identifier carrying the tool's name
├── state.ts            per-user state and cache dirs, atomic JSON read/write
├── input/              get the extension onto disk and stage it
├── zip/                zip reader and deterministic writer
├── manifest/           parse, analyze and transform the manifest; DNR; compat tables
├── analyze/            source scan and report
├── runtime/            the shim, its controller, the page bridge
├── templates/          page-bridge and frame-grant scripts copied into the add-on
├── sign/               AMO credentials, JWT, add-on IDs, signing
└── firefox/            find Firefox and profiles, launch, install, RDP, BiDi, read profile storage
    └── platform/       everything OS-specific about finding and driving Firefox
```

### Root

| File | Role | Since |
|---|---|---|
| `cli.ts` | Entry point (`#!/usr/bin/env node`). `parseArgs` in strict mode, `applyConfig` overlay of `lavaduct.config.json`, flag validation (exit `2`), the standalone modes (`--doctor`, `--list`, `--uninstall`, `--logs`), the `--analyze` printer, URL downloads, the batch loop and the result summary. See [[CLI Reference]]. | `7420683` |
| `convert.ts` | `convert()`, `analyzeExtension()`, and the helpers they share: `load`, `issuesOf`, `buildAddon`, `planRoute`, `chooseRoute`, the three install functions, `sandboxProblem`, `raiseRuleLimit`. Owns the blocking gate, the overlap guard and `STAGE_DIR = "staged_extension"`. | `7420683` |
| `types.ts` | Shared types only. `ConvertOptions` doubles as the documentation of every pipeline knob. | `18321aa` |
| `util.ts` | `run(cmd, args)` returns `{code, stdout, stderr}`, never throws on a non-zero exit, and maps a missing binary to code 127. `which()` resolves a command against `PATH` and `PATHEXT` without spawning `which`/`where`. `info`/`ok`/`warn`/`fail` all write to stderr. `moveInto()` is unused inside lavaduct but `lavaduct-persist` imports it. | `18321aa` |
| `paths.ts` | Asset locations relative to the compiled `paths.js` at the `dist/` root. Only `cli.ts`, `runtime/shim.ts` and `runtime/oauth-bridge.ts` import it. Nothing `lavaduct-persist` bundles may reach it: `test/persist-imports-skip-paths.test.js` walks the built import graph from every module persist imports and fails with the chain (`147ccf8`). | `18321aa` |
| `name.ts` | `NAME = "lavaduct"`, `ENV_PREFIX = "LAVADUCT"`, `ADDON_ID_SUFFIX`, `CONFIG_FILE`, `DEDICATED_PROFILE`. Renaming the tool is this file plus `package.json` (`78ae9b9`). | `18321aa` |
| `state.ts` | `stateDir()` and `cacheDir()` per OS, with `LAVADUCT_STATE_DIR`/`LAVADUCT_CACHE_DIR` overrides; `readState`/`writeState` (temp file plus rename). | `18321aa` |

### `input/`

| File | Role | Since |
|---|---|---|
| `download.ts` | `downloadExtension`: Web Store ID extraction, the `clients2` CRX endpoint with a `prodversion` retry, redirects, size and time caps, rejecting HTML error pages. | `18321aa` |
| `extract.ts` | `extractExtension`: magic-byte sniffing, CRX2/CRX3 header parsing, zip extraction, finding the manifest root, injecting the CRX public key as `manifest.key`. | `18321aa` |
| `stage.ts` | `stageExtension` copies the extension minus dev files and symlinks. `applySourceRewrites` runs the nine source rewrites. Also `stripDanglingSourcemaps` and `walkScripts`. | `18321aa` |
| `icons.ts` | `synthesizePlaceholderIcons`: solid-color PNGs (own PNG encoder over `node:zlib`) when the manifest has no icons. | `18321aa` |

### `zip/`

| File | Role | Since |
|---|---|---|
| `read.ts` | `listZip`, `readZipEntry`, `extractZip`. Handles zip64 and `omni.ja`, which puts its central directory at the front of the file. Replaces viaduct-cli's `ditto`/`unzip`. | `bf53fd0` |
| `write.ts` | `zipDirectory`: sorted entries, fixed 1980 timestamps, no directory entries, deflate level 9 or stored. The output depends only on paths and bytes. | `bf53fd0` |

### `manifest/`

| File | Role | Since |
|---|---|---|
| `manifest.ts` | `parseJsonc` (comments, trailing commas, BOM), `loadManifest`, `resolveI18nString`, `analyzeManifest`, `collectReferencedPaths`, `transformManifest`, `writeManifest`, `DEFAULT_MIN_FIREFOX = "153.0"`, `toFirefoxVersion`. | `18321aa`, Firefox version `5ef7a71` |
| `compat-data.ts` | Hand-kept decisions over the generated table: shimmed and unsupported permissions, API notes, `compareFirefoxVersions`. | `18321aa` |
| `compat-generated.ts` | Generated by `npm run gen-compat` from `@mdn/browser-compat-data`: the first Firefox release with each Chrome API and permission, or `null`. Don't edit it by hand. | `fda9450` |
| `dnr.ts` | `applyDnr`: adapts static DNR rulesets to Firefox's conditions and limits, turns `data:` redirects into files, exports the rule-limit constants. | `18321aa`, Firefox `df9b28b` |

### `analyze/`

| File | Role | Since |
|---|---|---|
| `analyze.ts` | `scanExtension`: walks JS and HTML for `chrome.*` use Firefox lacks at `--min-firefox`. | `18321aa`, Firefox `27a71a2` |
| `report.ts` | `countBlocking` (the gate), `printIssues`, `summarizeManifestChanges`, `buildReportMarkdown`, `writeReportFile` (`CONVERSION_REPORT.md`). | `18321aa` |

### `runtime/`

| File | Role | Since |
|---|---|---|
| `shim.ts` | The shim's controller. `writeShim` composes the shim from the files below with a JSON config. `injectShimIntoHtmlPages`, `wireBackground` (service worker to event page), `derivePanelPage`, `derivePanelWindowQuery`, `usesDebugger`, `backendHosts`, `workerChunkGlobal`, and the `importScripts` hoisting that relies on `js-scan.ts`. | `18321aa` |
| `js-scan.ts` | The small JS lexer: `walkCode`, `matchBalanced`, `matchBalancedBrace`, `literalStarts`. Imports nothing, so `input/stage.ts` can use it without pulling in `shim.ts` and `paths.ts`. Moved out of `shim.ts` after 0.1.4's `stage.ts` started importing it from there. | `147ccf8` |
| `firefox-compat-shim.js` | The shim itself, plain JavaScript, about 2,000 lines. Ships inside every converted add-on. | `d8947c5` |
| `cdp-emulation.js` | `chrome.debugger` emulated on `scripting`, `tabs`, `webNavigation` and `webRequest`, about 2,100 lines. Spliced into the shim only for add-ons that use the debugger. | `c372485` |
| `debug-ring.js` | The `--debug` ring buffer logger, spliced in only for `--debug` builds. | `18321aa` |
| `oauth-bridge.ts` | `deriveChromeId`, `framedSites`, `applyOAuthBridge`: replaces `externally_connectable` with the page bridge and wires the frame grants. | `18321aa`, Firefox `4964200` |

See [[Runtime Shim]] and [[OAuth Bridge]].

### `templates/`

`applyOAuthBridge` stages the three page-bridge files as `lavaduct-page-bridge.js`, `lavaduct-page-bridge-cs.js` and `lavaduct-page-bridge-bg.js`, filling in the Chrome ID (`__EXTENSION_ID__`) and a per-add-on channel name. The three frame files are never staged on their own: they are spliced into the matching bridge file at a marker only when the add-on's pages frame a bridged site, so a bridge without frames carries none of their code.

| File | Role | Since |
|---|---|---|
| `page-bridge.js` | Page-world `chrome.runtime.sendMessage` on `externally_connectable` sites. | `18321aa` |
| `page-bridge-cs.js` | Isolated-world relay from the page to the background over a port. | `18321aa` |
| `page-bridge-bg.js` | Background receiver that feeds the extension's `onMessageExternal` listeners, which Firefox only fires for other add-ons. | `4964200` |
| `frame-grants-bg.js` | Spliced into the background receiver. Extends a site's `frame-ancestors` grant for the Chrome origin to this add-on, for frames its own pages load. | `c9265c8` |
| `frame-view-cs.js`, `frame-view-page.js` | Spliced into the relay and the page script. Inside such a frame, show the parent to the page as the Chrome origin. | `c9265c8` |

### `sign/`

| File | Role | Since |
|---|---|---|
| `credentials.ts` | `resolveAmoCredentials`: flags, `LAVADUCT_AMO_*`, `WEB_EXT_API_*`, then config, with key and secret always from one source. | `1167358` |
| `jwt.ts` | `amoJwt`: HS256 over `node:crypto`, `exp` 300 s after `iat`. | `1167358` |
| `addon-id.ts` | `isAmoAddonId`, `deriveAddonId` and the per-user salt. | `1167358` |
| `amo.ts` | `signWithAmo` (upload, poll, version bump, resume, signed-file cache), `checkAmoCredentials`, `removeSignedCache`. | `5c345ab` |

See [[AMO Signing]].

### `firefox/`

| File | Role | Since |
|---|---|---|
| `locate.ts` | `findFirefoxInstalls`, `selectFirefox` (channel names and aliases, or a path). | `9cb841b` |
| `appconstants.ts` | Reads `MOZ_REQUIRE_SIGNING`, the channel and version from `AppConstants.sys.mjs` inside `omni.ja`. This decides whether the unsigned route can work. | `9cb841b` |
| `profiles.ts` | `profiles.ini`/`installs.ini` parsing, `resolveProfile`, `profileInUse`, `dedicatedProfile`. | `9cb841b` |
| `cityhash.ts` | CityHash64 v1.0, bit-exact, because `installs.ini` names each install by this hash of its directory. | `9cb841b` |
| `extensions-json.ts` | `readInstalledAddons` from a profile's `extensions.json`. | `9cb841b` |
| `launch.ts` | `launchFirefox` (the one place a long-lived process is spawned), `quitFirefoxForProfile`, `openXpiInFirefox`, `openProfileInFirefox`, `waitForSettledFirefox`. | `872b4b4` |
| `install.ts` | `user.js` prefs (`allowUnsignedInProfile`, `enableDebuggerServerInProfile`, `raiseStaticRuleLimitInProfile`), `waitForAddon`, install records. | `872b4b4` |
| `rdp.ts` | Firefox Remote Debugging Protocol client over `node:net`: socket address choice, `RdpSession.start`/`attach`, `installTemporaryAddon`. | `e070759` |
| `bidi.ts` | WebDriver BiDi over the global `WebSocket`, used by `--headless` and `--uninstall`. | `872b4b4` |
| `native-hosts.ts` | `registerNativeHosts`/`unregisterNativeHosts`: Firefox host manifests derived from Chrome's. | `b57f22f` |
| `storage.ts` | `readDebugLog`: copies a profile's `storage.local` IndexedDB aside and reads it with `node:sqlite`. | `f4af135` |
| `idb-key.ts`, `snappy.ts`, `structured-clone.ts` | IndexedDB key encoding, Snappy (raw and framed), SpiderMonkey structured clone, the decoders behind `--logs`. | `02452dd` |
| `platform/index.ts` | The `Platform` interface and `platform`, picked by `process.platform`. | `9cb841b` |
| `platform/darwin.ts`, `win32.ts`, `linux.ts` | Install discovery, profile roots, lock holders, launch arguments per OS (registry and process command lines on Windows; snap, Flatpak and XDG on Linux). | `9cb841b` |
| `platform/shared.ts` | `pathKey`, `realPath`, symlink locks, process liveness and age. | `9cb841b` |

See [[Install and Profiles]].

### Outside `src/`

| Path | Role |
|---|---|
| `scripts/build.mjs` | The build (below). |
| `scripts/gen-compat.mjs` | Writes `src/manifest/compat-generated.ts` (`fda9450`). |
| `test/` | `node --test` suite, one file per behavior; see [[Testing and Debugging]]. |
| `docs/design.md` | The original design. Its "Used by the Viaduct app" section is a contract (see below). |
| `.github/workflows/` | `test.yml` (macOS, Windows, Ubuntu with Firefox Nightly) and `publish.yml` (npm on a published GitHub Release) (`f9b5a22`). |

> Design drift: `docs/design.md` names the generator `scripts/gen-compat.ts` and says it fills the columns of `compat-data.ts`. It is `scripts/gen-compat.mjs`, and it writes a separate `compat-generated.ts` that `compat-data.ts` imports.

## Invariants

These are the conventions the code relies on. Breaking one tends to fail quietly, in someone else's converted add-on.

**No runtime dependencies.** `package.json` has no `dependencies`. Anything new has to come from the Node standard library or be written in-tree. The apps run the package without installing anything beside it (see [Tech stack](#tech-stack)), so a dependency would break them.

**The shim never throws at top level.** The shim is prepended to the background scripts, every content script and every extension page, so a throw at its top level kills the script it shares an evaluation with: a dead popup, content script or background. The config literal is assigned inside its own `try` (`try { CONFIG = __SHIM_CONFIG_JSON__ || {}; } catch (e) {}`), and every `install*()` call at the bottom of `firefox-compat-shim.js` sits in its own `try`, logging to the debug trace on failure. A new block follows the same pattern.

**The shim only fills gaps.** Firefox implements most of `chrome.*`. The shim defines a member only where Firefox has none, and wraps a Firefox method only to translate an argument or answer Chrome and Firefox disagree on. Parts with side effects (favicon handling wraps `fetch`, the new-tab fix wraps `tabs.create`, the service-worker emulation) are switched on only when `scanUsage` in `shim.ts` finds code that needs them.

**What a build doesn't need isn't in it.** `debug-ring.js` and `cdp-emulation.js` are joined into the shim by exact-string splice only when `--debug` or the debugger emulation calls for them, so a release shim contains no disabled trace or CDP code. The splice markers, here and in the page bridge, are whole lines ending in `\n`. A file checked out with CRLF line endings loses the spliced code without an error, which is why `.gitattributes` checks every file out with LF (`c772cab`).

**Nothing from the extension is interpolated into code.** The shim's config goes in as one `JSON.stringify` literal (with U+2028/U+2029 escaped) replacing `__SHIM_CONFIG_JSON__`. The page bridge templates take the Chrome ID through placeholders.

**Source rewrites run before the shim is written.** `rewriteChromeSchemeLiterals` would otherwise rewrite the `chrome-extension://` strings the shim needs. `writeShim` also scans the staged code for usage, which has to be the rewritten code.

**`deriveChromeId` runs on the untouched manifest.** `transformManifest` deletes `key`; the Chrome ID is read before that.

**Packing is deterministic.** `zipDirectory` output depends only on file paths and bytes. The AMO signed-file cache is keyed by the SHA-256 of the `.xpi`, and the test "converting the same input twice packs identical bytes under the same add-on ID" (`test/cli-convert.test.js`) holds this in place.

**Bundled assets resolve through `paths.ts`.** `paths.js` compiles to the `dist/` root, so `TEMPLATE_DIR` and `RUNTIME_DIR` are right from any depth. Don't derive asset paths from `import.meta.url` in other modules.

**Relative imports end in `.js`.** `NodeNext` resolution requires it for the compiled ESM to load.

**Names come from `name.ts`.** The binary, environment variable prefix, config file, state directory, dedicated profile and add-on ID suffix all derive from `NAME`. Two strings deliberately keep viaduct's name for compatibility: the debug log key `__viaduct_debug_log__` (`DEBUG_LOG_KEY`, `src/firefox/storage.ts`) and the shim's `__viaduct_installed_version__` marker. The add-on ID suffix can never change after release: signed add-ons are tied to their ID on AMO and in every profile, so a new suffix would make every converted add-on install as a new one with empty storage.

**stdout carries data, stderr carries diagnostics.** `info`, `ok`, `warn` and `fail` all write to stderr, which is what lets `--analyze --json` be piped.

**Short-lived commands go through `run()`.** `util.ts`'s `run()` is the single `spawnSync` wrapper (registry queries, `mdfind`, process listings). Firefox itself is the exception: `launchFirefox` in `src/firefox/launch.ts` uses `spawn` directly, because a visible Firefox has to be detached and outlive lavaduct while a headless one stays attached so it dies with it.

**OS differences live in `firefox/platform/`.** Install discovery, profile roots, lock holders and launch arguments go through the `Platform` interface. A few small `process.platform` branches remain outside it: per-user directories in `state.ts`, the devtools server address in `rdp.ts` (Windows has no Unix sockets, so it uses a loopback port), the host manifest locations in `native-hosts.ts` (through an injectable `HostSystem` the tests replace), and `PATHEXT` in `util.ts`.

> `AGENTS.md` drift: it says child processes go through `run()` and that there are no inline `process.platform` checks outside `src/firefox/platform/`. Both are true of the pipeline, but not of the exceptions listed above.

## Build model

`npm run build` runs `scripts/build.mjs`:

1. `rmSync("dist")`.
2. Run `tsc` as `process.execPath typescript/bin/tsc`, resolved with `createRequire`. Running it through Node directly, with no shell and no `npx`, behaves the same on Windows. `tsconfig.json` emits `src/**/*.ts` into `dist/` with declarations and no source maps.
3. Copy `src/runtime` and `src/templates` into `dist/`, skipping `.ts` files. The shim, `cdp-emulation.js`, `debug-ring.js` and the templates are plain JavaScript that `tsc` never sees; they land beside the compiled `runtime/shim.js` and `runtime/oauth-bridge.js`, which is where `paths.ts` looks for them.
4. `chmod 0755 dist/cli.js`.

Other scripts:

| Script | Command | Note |
|---|---|---|
| `test` | `npm run build && node --test "test/*.test.js"` | Tests import from `dist/`, so they always build first. |
| `typecheck` | `tsc --noEmit` | |
| `dev` | `tsc --watch` | Recompiles TypeScript only. Changes to the `.js` assets need a full `npm run build`. |
| `start` | `node dist/cli.js` | |
| `gen-compat` | `node scripts/gen-compat.mjs` | Regenerate after updating `@mdn/browser-compat-data`, and review the diff. Its output depends only on its inputs. |
| `prepare`, `prepublishOnly` | `npm run build` | |

Publishing happens only in CI: a published GitHub Release runs `publish.yml`, which runs `npm test` and `npm publish --provenance` through npm's OIDC trusted publishing. The trusted publisher it relies on is configured on npmjs.com; see [[Testing and Debugging#ci]].

## How the apps run lavaduct

The Lavaduct app (Windows, Linux, macOS) installs `@wodiom/lavaduct` from npm with its bundled npm into its data folder and keeps it current, so nothing of lavaduct ships inside the app. It runs `dist/cli.js` on its bundled Node with the same command line as the CLI. A lavaduct release reaches its users once the app's updater picks it up from npm.

Viaduct for Mac up to 1.5 runs lavaduct through `@magicelk235/viaduct` 2.x (the `viaduct-cli` repo), which lists it as a caret-range optional dependency (`"@magicelk235/lavaduct": "^0.1.3"` at 2.0.0). It's optional because the same package lists aqueduct, which is `os: darwin`, and a hard dependency would fail `npm install` on Windows and Linux.

- viaduct's `src/engine.js` walks up from its `dist/` to the nearest `node_modules/@magicelk235/lavaduct` and runs that copy when its version is inside the range and it has `dist/cli.js`. Otherwise it runs the copy bundled in `dist/engines/lavaduct/dist/`, so an install that only kept `dist/` still converts.
- viaduct's `scripts/build.mjs` makes the bundled copy. It refuses to build unless `node_modules` holds the bottom of the range, then copies lavaduct's `dist/` (minus `.d.ts`) into `dist/engines/lavaduct/dist/`, next to a stub `package.json` with `name`, `version` and `type`. The stub is there because lavaduct's `--version` reads `../package.json` through `PACKAGE_ROOT`.
- viaduct's `route.js` takes `--browser firefox`, checks for Node 22.13 or newer (exit `1` otherwise), removes `--browser` and passes every other argument through unchanged.
- viaduct's `forward.js` runs `node <lavaduct>/dist/cli.js <args>` with inherited stdio, relays SIGINT, SIGTERM and SIGHUP, and exits with lavaduct's code or signal. `--help` gets viaduct's `BROWSER` section appended after lavaduct's own help.

`@wodiom/viaduct` 3 is Safari only and has no lavaduct in it. `@magicelk235/lavaduct` stays at 0.1.6, so that is the newest version Viaduct 1.5 users get.

### What the apps rely on

`docs/design.md`, "Used by the Viaduct app" (`abfb944`), lists what may only change on purpose and with a `### Changed` note in the release. The Lavaduct app reads the same contract:

- The CLI process contract: the `--analyze --json` report alone on stdout; the progress lines `Extracting `, `Loaded "` and `Staging clean`; `✗`-prefixed errors on stderr; exit codes 0, 1 and 2; and `<dir>/staged_extension/manifest.json` after `-o <dir>`.
- What `lavaduct-persist` (the apps' helper that keeps converted add-ons loaded in release Firefox; the Lavaduct app bundles it, as Viaduct up to 1.5 did) relies on across versions: the `staged_extension/` layout and the gecko ID format `<chromeId>.<salt>@lavaduct`; the state directory with `addon-id-salt.json` and `installs.json`; and the shim turning a repeated temporary `install` into `chrome_update`.
- The modules persist imports from `dist/`: `firefox/install.js`, `firefox/launch.js`, `firefox/locate.js`, `firefox/native-hosts.js`, `firefox/platform/index.js`, `firefox/platform/shared.js`, `firefox/profiles.js`, `firefox/rdp.js`, `manifest/manifest.js`, `name.js`, `state.js`, `util.js` (plus `firefox/platform/win32.js` and `firefox/cityhash.js` in its tests). Their exported names and signatures are part of the contract. Persist bundles these without lavaduct's `templates/` and `runtime/` folders, so none of these modules may import `convert.js` or `paths.js`, directly or transitively. At present none of them do.

`moveInto` in `util.ts` has no caller inside lavaduct, and `setUserPrefs`, `waitForSettledFirefox`, `claimServerAddress` and `forgetServer` are only called from their own modules. They are exported because persist uses them. Don't delete or narrow them as dead code.

## See also

[[Conversion Pipeline]] · [[CLI Reference]] · [[Runtime Shim]] · [[Manifest Transform]] · [[Install and Profiles]] · [[AMO Signing]] · [[Testing and Debugging]] · [[Release History]]

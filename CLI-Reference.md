# CLI Reference

`lavaduct` converts a Chrome extension into a Firefox add-on (`.xpi`) and can install it. This page covers every flag, the standalone modes, the config file, environment variables, exit codes and some recipes.

Every flag here is parsed in [`src/cli.ts`](https://github.com/magicelk235/Lavaduct/blob/main/src/cli.ts) with Node's `node:util` `parseArgs` (strict mode, so an unknown flag is a usage error). The command line, the config file and the standalone modes all arrived together in `7420683`. Where the README or `--help` text disagrees with the code, this page follows the code and says so.

## Synopsis

```bash
lavaduct <input> [options]
lavaduct <in1> <in2> …              # batch: several inputs in one run
lavaduct <input> --analyze          # report only, no conversion
lavaduct <input> --install          # convert, then install into Firefox
lavaduct --doctor                   # Firefox installs, profiles, Node, AMO credentials
lavaduct --list                     # add-ons in Firefox profiles
lavaduct --uninstall <name|id>      # remove an add-on and its data from a profile
lavaduct --logs <name|id>           # print a --debug build's persisted debug log
```

The Lavaduct app runs this same command line. Viaduct for Mac up to 1.5 reached it behind `--browser firefox` (`viaduct <input> --browser firefox --install`, `@magicelk235/viaduct` 2.x), which strips `--browser` and hands the rest to lavaduct unchanged; see [[Architecture]].

### What `<input>` accepts

| Input | Notes |
|---|---|
| `.zip` archive | Read with lavaduct's own zip reader (`src/zip/read.ts`), not a system `unzip`, so it works the same on all three OSes (`bf53fd0`). |
| `.crx` | CRX2 and CRX3 headers are stripped and the embedded zip extracted. The public key in the CRX header is written into `manifest.key` when the manifest has none, so the Chrome ID can be derived later (`extractExtension`, `src/input/extract.ts`). |
| `.xpi` | Treated as a zip. |
| Unpacked directory | Used in place and only read. Staging copies it into the output directory. |
| Chrome Web Store URL | `https://chromewebstore.google.com/detail/<name>/<id>` (the older `chrome.google.com/webstore/detail/…` form works too). The CRX comes from Google's `clients2` update endpoint. |
| Direct `.crx` / `.zip` URL | Downloaded, then detected by its bytes. |

The archive type comes from the file's first bytes (`Cr24` for a CRX, `PK\x03\x04` for a zip), so a CRX renamed to `.zip` still converts. The suffix is only a fallback when the bytes say nothing. A URL is downloaded into its own scratch directory, which is removed as soon as that input is done so a long batch doesn't pile up archives. See [[Input Handling]].

Each input is checked for existence separately (URLs excepted). A missing file fails that input; in a batch the others still run.

## Options

Booleans default to off unless the table says otherwise.

### Output

| Flag | Alias | Argument | Default | Description |
|---|---|---|---|---|
| `--output` | `-o` | `<dir>` | `./<Name>_Firefox` | Output directory, holding `<Name>.xpi`, `staged_extension/` and `CONVERSION_REPORT.md`. `<Name>` is the extension's localized name composed to NFC, with everything except letters, combining marks, digits, `_` and `-` removed, or `Extension` if nothing is left. A name Windows reserves for a device (`CON`, `PRN`, `AUX`, `NUL`, `COM0`-`COM9`, `LPT0`-`LPT9`) gets a trailing `_` on every OS (`deriveAppName`, `src/convert.ts`). |
| `--addon-id` | | `<id>` | derived | The gecko add-on ID. It must pass `isAmoAddonId` (`src/sign/addon-id.ts`): an email-like `name@domain` or a `{UUID}`, at most 80 characters from letters, digits, `.`, `_`, `-`. Anything else exits `2` before conversion starts. Without the flag the ID is `<chromeId>.<salt>@lavaduct`, with the salt created once per user (`1167358`). See [[AMO Signing]]. |
| `--addon-version` | | `<ver>` | the extension's version, made Firefox-safe | Version written to the manifest. 1 to 4 integers, each at most 9 digits and without leading zeros (`ADDON_VERSION_RE`), else exit `2`. Without it, `toFirefoxVersion` cleans up the extension's own `version`. |
| `--min-firefox` | | `<ver>` | `153.0` | `browser_specific_settings.gecko.strict_min_version`. 1 to 4 dot-separated numbers (`MIN_FIREFOX_RE`), else exit `2`. The default is `DEFAULT_MIN_FIREFOX` in `src/manifest/manifest.ts`, the current ESR. The analyzer also uses it to decide which APIs are too new (`64632d6`). With `--install`, a Firefox older than this value is refused before anything is staged. |
| `--platforms` | | `desktop` \| `android` \| `all` | `desktop` | `android` and `all` also write `browser_specific_settings.gecko_android`. Any other value exits `2`. `--install` with `android` exits `2`, since lavaduct only installs into desktop Firefox. |
| `--data-collection` | | `<list>` | not written | Comma-separated values for `gecko.data_collection_permissions.required`: `none`, or any of `authenticationInfo`, `bookmarksInfo`, `browsingActivity`, `financialAndPaymentInfo`, `healthInfo`, `locationInfo`, `personalCommunications`, `personallyIdentifyingInfo`, `searchTerms`, `websiteActivity`, `websiteContent`. `none` can't be combined with others. `technicalAndInteraction` is refused with an explanation, because Firefox only allows it as optional. Bad values exit `2`. lavaduct can't know what a third-party extension collects, so the key is only written when you pass this. |
| `--zip` | | | off | Also copy the unsigned `.xpi` to `<Name>.zip` in the output directory. The `.xpi` is always written. |
| `--clean` | | | off | Delete the output directory before staging. Runs after the input/output overlap check, and refuses (exit `1`) when the input archive itself lies in the output directory. |

### Signing and installing

| Flag | Argument | Default | Description |
|---|---|---|---|
| `--sign` | `auto` \| `amo` \| `unsigned` \| `temporary` | `auto` | How the add-on gets into Firefox. `auto` takes `amo` when AMO credentials are set, else `unsigned` when the target Firefox can run unsigned add-ons, else `temporary` (`chooseRoute`, `src/convert.ts`). A forced route that can't work fails with the reason: `amo` without credentials exits `2`, and `unsigned` against a release or beta build exits `1`. Other values exit `2`. Without `--install` only signing matters: `amo` (or `auto` with credentials) signs, while `unsigned` and `temporary` change nothing and the run ends at the unsigned `.xpi`. See [[Install and Profiles]]. |
| `--amo-key` | `<key>` | env, then config | AMO API key (JWT issuer). |
| `--amo-secret` | `<secret>` | env, then config | AMO API secret. The key and secret must come from the same place; a source holding only one of them is a usage error (exit `2`), never paired with the other half from somewhere else (`resolveAmoCredentials`, `src/sign/credentials.ts`). Credentials aren't resolved at all for `--analyze`. |
| `--install` | | off | After packing (and signing), install into Firefox. Without it the run ends at the `.xpi`, or at the signed `.xpi` when the amo route applies. |
| `--firefox` | `<which>` | release if installed, else the first found | Firefox to use: a channel (`release`, `beta`, `nightly`, `esr`, `developer-edition`; `stable`, `dev`, `devedition` and `developer` are aliases) or a path to a Firefox. A selector that matches nothing fails with the message `--doctor` uses. A channel name matches only installs discovery found, so a Firefox elsewhere (a Nightly unpacked into a folder Spotlight doesn't index, say) needs its path; the `.app`, its `Contents/MacOS` or the binary all work. On the temporary route, when the Firefox holding the profile is another install than the one picked, lavaduct restarts the profile in the picked one instead of joining it (`f565322`). Only `--install` and the standalone modes read it; a plain conversion ignores it. |
| `--profile` | `<name\|path>` | the Firefox's default profile; the temporary route uses its own `lavaduct` profile | Profile to install into, by `profiles.ini` name or by directory (`resolveProfile`, `src/firefox/profiles.ts`). The name `lavaduct` means the dedicated profile. A bare name that matches no profile is tried as a directory. Ignored by a plain conversion. A profile a newer Firefox ran last is refused before Firefox starts on it ([[Install and Profiles]]). |
| `--verify` | | off | After `--install`, poll the profile's `extensions.json` for up to 120 s (`VERIFY_TIMEOUT_MS`) until the add-on is present, enabled and at the expected version. A timeout makes the run exit `1`. Without `--install` it exits `2`. It does nothing on the temporary route, including `--headless`: Firefox never lists temporary add-ons in `extensions.json`, and the devtools load has already confirmed the add-on. When the install was skipped (`--no-launch`, or an open profile under `--no-firefox-restart`) it still waits, so you have two minutes to open the `.xpi` yourself. |
| `--no-firefox-restart` | | off (restarts allowed) | Never quit and relaunch Firefox. The unsigned route then stops after writing the pref and says what is left to do; a later run without the flag restarts a Firefox that still hasn't read the setting (`ce7a304`). The temporary route (when it can't reuse a Firefox lavaduct started, or the profile is open in another install than `--firefox` picks) and `--uninstall` refuse while the profile is open. |
| `--no-launch` | | off | Don't start Firefox. The amo and unsigned routes stop once the `.xpi` is written (and signed) and print the path to open; the unsigned route still writes its pref into `user.js` first. The temporary route can't work without a Firefox, so `--install --no-launch` on it fails with the reason. Without `--install` the flag has no effect. |
| `--headless` | | off | Load the add-on temporarily into a Firefox without a window over WebDriver BiDi, then quit it: a load check for CI. It stayed on BiDi when the visible temporary route moved to the devtools server (`2f42a38`), since nobody browses in that Firefox. Needs `--install` (else exit `2`). With `--sign auto` it picks the temporary route even when AMO credentials are set (`47bb614`); with `--sign amo` or `unsigned` it exits `2`. The profile must not be open in another Firefox. Needs Firefox 138 or newer, where BiDi's `webExtension.install` skips the signature check. |
| `--native-hosts` | | on with `--install`, off otherwise | For an add-on with `nativeMessaging`, write or extend a Firefox host manifest for each native app whose Chrome host manifest on this machine allows the extension (`b57f22f`). Use it to register without installing. |
| `--no-native-hosts` | | off | Never touch host manifests, even with `--install`. Passing both host flags exits `2`. |

> `--help` says `--headless` "Implies --sign temporary". That holds for `--sign auto`. An explicit `--sign amo` or `--sign unsigned` next to it is refused rather than overridden.

### Compatibility

| Flag | Argument | Default | Description |
|---|---|---|---|
| `--no-shim` | | off (shim on) | Don't write `lavaduct-compat-shim.js` or inject it into the background, content scripts and pages. This also turns off `chrome.debugger` emulation, which lives inside the shim. See [[Runtime Shim]]. |
| `--no-oauth-bridge` | | off (bridge on) | Don't replace `externally_connectable` with the page bridge (`applyOAuthBridge`, `src/runtime/oauth-bridge.ts`). See [[OAuth Bridge]]. |
| `--panel-query` | `<q>` | derived from the bundle | Query string for the sidebar page made from `side_panel` (or from a page passed to `chrome.sidePanel.setOptions`). By default `derivePanelWindowQuery` (`src/runtime/shim.ts`) reads the query the extension itself uses to open that page as a standalone window (`windows.create({url: "sidepanel.html?mode=window…"})`) and keeps the complete `key=value` pairs of the literal head. If the bundle opens it two different ways, nothing is derived. A leading `?` is dropped. `--panel-query ""` means no query at all. |
| `--debug` | | off | Build the shim with tracing on: `var __SHIM_DEBUG__ = true`, with `src/runtime/debug-ring.js` spliced in. Traces persist in `storage.local` under `__viaduct_debug_log__` (last 2000 entries); read them with `--logs`. Not for release builds. Combined with `--no-shim` it exits `2`. |

### Analysis

| Flag | Argument | Default | Description |
|---|---|---|---|
| `--force` | | off | Convert even with blocking issues. |
| `--strict` | | off | Warnings block too. `countBlocking(issues, strict)` (`src/analyze/report.ts`) counts `error` issues, plus `warning` ones under `--strict`, leaving out anything `autoFixed`. |
| `--analyze` | | off | Report only. Prints the issues and previews the manifest changes a conversion would make, taken from a real build on a scratch copy (`analyzeExtension`, `src/convert.ts`). Nothing lands in the output directory; the only file written is `--report`'s, plus the add-on ID salt in the state directory if this is the first run on the machine. See [[Analyzer]]. |
| `--json` | | off | With `--analyze`, print one JSON object on stdout with the keys `name`, `appName`, `addonId`, `version`, `manifestVersion`, `platforms`, `counts`, `autoFixed`, `shimmed`, `blocking`, `convertible`, `removedPermissions`, `manifestChanges`, `issues`. If the input is missing, won't download or can't be read, it prints `{"error": …, "convertible": false}` instead of a bare error. Without `--analyze`, or in a batch, it exits `2`. |
| `--report` | `<file>` | | With `--analyze`, also write the report to `<file>`: the JSON when `--json` is set, else Markdown. Without `--analyze`, or in a batch, it exits `2`. A file that can't be written prints `✗ Could not write report …` and the analysis exits `1`. |
| `--config` | `<file>` | `./lavaduct.config.json` if present | Load defaults from a JSON file. See [Config file](#config-file). |

### Standalone modes and output

| Flag | Alias | Argument | Description |
|---|---|---|---|
| `--doctor` | | | Firefox installs, profiles, Node, AMO credentials and file locations. See [Standalone modes](#standalone-modes). |
| `--list` | | | Add-ons in `--profile`, or in every profile of the selected Firefox. |
| `--uninstall` | | `<name\|id>` | Remove an add-on and its data from a profile. |
| `--logs` | | `<name\|id>` | Print a `--debug` build's persisted log. |
| `--quiet` | `-q` | | Hide progress lines (`›` and `✓`). Warnings (`!`) and errors (`✗`) still print. Ignored when `-v` is also given. |
| `--verbose` | `-v` | | Echo every subprocess `run()` starts, with its output. |
| `--help` | `-h` | | Print help, exit `0`. |
| `--version` | | | Print the package version (`unknown` if `package.json` can't be read), exit `0`. |

## Standalone modes

`main()` checks these in a fixed order: `--version`, `--help`, `--doctor`, `--list`, `--uninstall`, `--logs`. The first one present wins and inputs are ignored. `--version` and `--help` are answered before the config file is read, so a broken config file can't stop them; the other modes load it first.

| Mode | What it does | Flags it reads | Exit |
|---|---|---|---|
| `--doctor` | Prints the lavaduct version; each Firefox install with its version and channel, whether it can run unsigned add-ons, and its default profile; every profile, marked `default` or `in use`; the Node version (fails below 22.13); AMO credentials, checked live against the API; and the paths of the config file, state directory and signed-add-on cache. | `--firefox`, `--amo-key`, `--amo-secret`, `--config` | `0` if every check passed, `1` otherwise. No Firefox, a `--firefox` that matches nothing, half-set or rejected credentials all count as failures. Missing credentials don't. |
| `--list` | For each profile: its name, tags and path, then one line per add-on in `extensions.json`: name, version, ID, `enabled`/`disabled`/`inactive`, and `(installed by lavaduct)` when the install records say so. | `--profile`, `--firefox` | `1` if any profile's `extensions.json` can't be read, or `--firefox` matches nothing; else `0`. |
| `--uninstall <name\|id>` | Finds the add-on by exact ID, or by case-insensitive name, in `extensions.json` and lavaduct's install records. If Firefox has the profile open, it quits Firefox first and reopens it afterwards. It then starts a windowless Firefox and calls BiDi `webExtension.uninstall`, which removes the add-on and its data the way about:addons does. The devtools server can only remove temporary add-ons, which is why this one path stays on BiDi (`2f42a38`). Finally it deletes the signed-file cache entry and the install record, and removes the add-on from native host manifests once no other profile has it (`b57f22f`). An add-on that is recorded but no longer installed is just forgotten. | `--profile`, `--firefox`, `--no-firefox-restart` | `0` on success. `1` when there is no match, two add-ons share the name (pass the ID), the profile is open and `--no-firefox-restart` is set, or Firefox won't quit. An empty name exits `2`. |
| `--logs <name\|id>` | Reads the `__viaduct_debug_log__` ring buffer out of the add-on's IndexedDB on disk and prints one line per entry. Firefox can stay open, since the database is copied before reading, and a temporary add-on's log is still there after Firefox quits, because Firefox keeps its storage. A temporary add-on never appears in `extensions.json`, so anything that looks like an ID (contains `@`, or is a `{UUID}`) is used as given. After a `--headless` install there is often no log yet: that Firefox quits right after loading the add-on, before the ring's first write. | `--profile`, `--firefox` | `0` on success; `1` when the add-on isn't found or has no log (the message names the problem). An empty name exits `2`. |

`--list` and `--logs` accept `--profile <dir>` on a machine with no Firefox installed (`pickProfile`), which is how the tests run them against fixture profiles. `--uninstall` needs a Firefox to drive. How the log is decoded is on [[Install and Profiles]].

<a id="config-file"></a>
## Config file

lavaduct reads `./lavaduct.config.json` from the working directory if it exists, or the file `--config` names (`CONFIG_FILE`, `src/name.ts`). It is a JSON object keyed by long flag name:

```json
{
  "firefox": "nightly",
  "sign": "unsigned",
  "data-collection": "none",
  "install": true
}
```

- Precedence: a flag typed on the command line always wins. `parseArgs` can't tell a default from a typed value, so `applyConfig` scans `argv` for `--key`, `--key=…` and, for `output`, the short `-o` (bare, attached as `-odir`, or grouped as `-qo dir`). A typed flag also drops the config key it contradicts (`CONFIG_OVERRIDDEN_BY`): `--no-native-hosts` drops a config `native-hosts`, `--native-hosts` a config `no-native-hosts`, `--debug` a config `no-shim`, and `--no-shim` a config `debug`.
- Allowed keys (`CONFIG_KEYS`): `output`, `addon-id`, `addon-version`, `min-firefox`, `platforms`, `data-collection`, `zip`, `clean`, `sign`, `amo-key`, `amo-secret`, `install`, `firefox`, `profile`, `verify`, `no-firefox-restart`, `no-launch`, `native-hosts`, `no-native-hosts`, `no-shim`, `no-oauth-bridge`, `panel-query`, `debug`, `force`, `strict`. One-shot and meta flags (`analyze`, `json`, `report`, `config`, `headless`, `doctor`, `list`, `uninstall`, `logs`, `quiet`, `verbose`, `help`, `version`) aren't accepted and are skipped with a warning like any unknown key.
- Types are checked. A boolean key needs a real `true`/`false`; the string `"false"` would be truthy in JavaScript and silently switch the flag on, so it is skipped with a warning.
- `amo-key` and `amo-secret` don't become flags. They rank below both environment variable pairs.
- The config is applied before validation, so a config `addon-id` or `min-firefox` is checked exactly like a typed one.
- In a batch, config `output`, `addon-id` and `addon-version` are dropped with a note. The same flags typed on the command line fail the run.
- A missing explicit `--config` file, unparseable JSON, or a value that isn't an object exits `2`.

<a id="batch-mode"></a>
## Batch mode

Several positionals convert one after another, each into its own `./<Name>_Firefox`. Two inputs whose names strip to the same folder don't overwrite each other: the later one moves to `./<Name>_Firefox_2`, `_3` and so on, with a `!` note. These are refused for a batch with exit `2`:

- `--output` (one directory can't hold several add-ons)
- `--report` (names one file)
- `--json` (one object per extension wouldn't parse as a single document)
- `--addon-id`, `--addon-version` (apply to one extension)

A failing input doesn't stop the rest. The run prints `Batch complete` or `Batch finished with failures` and exits `1` if any input failed.

## Environment variables

| Variable | Effect |
|---|---|
| `LAVADUCT_AMO_KEY`, `LAVADUCT_AMO_SECRET` | AMO credentials. Second in precedence, after the flags. |
| `WEB_EXT_API_KEY`, `WEB_EXT_API_SECRET` | web-ext's names for the same credentials. Third, before the config file. |
| `LAVADUCT_STATE_DIR` | Replaces the state directory (add-on ID salt, install records, AMO submission history, the dedicated profile). Default: `~/Library/Application Support/lavaduct` on macOS, `%APPDATA%\lavaduct` on Windows, `$XDG_CONFIG_HOME/lavaduct` (or `~/.config/lavaduct`) on Linux (`src/state.ts`). |
| `LAVADUCT_CACHE_DIR` | Replaces the signed-`.xpi` cache. Default: `<state dir>/cache` on macOS and Windows, `$XDG_CACHE_HOME/lavaduct` (or `~/.cache/lavaduct`) on Linux. |
| `LAVADUCT_NATIVE_HOSTS_DIR` | Writes Firefox native host manifests into this folder instead of Firefox's per-user one, and skips the machine-wide folders. On Windows it also bypasses the manifest store under the state directory (`DIR_OVERRIDE`, `src/firefox/native-hosts.ts`). |
| `LAVADUCT_CRX_PRODVERSION` | The Chrome version claimed on the first Web Store download attempt (default `138.0`). Google answers an empty 204 when the extension's `minimum_chrome_version` is newer than the claim, so a declined request is retried claiming `9999.0` (`src/input/download.ts`). |
| `NO_COLOR` | Turns off colored output. Color also turns off when stderr isn't a TTY. |
| `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `APPDATA`, `MOZ_LEGACY_HOME` | Standard locations lavaduct follows for its own files and when looking for Firefox profiles on Linux and Windows. |
| `MOZ_ALLOW_DOWNGRADE` | Firefox's own override for opening a profile a newer Firefox ran last. When it's set, lavaduct starts Firefox on such a profile instead of stopping (`a8fefad`). |

The variable names come from `ENV_PREFIX` in `src/name.ts`.

## Output streams

All diagnostics go to stderr: `›` progress, `✓` success, `!` warnings, `✗` errors (`src/util.ts`). stdout carries only real output: the `--analyze --json` object, the issue list and closing summary of a conversion, `--list` lines, `--logs` entries, `--help` and `--version`. That is what makes `lavaduct x.zip --analyze --json | jq` safe.

Every run that converts or analyzes prints a `lavaduct <version>` line first (hidden by `-q`), because bug reports start with the version. The apps map three progress lines to phases (`Extracting `, `Loaded "`, `Staging clean`), so they are part of the contract in `docs/design.md` and change only on purpose; see [[Conversion Pipeline]].

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Everything requested worked: conversion (and signing/install), an analysis with no blocking issues, or a standalone mode that succeeded. |
| `1` | Runtime failure or blocking result. The input is missing, won't download or won't extract. Blocking issues without `--force`, or under `--strict` a warning the build itself found ([[Analyzer]]). `--analyze` found blocking issues, or couldn't write its `--report` file. Route planning failed (no Firefox, Firefox older than `--min-firefox`, `unsigned` on a build that requires signing, temporary route with `--no-launch`, a profile last run by a newer Firefox than the one picked unless `MOZ_ALLOW_DOWNGRADE` is set). The output would overwrite the input (see [[Conversion Pipeline#6-output-directory-and-overlap-guard]]). The amo route found a text file of 5 MiB or more, which AMO won't sign; nothing is uploaded, `--force` or not. AMO is still signing, or rejected the add-on. The install failed or `--verify` timed out. `--doctor` found a problem; `--list`, `--uninstall` or `--logs` failed. In a batch, any input failed. |
| `2` | Usage error. An unknown flag or missing flag value (help is printed), no `<input>`, an invalid `--platforms`, `--sign`, `--addon-id`, `--min-firefox`, `--addon-version` or `--data-collection` value. Illegal combinations: `--install` with `--platforms android`; `--verify`, `--headless` without `--install`; `--headless` with `--sign amo`/`unsigned`; `--debug` with `--no-shim`; both host flags; `--json`/`--report` without `--analyze`. Half-set AMO credentials, `--sign amo` without credentials, batch-only refusals, config file errors, an empty `--uninstall`/`--logs` name. |
| `130` | Interrupted by SIGINT or SIGTERM. The scratch directories are removed first. |

The exit code is set with `process.exitCode` rather than `process.exit()` at the end of a run, so a piped `--analyze --json` payload is never cut off.

> README drift: the README's "Exit codes" section lists `0`, `1` and `2` and leaves out `130`.

### How `--force` and `--strict` affect the result

- Conversion: when `countBlocking` is above zero and `--force` is absent, lavaduct prints the issues and `<n> blocking error(s). Re-run with --force to convert anyway.` (or `blocking issue(s) (--strict: warnings count)`), touches nothing, and exits `1`.
- `--analyze` uses the same count, so the analysis and a real conversion agree. It exits `1` when the count is above zero, and `--force` has no effect there.

## Recipes

Convert from the Chrome Web Store:

```bash
lavaduct "https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh"
```

Convert and install, letting lavaduct choose the route:

```bash
lavaduct ./my-extension.zip --install
```

Machine-readable analysis for CI:

```bash
lavaduct ./my-extension.zip --analyze --json | jq '.convertible'
lavaduct ./my-extension.zip --analyze --strict      # fail on any warning too
```

Sign through AMO as an unlisted add-on, then install the signed file and wait for it:

```bash
export LAVADUCT_AMO_KEY=user:12345:67
export LAVADUCT_AMO_SECRET=...
lavaduct ./my-extension.zip --data-collection none --install --verify
```

Install unsigned into Nightly (sets `xpinstall.signatures.required = false` in that profile):

```bash
lavaduct ./my-extension.zip --install --firefox nightly --sign unsigned
```

Load temporarily into a specific profile instead of the dedicated `lavaduct` one:

```bash
lavaduct ./my-extension.zip --install --sign temporary --profile "dev-edition-default"
```

CI load check, with no visible window:

```bash
lavaduct ./my-extension.zip --install --headless --firefox nightly
```

Build without touching Firefox, then open the `.xpi` yourself:

```bash
lavaduct ./my-extension.zip --install --sign unsigned --firefox nightly --no-launch
```

Debug build, then read its log back:

```bash
lavaduct ./my-extension.zip --install --debug
lavaduct --logs "My Extension"                       # default profile
lavaduct --logs <addon-id> --profile ~/path/to/profile
```

Batch several extensions:

```bash
lavaduct ext-a.zip ext-b.crx ./ext-c-unpacked
```

Check the machine, list add-ons, remove one:

```bash
lavaduct --doctor
lavaduct --list --firefox nightly
lavaduct --uninstall "My Extension" --firefox nightly
```

## See also

- [[Conversion Pipeline]]: what a run does, stage by stage, and where each mode stops.
- [[Install and Profiles]]: the three install routes, profiles, native hosts.
- [[AMO Signing]]: credentials, versions, the signed-file cache.
- [[Analyzer]]: issues, severities, the JSON report.
- [[Runtime Shim]]: what `--no-shim` and `--debug` change.
- [[Limitations and FAQ]]: what no flag can fix.

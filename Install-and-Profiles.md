# Install and Profiles

This is the back half of the pipeline. Once the [[Conversion Pipeline]] has staged the add-on and packed it into an `.xpi`, lavaduct has to find a Firefox, pick a profile in it, decide how the add-on gets past Firefox's signature check, and get it loaded. Everything that touches a Firefox install or profile lives under `src/firefox/`. The route decision itself is `chooseRoute()` and `planRoute()` in `src/convert.ts`, and AMO signing has its own page, [[AMO Signing]].

| File | Responsibility |
|------|----------------|
| `src/firefox/locate.ts` | List Firefox installs and pick one for `--firefox` |
| `src/firefox/appconstants.ts` | Read channel, version and `MOZ_REQUIRE_SIGNING` out of `omni.ja` |
| `src/firefox/platform/{darwin,win32,linux}.ts` | Everything that differs per OS: discovery, profile roots, profile locks, quitting Firefox |
| `src/firefox/platform/shared.ts` | Path keys, symlink locks, process liveness and age |
| `src/firefox/platform/index.ts` | The `Platform` interface and the per-OS pick |
| `src/firefox/profiles.ts` | `profiles.ini` / `installs.ini`, default profiles, `--profile`, the dedicated profile |
| `src/firefox/cityhash.ts` | CityHash64, which names each install's section in `profiles.ini` |
| `src/firefox/install.ts` | `user.js` prefs, `--verify` polling, the install records behind `--list` |
| `src/firefox/launch.ts` | Starting Firefox, quitting it the way a user would, handing it an `.xpi` |
| `src/firefox/rdp.ts` | Client for Firefox's devtools server (Remote Debugging Protocol): the temporary route |
| `src/firefox/bidi.ts` | WebDriver BiDi client: `--headless` installs and `--uninstall` |
| `src/firefox/extensions-json.ts` | Reading a profile's `extensions.json` |
| `src/firefox/native-hosts.ts` | Registering the add-on with native messaging hosts |
| `src/firefox/storage.ts` | Reading the `--debug` log out of `storage.local` on disk |
| `src/firefox/idb-key.ts`, `snappy.ts`, `structured-clone.ts` | Decoders for IndexedDB keys, Snappy data and SpiderMonkey structured clones |
| `src/zip/write.ts` | The deterministic `.xpi` packer |

Discovery, profiles and the platform layer arrived in `9cb841b`. Launching, quitting and install records came in `872b4b4`.

---

## Per-OS differences

Every OS-specific decision goes through the `Platform` object in `platform/index.ts`, chosen once from `process.platform`. Anything that isn't Windows or macOS is treated as Linux.

| | macOS | Windows | Linux |
|---|---|---|---|
| Install discovery | Known `.app` names in `/Applications` and `~/Applications`, then `mdfind` on the bundle IDs `org.mozilla.firefox`, `org.mozilla.firefoxdeveloperedition`, `org.mozilla.nightly` (skipping the Trash and `/Volumes`) | `reg query HKxx\SOFTWARE\Mozilla /s /v PathToExe` in HKLM and HKCU, 64- and 32-bit views, then default folders under `ProgramW6432`, `ProgramFiles`, `ProgramFiles(x86)`, `LOCALAPPDATA` | `firefox`, `firefox-esr`, `firefox-developer-edition`, `firefox-nightly` on `PATH`, resolved through symlinks or shell wrappers; snap; system and per-user Flatpak |
| Install dir (holds `omni.ja`) | `Firefox.app/Contents/MacOS` (`omni.ja` itself is in `../Resources`) | Folder of `firefox.exe` | Folder of the real binary; snap `/snap/firefox/current/usr/lib/firefox`; Flatpak `.../org.mozilla.firefox/current/active/files/lib/firefox` |
| `--firefox <path>` accepts | `.app`, binary or its folder | `firefox.exe` or its folder | Binary, launcher script or folder |
| Profile root | `~/Library/Application Support/Firefox` | `%APPDATA%\Mozilla\Firefox` | `~/.mozilla/firefox` or `$XDG_CONFIG_HOME/mozilla/firefox` (Firefox 147+); snap and Flatpak have their own |
| Install hash directory | Install dir | Install dir | Install dir; `/app/lib/firefox` for Flatpak; snap is legacy (no hash) |
| "Profile in use" test | Writers of `.parentlock` from `lsof -F pa`, or a symlink `.parentlock` | `parent.lock` can't be opened (`EBUSY`) | `/proc/locks` entry for `.parentlock`'s inode, else the `lock` symlink |
| Who holds the lock | `lsof` PID, `ps -o comm=` for the binary | PowerShell `Get-CimInstance Win32_Process`, command lines parsed for `-P`/`--profile` | PID from `/proc/locks`, `/proc/<pid>/exe` |
| Quit request | `NSRunningApplication.terminate` via `osascript -l JavaScript` | `taskkill /PID` without `/F` (posts `WM_CLOSE`) | `SIGTERM` |
| Minimum age before quitting | 5 s | none | none |
| Extra launch args | `-foreground` | none | none |
| Devtools server address | Unix socket in a 0700 `mkdtemp` folder | Free `127.0.0.1` TCP port | Unix socket in a 0700 `mkdtemp` folder |
| Firefox native host manifests | `~/Library/Application Support/Mozilla/NativeMessagingHosts` | Registry `HKCU\Software\Mozilla\NativeMessagingHosts\<name>` pointing at a file in the state dir | `~/.mozilla/native-messaging-hosts` |
| State dir | `~/Library/Application Support/lavaduct` | `%APPDATA%\lavaduct` | `$XDG_CONFIG_HOME/lavaduct` (`~/.config/lavaduct`) |
| Cache dir (signed `.xpi`s) | `<state>/cache` | `<state>\cache` | `$XDG_CACHE_HOME/lavaduct` (`~/.cache/lavaduct`) |
| Process age (`processAgeMs`) | `ps -o etime=` | PowerShell `Get-CimInstance Win32_Process`, its `CreationDate` | `ps -o etime=` |

`LAVADUCT_STATE_DIR` and `LAVADUCT_CACHE_DIR` override the state and cache rows (`src/state.ts`); the tests use them to stay out of the real user directories.

---

## Finding Firefox

`findFirefoxInstalls()` (`locate.ts`) walks `platform.installCandidates()`, drops duplicates by `pathKey()` (real path, lowercased on Windows), and keeps only candidates whose build constants can be read. A folder without a readable `omni.ja` is not a Firefox as far as lavaduct is concerned.

### Build constants

`readAppConstants()` (`appconstants.ts`) opens the GRE `omni.ja` with the zip reader from [[Input Handling]] and pulls three values out of `modules/AppConstants.sys.mjs`:

| Constant | Used for |
|---|---|
| `MOZ_REQUIRE_SIGNING` | Whether `xpinstall.signatures.required = false` has any effect. This alone decides whether the unsigned route is possible. |
| `MOZ_UPDATE_CHANNEL` | `release`, `beta`, `aurora` (Developer Edition), `nightly`, `esr` or `default`. Display and `--firefox <channel>`. |
| `MOZ_APP_VERSION` | Version check against the add-on's `strict_min_version`, and BiDi's Firefox 138 floor. |

The channel can't come from `defaults/pref/channel-prefs.js` because macOS builds don't ship that file. The parser tolerates `//@line` comments the preprocessor leaves between a key and its value. `omni.ja` is an awkward zip: it puts its central directory at the front of the file and says so in the end record, so `src/zip/read.ts` trusts the written offset before trying to correct for prepended bytes.

### Picking one

`selectFirefox(installs, selector)`:

- No selector: the `release` channel if installed, otherwise the first install found. On Linux that means `PATH` order, then snap, then Flatpak.
- A channel name, with aliases: `stable` → `release`; `dev`, `devedition`, `developer`, `developer-edition` → `aurora`.
- The `binary` of a discovered install, compared as a resolved path without following symlinks. The snap's `/snap/bin/firefox` links to `/usr/bin/snap`, so the path route can't map it to an install, yet lavaduct-persist's `profiles --json` reports it as the install's path and the Lavaduct app on Linux passes it back as `--firefox`.
- Anything else is treated as a path via `platform.candidateFromPath()`. A path outside the discovered set is accepted as long as it holds a readable `omni.ja`. On macOS the `.app`, its `Contents/MacOS` folder or the binary all work.

A channel name only finds installs discovery found. On macOS that is `/Applications`, `~/Applications` and what Spotlight indexes, so a Nightly unpacked into `/tmp` or another unindexed folder needs its path.

`findFirefox()` in `convert.ts` throws `noFirefoxMessage()` when nothing matches; `--doctor` prints the same text.

### Linux launchers

Linux is the hard case because what is on `PATH` is often not the binary. `resolveLauncher()` (`platform/linux.ts`) first follows symlinks and looks for `omni.ja` next to the target. If that fails and the file starts with `#!`, it reads the first 64 KiB and tries every absolute path in the script, as the path itself, its parent, and `<path>/firefox`. That covers `exec /usr/lib/firefox/firefox` wrappers and Fedora's `MOZ_LIB_DIR="/usr/lib64"` style. Ubuntu's `/usr/bin/firefox` only forwards to the snap and resolves to nothing; the separate snap probe finds the real install.

Snap and Flatpak installs are tagged with a `sandbox` (`"snap" | "flatpak"`) because their Firefox sees only part of the home directory. That tag decides the profile root, the dedicated profile's location, the devtools socket location, and the warning `sandboxProblem()` in `convert.ts` prints when the output folder is out of the sandbox's reach: snap Firefox only reads non-hidden folders under `$HOME`, and Flatpak Firefox only `~/Downloads` (`cfeb7e4`).

---

## Profiles

### Reading profiles.ini

`parseProfilesIni()` (`profiles.ts`) mirrors Firefox's own reader rather than a generic INI parser, because Firefox has quirks that decide which profile a launch actually opens:

- It reads `Profile0`, `Profile1`, … and stops at the first section that has no `IsRelative`. Entries without `Path` or `Name` are skipped, not fatal.
- Relative paths resolve against the root that holds `profiles.ini`.
- Each `[Install<hash>]` section names that install's default profile by its `Path=` string.
- A `profiles.ini` without `[General] Version` was rewritten by a Firefox older than 67, which drops the install sections. Firefox then restores them from `installs.ini`, whose sections carry the bare hash, and lavaduct does the same.
- A UTF-8 BOM is stripped.

Profiles that exist only in Firefox's newer profile groups (stored in SQLite) are not listed. `--profile <path>` still reaches them.

### Which profile is the default

Since Firefox 67 each install has its own default profile, keyed by a hash of its install directory. `installHash()` (`cityhash.ts`) is CityHash64 v1.0 over the UTF-16LE path, printed as uppercase hex without zero padding. It is a bit-for-bit port of the copy Firefox bundles in `other-licenses/nsis/Contrib/CityHash`, little-endian unaligned loads included, because a single differing bit means lavaduct opens the wrong profile. `profilesFor()` hashes `realPath(setup.hashDir)`.

`pickDefaultProfile()` falls back to legacy rules (`Default=1`, or the only profile) when the install runs in legacy mode or the file has no install sections at all. The snap runs in legacy mode and never writes `[Install…]` sections. Flatpak Firefox hashes the path it sees inside its sandbox, `/app/lib/firefox`, not the host path (`FLATPAK_SANDBOX_DIR`).

On Linux the root moved in Firefox 147: `linuxProfileRoot()` uses `~/.mozilla/firefox` when that folder (or `~/mozilla`, Firefox's `MOZ_USER_DIR`) exists or `MOZ_LEGACY_HOME=1`, and `$XDG_CONFIG_HOME/mozilla/firefox` otherwise. A bare `~/.mozilla` doesn't count: native messaging apps create `~/.mozilla/native-messaging-hosts` on XDG machines too, and Firefox's own check (`nsXREDirProvider::LegacyHomeExists`) looks only for the profile folder (`4f5d178`). A relative `XDG_CONFIG_HOME` is ignored, as the XDG spec requires. The snap keeps the legacy layout under `~/snap/firefox/common`. The Flatpak uses `~/.var/app/org.mozilla.firefox/.mozilla/firefox` if that folder exists, otherwise `config/mozilla/firefox` in the same app folder. `listProfiles()` (used by `--doctor`) reads all five Linux roots, because an older and a newer Firefox can share a machine, and ignores a relative `XDG_CONFIG_HOME` the same way (`4e91cc4`).

### --profile

`resolveProfile(selector, install)`:

1. No selector: the install's default profile, or an error telling the user to start that Firefox once.
2. A selector without a slash is a name. The install's own roots are searched first, then every root. If no registered profile has that name and the name is `lavaduct`, it means the dedicated profile. So a user-created profile called `lavaduct` wins over the dedicated one.
3. Anything else is a directory. A directory Firefox doesn't list is still accepted, as `{ path, isDefault: false }`.

### The dedicated profile

The temporary route turns on remote debugging in whatever profile it uses. To keep that out of the user's own profiles, `planRoute()` sends a temporary install without `--profile` to `dedicatedProfile()`: `<state dir>/profiles/lavaduct`. Snap and Flatpak Firefox can't reach the hidden state directory, so for them it is `lavaduct-profile` inside the sandbox's writable folder (`~/snap/firefox/common` or `~/.var/app/org.mozilla.firefox`) (`cfeb7e4`). The folder is created empty, and Firefox fills it on first launch.

Every Firefox install shares that one profile, and Firefox refuses a profile a newer version ran last: it records the version in `compatibility.ini` (`LastVersion`), and with no window it prints "This profile was last used with a newer version of this application" and exits, or stays up without starting. Before `a8fefad` a temporary install with release after one with Nightly, or with ESR after release, waited 30 seconds and failed with "connect ENOENT". Now, before lavaduct starts Firefox on any profile (route planning for a profile nobody has open, the temporary route's start, the unsigned route's restart, `--uninstall`), `profileDowngradeProblem()` reads `LastVersion` and stops at once naming both versions, unless `MOZ_ALLOW_DOWNGRADE` is set. Joining a Firefox that already has the profile open is still allowed. Use the newer Firefox, pass another `--profile`, or delete `<state dir>/profiles/lavaduct` to start fresh ([[Firefox Quirks]] L15).

The other commands default to the install's default profile, not the dedicated one. To read the log of a temporarily installed add-on, pass `--profile lavaduct` to `--logs` and give the add-on's ID rather than its name: temporary add-ons never appear in `extensions.json`, so `--logs` can't look them up by name.

---

## Choosing the route

`chooseRoute(requested, hasCredentials, firefox)` in `convert.ts` resolves `--sign`:

| `--sign` | Result |
|---|---|
| `amo` | `amo`; usage error if there are no credentials |
| `unsigned` | `unsigned`; throws if the target Firefox has `MOZ_REQUIRE_SIGNING` set (release, beta) |
| `temporary` | `temporary` |
| `auto` (default) | `amo` if credentials are set, else `unsigned` if the Firefox honours the pref, else `temporary` |

`planRoute()` runs before any staging so a missing Firefox or profile fails at once. It adds a few rules on top:

- Without `--install`, only signing has anything to do: the route is `amo` when forced or when `auto` finds credentials, and otherwise the run ends at the unsigned `.xpi`. Setting `LAVADUCT_AMO_KEY`/`_SECRET` in your shell therefore makes every plain conversion upload to AMO.
- `--headless` with `auto` always means `temporary`, ahead of credentials, because a windowless Firefox can't show an install prompt. `--headless` with `amo` or `unsigned` is a usage error.
- `temporary` with `--no-launch` is refused: a temporary add-on only exists inside a Firefox that lavaduct starts.
- A Firefox older than the add-on's `strict_min_version` is refused, since it would reject the add-on anyway.

The run prints `Signing (<route>): <reason>`.

---

## The prompt routes (amo and unsigned)

`installByPrompt()` hands the `.xpi` to Firefox and lets Firefox's own install prompt do the work. The user clicks Add. No automation protocol is involved.

For `unsigned`, `allowUnsignedInProfile()` writes `user_pref("xpinstall.signatures.required", false);` into the profile's `user.js`. Firefox reads `user.js` only at startup, so when the pref is new and the profile is open, lavaduct quits that Firefox (`quitFirefoxForProfile`) and lets the next step start it again. It also restarts a Firefox that started before `user.js` was last written, even when the pref was already there, by comparing the file's modification time with the process's age (`startedBeforeUserJs`, `ce7a304`). Without that, a second run after `--no-firefox-restart` found the pref, printed "Installed", and Firefox refused the unsigned add-on ([[Firefox Quirks]] L12). With `--no-firefox-restart` or `--no-launch` it leaves Firefox alone, says what is left to do, and reports the install as skipped.

`setUserPrefs()` (`install.ts`) is the shared writer. It replaces any line that already sets one of the prefs (`user_pref`, `pref` or `sticky_pref`), drops duplicates, keeps every other line, keeps the file's line endings, and only writes when the text changed. `changed: true` is how callers know a running Firefox needs a restart. It started as a single-pref function and was generalized when the temporary route needed four devtools prefs (`2f42a38`). A pref line that starts inside a `/* … */` block is left alone and the live value goes on a new line, because Firefox's pref parser skips the block; hardening templates such as arkenfox park prefs that way. The rule-limit check reads those lines the same way (`1a21bc5`).

`openXpiInFirefox()` (`launch.ts`) then launches Firefox with the profile and the absolute `.xpi` path:

- A registered profile goes by name (`-P <name>`), as long as it is the first profile with that name, because `-P` picks the first match. Otherwise it goes by `--profile <path>` (`7420683`).
- Passing the profile the way a normal start would matters: when Firefox already has the profile open, the new process forwards its command line to the running one and exits, and forwarding matches on the profile as the running Firefox spelled it.
- The path has to be absolute because macOS forwards no working directory.
- If the profile is open in a Firefox from a different install, the call throws and suggests `--firefox "<exe>"`. That Firefox can't take the request over, and the new process would end on Firefox's "already running" dialog. The comparison includes the install's hash dir, because a Flatpak process reports its executable by its in-sandbox path.

On macOS `launchFirefox()` adds `-foreground` to a visible launch, because Firefox started from a terminal otherwise opens behind it. Visible Firefox processes are spawned detached and unref'd so they outlive lavaduct; headless ones stay attached so stopping lavaduct stops them.

### Quitting Firefox

`quitFirefoxForProfile()` asks the Firefox holding the profile to quit the way a user would, then waits up to 30 s for both the lock and the process to go. Waiting for the process matters: until it is gone, it can still accept a command line forwarded from the relaunch. It returns false if the quit couldn't be sent or Firefox is still up, for example sitting on a "close tabs?" prompt.

On macOS a Firefox asked to quit within its first moments sometimes drops the request and ignores every later one. Measured on Firefox 158, about one in nine processes asked within a second of taking the profile lock never quit; asked five seconds in, all of them did. So `platform.quitMinAgeMs` is 5000 on macOS, and `waitForSettledFirefox()` sleeps until the lock holder is that old, reading its age from `ps -o etime=` (`4dae03b`).

Windows can't name the lock holder from the lock file, so `pickLockHolder()` reconstructs it from command lines. `splitCommandLine()` follows `CommandLineToArgvW`'s backslash and quote rules, `profileFromArgs()` reads `-P`/`--profile` the way Firefox does (case-insensitive, `-`, `--` or `/`, `=value` or next argument, `--profile` wins over `-P`), content and background-task processes are skipped, and a main process with no profile flag is matched against its install's default profile. When a launcher process waits for its child (under `--remote-debugging-port` or `--headless`), both have the same command line, so the child is preferred.

### --verify

`waitForAddon()` polls `extensions.json` every 500 ms until the add-on ID is present, active, not user-disabled and at the expected version. `--verify` gives it 120 s (`VERIFY_TIMEOUT_MS`), enough to accept the prompt. Temporary installs skip it because Firefox never writes temporary add-ons to `extensions.json`; the devtools reply already confirmed the load.

`readInstalledAddons()` (`extensions-json.ts`) lists what about:addons would show: only `type: "extension"`, nothing `hidden`, names from `defaultLocale.name` falling back to the ID. A profile Firefox hasn't started yet has no file and no add-ons; a file that doesn't parse is an error rather than an empty list.

---

## The temporary route

`installTemporarily()` loads the staged folder itself, not the `.xpi`, through Firefox's devtools server: the same Remote Debugging Protocol that `web-ext run` and about:debugging use. The add-on skips the signature check and is gone when Firefox quits.

The first implementation used WebDriver BiDi's `webExtension.install`. Firefox started with `--remote-debugging-port` runs its remote agent, and while that agent runs every page sees `navigator.webdriver === true`, which made sign-in checks such as Cloudflare's and Google's treat the browser as a bot. The devtools server doesn't set it, so the visible temporary route moved to RDP in `2f42a38`. BiDi stayed for `--headless` and `--uninstall` (see below).

Steps:

1. If a Firefox started by an earlier temporary install still has the profile open, `RdpSession.attach()` finds its address in `<profile>/lavaduct-debugger.json` and connects. The new add-on loads next to the old ones; restarting would drop them. When `--firefox` names another install than the one holding the profile, lavaduct says "<profile> is open in the Firefox at <exe>, not the one --firefox picks." and restarts the profile in the requested install instead, or refuses under `--no-firefox-restart`. Before `f565322` it joined whichever Firefox had the profile, so `--firefox nightly` could load the add-on into release.
2. Otherwise, if the profile is open in some other Firefox, lavaduct quits it (or refuses under `--no-firefox-restart`).
3. `enableDebuggerServerInProfile()` writes `DEBUGGER_SERVER_PREFS` into `user.js` and the run lists them.
4. `RdpSession.start()` claims a fresh address, launches Firefox with `--start-debugger-server <address> --profile <path>`, and retries connecting every 100 ms for up to 30 s. An exit code of 0 doesn't end the wait, because Firefox sometimes restarts itself in a new process. Firefox starts its devtools server before it opens its first window, so `start()` then waits, within the same 30 s, until `listTabs` returns a tab (`waitForBrowserWindow`, `81b1ae3`). An add-on installed before that has no window to open its welcome tab in ([[Firefox Quirks]] M8).
5. `getRoot` returns the `addonsActor`; `installTemporaryAddon { addonPath, openDevTools: false }` loads the folder and replies with the add-on ID. lavaduct warns if that ID differs from the one it wrote.
6. The session disconnects. Firefox and its server keep running.

Because Firefox loads the folder in place, the staged directory lives in the output directory (`staged_extension/`), not scratch space, and must stay there while Firefox runs.

| Pref | Value | Why |
|---|---|---|
| `devtools.debugger.remote-enabled` | `true` | Firefox checks it before starting the server |
| `devtools.chrome.enabled` | `true` | Same |
| `devtools.debugger.prompt-connection` | `false` | Otherwise each connection waits for the user to accept a dialog |
| `devtools.debugger.force-local` | `true` | The default; keeps a TCP server on loopback |

### The RDP client

`rdp.ts` (`e070759`, extended in `e40b4fd`) is a small client on `node:net`. Packets are a decimal byte count, a colon and that many bytes of UTF-8 JSON. `PacketReader` handles packets split anywhere, including inside a multi-byte character, and throws if the header isn't digits within 20 characters, which is how it detects that whatever answered isn't a devtools server. Requests are serialized through a promise queue, and each waits for a reply from the actor it addressed. A request that times out (60 s) tears down the whole connection, because a late reply would otherwise be taken as the answer to the next request. Packets with a `type` are events; only watched types (`watchEvents`) are kept, and `takeEvent()` can claim one that arrived before the reply announcing it. The greeting has 10 s.

### Security of the devtools route

The devtools server asks for no credentials, and anything that connects gets full chrome privileges in that Firefox. Its address is therefore the only access control, and `newAddress()` is written around that:

- On macOS and Linux it is a Unix socket. Firefox creates the socket file with mode 0666, so lavaduct puts it inside a `mkdtemp` folder (mode 0700) where only the user's own processes can reach it. The folder goes in the profile, which snap and Flatpak Firefox can see (their `/tmp` is private) and which takes it along when the profile is deleted. A socket address holds 104 bytes including the NUL, so when the in-profile path would pass 103 bytes, a non-sandboxed Firefox gets the folder in `$TMPDIR` instead. For sandboxed Firefox there is no fallback; it fails and asks for a shorter `--profile`.
- Windows Firefox has no Unix sockets, so the server listens on a free `127.0.0.1` port. Any local process, including another user's, can connect while that Firefox runs, which is the same exposure `web-ext run` has. The port is found by binding and closing a Node server first, so another process could grab it in between.
- `forgetServer()` removes a previous socket only if it is named `socket` inside a folder starting with `lavaduct-debugger-`, whatever `lavaduct-debugger.json` claims, so a tampered file can't direct a deletion elsewhere.
- The prefs stay in `user.js`, but the server only listens in a Firefox started with the flag, and only until it quits. While it listens, Firefox shows its remote-control cue (striped address bar, robot icon). Pages can't see it.
- The dedicated profile is the default precisely so that the user's everyday profile never carries these prefs. Passing `--profile` with your own profile opts in.

The design and its security reasoning are written up in `docs/design.md` (`8f3334a`).

### Storage is kept across a restart

lavaduct doesn't set `extensions.webextensions.keepStorageOnUninstall` or `keepUuidOnUninstall`, and doesn't need to. At shutdown Firefox removes temporary add-ons through `BootstrapScope.uninstall()`, which never fires AddonManager's `onUninstalled`, so `Extension.clearOnUninstall` doesn't run: the UUID stays in `extensions.webextensions.uuids` and both storage folders remain ([[Firefox Quirks]] M7). Loading the add-on again after a restart gets the same `moz-extension://` UUID and its data, so a sign-in usually survives, and the shim's repeat-install correction reports the reload as `chrome_update`. This was seen on release 160, Beta 161, Developer Edition 161 and Nightly 162 in the November 2026 hunt; MDN and Extension Workshop describe the storage as cleared, which isn't what these releases do. Removing the add-on in about:debugging is a real uninstall and should clear it, but that wasn't tested. The captured test profile, `test/fixtures/storage/profile/prefs.js` (`02452dd`), sets the two prefs anyway.

The same goes for `--logs`: the UUID lookup reads `prefs.js`, and both the entry and the log are still there after the Firefox that loaded the add-on quits. `--logs` after a quit printed the entry. The exception is `--headless`, whose Firefox quits right after loading the add-on, before the ring's first write.

### --headless

`installHeadless()` uses `BidiSession` (`bidi.ts`, on Node's built-in `WebSocket`). It starts Firefox with `--headless --remote-debugging-port 0 --profile <path>`, deletes any stale `WebDriverBiDiServer.json` first, reads the port Firefox writes there, connects to `ws://127.0.0.1:<port>/session` (Node sends no `Origin` header, which the agent requires; each attempt gets the time left of the 30 s start deadline, so an agent that accepts the connection and never finishes the handshake can't hang the run, `2b8a890`), and sends `session.new`, `webExtension.install` and `browser.close`. `webExtension.install` exists from Firefox 137 but only installs temporarily, without a signature check, from 138, so older versions are refused up front. Nobody browses in that Firefox, so `navigator.webdriver` doesn't matter, and BiDi can close Firefox, which the devtools protocol has no command for. `closeBrowser()` waits up to 30 s for both the process and the profile lock, since Firefox may have restarted itself into a new process.

`8c38a89` briefly let a BiDi session attach to a Firefox an earlier run left running; that went away when the visible route moved to RDP (`2f42a38`).

---

## Static rule limit

Every route calls `raiseRuleLimit()` when the add-on's rulesets hold more than 30,000 static DNR rules. `raiseStaticRuleLimitInProfile()` sets `extensions.dnr.guaranteed_minimum_static_rules` to 330,000 in `user.js` unless `user.js` or `prefs.js` already has an equal or higher value. Chrome guarantees 30,000 rules per extension and lends more from a 300,000-rule shared pool; Firefox has no pool, and this pref is its per-add-on quota. Ad blockers' default lists need more than 30,000 (`09b12c0`). Firefox reads it at startup, so a run that doesn't restart an open Firefox says a restart is needed. The pref applies to every add-on in the profile. See [[Manifest Transform]] for the rule conversion itself.

---

## Native messaging hosts

A Chrome extension reaches a native app through a host manifest the app installed for Chrome. Firefox reads host manifests from its own places and lists allowed add-on IDs in `allowed_extensions` where Chrome has `allowed_origins`. `registerNativeHosts()` (`native-hosts.ts`, `b57f22f`) bridges the two when the built manifest has `nativeMessaging` and either `--install` or `--native-hosts` is given (`--no-native-hosts` turns it off). It runs before any install so the manifests exist when the add-on first connects.

1. `nativeHostNames()` finds host names: in every script that mentions `connectNative` or `sendNativeMessage`, every string literal shaped like a host name (dot-separated `[a-z0-9_]` runs). False positives are harmless because the next step needs a real Chrome manifest for the name.
2. `chromeHost()` looks for the Chrome manifest: per-user then system folders for Chrome (all channels), Chromium, Brave, Edge, Vivaldi and Arc on macOS and Linux; `HKCU` then `HKLM` keys for Chrome, Chromium, Edge and Brave on Windows. It prefers one whose `allowed_origins` names `chrome-extension://<chromeId>/`.
3. It skips the host unless that manifest allows the extension's Chrome ID and its `path` names a file that exists. An add-on never reaches an app that didn't let the original extension in, and a local input with no Chrome ID never gets registered.
4. If a per-user Firefox manifest exists, the add-on ID is appended to its `allowed_extensions`; it is never overwritten. A machine-wide Firefox manifest is copied into a per-user one, which Firefox reads first, keeping its program and its existing add-ons. Firefox resolves a relative `path` (allowed on Windows) against the manifest's own folder, which the copy leaves, so a relative path is resolved against the machine-wide manifest's folder when it is copied (`74096eb`). With neither, a new per-user manifest names the Chrome manifest's program. On Windows the new file goes in `<state>/native-messaging-hosts` and `HKCU\Software\Mozilla\NativeMessagingHosts\<name>` points at it; if the registry write fails, the file is removed again.
5. Each change is recorded in `native-hosts.json` in the state dir. `unregisterNativeHosts()` (called by `--uninstall` once no recorded install of that ID remains in any profile) removes the add-on ID, deletes manifests it created once they list nobody, and only deletes the registry key while it still points at lavaduct's file. When the add-on that created a manifest goes first, the record of having created it (and the registry key) passes to another add-on using the same file, so the last one to go still removes it; Firefox's schema refuses an empty `allowed_extensions` (`1c4993b`).

Chrome's manifests are never touched. One gap stays open: Chrome starts a host with the caller's origin as its argument, Firefox with the manifest path and the add-on ID, so a host that checks who called it may still refuse the Firefox add-on. `LAVADUCT_NATIVE_HOSTS_DIR` redirects the Firefox manifests for tests. See [[Runtime Shim]] for the page side of native messaging.

---

## Managing installed add-ons

Installs through the prompt routes are recorded in `installs.json` in the state dir (`recordInstall()`, one record per add-on ID and profile; removal added in `6ac1c4f`). Temporary installs aren't recorded because they are gone at the next restart. The records serve two commands:

- `--list` reads `extensions.json` for each profile of the selected Firefox (or `--profile`) and marks add-ons with a matching record as `(installed by lavaduct)`.
- `--uninstall <name|id>` (`uninstallAddon()` in `cli.ts`) finds the add-on by ID or case-insensitive name, from `extensions.json` and the records; a name shared by two add-ons is an error. It quits an open Firefox (unless `--no-firefox-restart`), starts a windowless `BidiSession` and calls `webExtension.uninstall`, which removes the add-on and its data as about:addons does. The devtools server's `uninstallAddon` can only remove temporary add-ons, which is why this path uses BiDi. Firefox is reopened afterwards if it was open. The signed-file cache for the ID, the install record, and (if no other profile has it) the native host registrations are removed too.
- `--doctor` lists each install with its channel, version, which routes it allows, and its default profile; every profile, marking defaults and those in use; Node; AMO credentials with a live check; and the config, state and cache paths.

---

## Reading the debug log from disk

`--logs <name|id>` prints the ring buffer a `--debug` build keeps in `storage.local` under `__viaduct_debug_log__` (the key name is inherited from viaduct-cli; see [[Runtime Shim]] and [[Testing and Debugging]]). It reads the profile on disk, so Firefox can stay open, and it never writes to the profile (`f4af135`). No public API exposes another add-on's storage, so `storage.ts` decodes Firefox's IndexedDB files itself:

1. The add-on's internal UUID comes from the `extensions.webextensions.uuids` pref in `prefs.js`. The pref value is a JSON string that itself holds JSON, so it is parsed twice.
2. The database is `storage/default/moz-extension+++<uuid>^userContextId=4294967295/idb/3647222921wleabcEoxlt-eengsairo.sqlite`. Extension storage lives in its own user context (`-1 >>> 0`), and the file name is IndexedDB's hash of the database name `webExtensions-storage-local`.
3. Firefox holds an exclusive lock on the live database on macOS and Linux, and opening it would leave a `-shm` file in the profile. So the `.sqlite` and its `-wal` are copied to a temp folder and the copy is opened read-only with `node:sqlite`. If either file's size or mtime changed during the copy, it is taken again, up to five times. The copy reads each file up to wherever it ends rather than using `copyFileSync`, whose libuv loop never ends when SQLite truncates the `-wal` mid-copy (`047e5da`). Node 22 prints an `ExperimentalWarning` the first time `node:sqlite` loads; `loadSqlite()` loads it lazily and swallows only that warning.
4. The row is looked up by key in `object_data`, joined to the `storage-local-data` object store. The key is the IndexedDB binary encoding of the string (`encodeIdbStringKey()`, `idb-key.ts`): a `0x30` type byte, each UTF-16 code unit in one, two or three bytes, and trailing zero bytes trimmed, as `dom/indexedDB/Key.cpp` does.
5. A small value is a raw Snappy block in the row. A value whose compressed size could pass 1 MiB is moved to `<db>.files/<id>` in Snappy's framing format, and the row's data becomes an integer indexing into `file_ids`. The captured fixture profile in `test/fixtures/storage/profile` has both shapes: `small@fixture.test` keeps its log in the row, `large@fixture.test` in `.files/1`.
6. The decompressed bytes are a SpiderMonkey structured clone, decoded by `readStructuredClone()`.

The decoders (`02452dd`) treat their input as hostile, because another program wrote it:

- `snappy.ts` checks every length and offset before use and rejects an uncompressed length more than 32 times the input, so a corrupt preamble can't become a huge allocation. Overlapping back-copies are done byte by byte, which is how Snappy encodes runs. Framed chunks carry a masked CRC-32C. Firefox computes it without the final inversion the framing spec calls for, so both the spec value and Firefox's are accepted.
- `structured-clone.ts` reads 8-byte pairs (data low, tag high) and decodes only what `storage.local` values contain: objects, arrays, strings (Latin-1 or UTF-16, padded to 8 bytes), int32, doubles (any pair whose tag is at or below `0xfff00000`), booleans, null, undefined and back-references. Anything else throws, naming its tag. Properties are set with `defineProperty`, so a `__proto__` key stays an own property instead of changing the prototype. The header pair holds the scope in its low 16 bits and, since Firefox 162, the format version in its high 16; a version above 9 is refused (`c48ff2e`).

---

## Packing the .xpi

`zipDirectory()` (`src/zip/write.ts`, `bf53fd0`) writes the `.xpi` as a pure function of the staged tree's paths and bytes: entries sorted by path, every timestamp 1980-01-01 00:00, no directory entries, "made by" MS-DOS so no Unix permissions are implied, each file deflated at level 9 or stored when that isn't smaller, and the UTF-8 flag set only on non-ASCII names. Symlinks are skipped, as is the output file itself if it sits inside the source tree.

Determinism is what makes the AMO signed-file cache work: [[AMO Signing]] keys the cache on the SHA-256 of the packed `.xpi`, so an unchanged conversion has to produce identical bytes. There is no Zip64 support, so packing fails above 65,535 files or 4 GiB.

---

### See also
- [[AMO Signing]]: the amo route in detail
- [[CLI Reference]]: `--install`, `--sign`, `--firefox`, `--profile`, `--verify`, `--headless`, `--no-launch`, `--no-firefox-restart`, `--native-hosts`, `--list`, `--uninstall`, `--logs`, `--doctor`
- [[Firefox Quirks]]: Firefox behaviours the runtime works around
- [[Testing and Debugging]]: `--debug`, `--logs` and the test suites (`test/firefox-*.test.js`, `test/storage-*.test.js`, `test/native-hosts.test.js`, `test/cli-temporary-install.test.js`)
- [[Limitations and FAQ]]

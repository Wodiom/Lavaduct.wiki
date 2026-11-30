# Input Handling

Before lavaduct can rewrite a manifest it needs the extension on disk as a plain folder with `manifest.json` at its root. Getting there is the job of `src/input/` and of lavaduct's own zip code in `src/zip/`:

| Stage | File | Entry point | Job |
|---|---|---|---|
| Download | `input/download.ts` | `downloadExtension()` | Turn a Chrome Web Store link or a direct `.crx`/`.zip` link into a local archive. |
| Extract | `input/extract.ts` | `extractExtension()` | Unpack a CRX or ZIP (or take a directory as is), find the folder that holds `manifest.json`, recover the Chrome public key from a CRX. |
| Unzip | `zip/read.ts` | `extractZip()`, `readZipEntry()`, `listZip()` | Read ZIP archives with nothing but `node:zlib`, refusing entries that would land outside the target folder. |
| Stage | `input/stage.ts` | `stageExtension()` | Copy the extension into a fresh `staged_extension/`, leaving out development files but never a file the manifest points at. |
| Rewrite | `input/stage.ts` | `applySourceRewrites()`, `stripDanglingSourcemaps()` | Patch Chrome-specific idioms in the staged scripts. |
| Icons | `input/icons.ts` | `synthesizePlaceholderIcons()` | Write a placeholder PNG set when the extension declares no icons. |
| Pack | `zip/write.ts` | `zipDirectory()` | Pack the staged folder into a byte-for-byte reproducible `.xpi`. |

The order in which these run, and what happens between them, is on [[Conversion Pipeline]]. The manifest rewrite that follows staging is on [[Manifest Transform]].

## Where this code came from

The input modules were copied in `18321aa` from viaduct-cli, which held the Safari converter then and holds it again since viaduct 3.0 (it was published as aqueduct from 1.18.1 to 1.18.3), and ported to Firefox in `bf53fd0`. The biggest change in the port is extraction: viaduct-cli shells out to `ditto` and `unzip`, which are macOS tools, and lavaduct has to run on Windows and Linux with no runtime dependencies. `bf53fd0` replaced both with the reader and writer in `src/zip/`, built on `node:zlib` (`inflateRawSync`, `deflateRawSync` and `crc32`). `docs/design.md` notes the cost: fixes made to the copied modules in viaduct (CRX parsing, Web Store download) have to be ported by hand, and the other way round.

The port also dropped viaduct-cli's `xattr -cr` pass and its post-extraction `assertNoPathEscape()` walk. Nothing in lavaduct code-signs the tree, so extended attributes don't matter, and the zip reader now refuses dangerous entries before writing anything (see [Hardening](#hardening-what-exists)).

---

## Download (`input/download.ts`)

`cli.ts` sends any input matching `isUrl()` (`^https?://`) to `downloadExtension(url, scratchDir)`, with a fresh `lavaduct-dl-*` temp directory as scratch (`cli.ts`, the input loop in `main`). The function returns the path of the saved archive, which then goes through `extractExtension()` like any local file.

### Accepted URLs

- A Chrome Web Store detail page. `extractStoreId()` accepts the hosts `chromewebstore.google.com` and the legacy `chrome.google.com` (`/webstore/detail/...`) and takes the last path segment that matches `EXT_ID_RE = /^[a-p]{32}$/`. Chrome IDs use the letters a to p only, and store URLs put the ID last.
- Anything else over `http://` or `https://`, fetched as is.

A URL that looks like a store page but carries no ID fails right away with the expected `https://chromewebstore.google.com/detail/<name>/<id>` shape, instead of downloading an HTML page and failing later in the extractor.

### The store endpoint

`crxEndpoint(id, prodversion)` builds Google's update endpoint, which redirects to the real CRX:

```
https://clients2.google.com/service/update2/crx
  ?response=redirect&acceptformat=crx2,crx3&prodversion=<version>
  &x=<urlencoded "id=<id>&installsource=ondemand&uc">
```

The endpoint compares `prodversion` against the extension's `minimum_chrome_version`. When the claimed Chrome is too old it answers 204 with an empty body, not an error. Chrome majors ship every few weeks, so any fixed value eventually goes stale. `storeEndpoints()` therefore returns two URLs: first `CRX_PRODVERSION` (`"138.0"`, overridable with `LAVADUCT_CRX_PRODVERSION`), then `CRX_PRODVERSION_MAX` (`"9999.0"`), a version no extension can gate past. `downloadFromStore()` stops at the first body of at least 4 bytes. When both come back empty, the error says the listing is probably delisted, region-blocked or policy-gated and asks for a local `.crx` instead. All of this is inherited from viaduct-cli (`18321aa`); `bf53fd0` only renamed the environment variable through `ENV_PREFIX`.

### The fetcher

`httpGet()` treats both endpoints as untrusted:

| Guard | Value | Why |
|---|---|---|
| Size cap | `MAX_BYTES` = 100 MB | The response is destroyed as soon as the running total passes it. |
| Idle timeout | `TIMEOUT_MS` = 60 s | No data at all for a minute. |
| Wall-clock deadline | `TOTAL_TIMEOUT_MS` = 5 min | A server that drips a few bytes a minute never trips the idle timeout. The deadline is passed down the redirect chain as `deadlineAt`, so five redirects can't stretch it to six times the limit. Equal idle and total values made the 100 MB cap unreachable below about 1.7 MB/s, hence the gap. |
| Redirect limit | `MAX_REDIRECTS` = 5 | Missing or unparseable `Location` headers fail too. |
| Redirect scheme | `https:` only | A redirect can't move the fetch to `http://` or another scheme to reach an internal host. |
| Settle once | `settled` flag | A size-cap reject and a buffered `end` can't both fire. |

The first request may use plain `http://`, because `isUrl()` allows it. `httpGet()` picks `node:http` or `node:https` by protocol, since `https.get` throws synchronously on an `http:` URL.

`inferKind()` decides what was downloaded from the magic bytes (`Cr24` for CRX, `PK\x03\x04` for ZIP). If neither matches and the response looks like HTML (a `text/html` content type or a leading `<`), it fails with a message saying so, rather than trusting a `.crx` or `.zip` suffix on the URL. Store downloads pass an empty URL, so only the bytes count there. The file is saved as `download.crx` or `download.zip`.

A connection that fails on every address the host resolves to ends in Node's happy-eyeballs `AggregateError`, whose message is empty, so the CLI used to print a bare `✗`. The error now names each address's reason and the URL: `connect ECONNREFUSED ::1:…; connect ECONNREFUSED 127.0.0.1:… fetching …` (`d825fff`, `test/input-download-connect-error.test.js`). Read&Write (129 MB) and Keeper are over the 100 MB cap; download their `.crx` yourself and pass the file.

---

## Extract (`input/extract.ts`)

`extractExtension(inputPath, scratchDir)` returns the extension root: the folder that holds `manifest.json`.

A directory input is used in place. The function only resolves its root and never copies or modifies it, since it is the user's own tree. Everything downstream reads it, and staging copies out of it.

### Archive type

`sniffArchiveKind()` reads the first four bytes. `Cr24` means CRX and `PK\x03\x04` means ZIP, whatever the file is called, so a CRX renamed to `.zip` and a zip-based `.xpi` both work. The suffix (`.crx`, `.zip`, `.xpi`) is only a fallback when the bytes match neither, and anything else fails with `not a CRX or ZIP archive (or a directory)`.

### CRX parsing

`crxToZip()` validates the magic and reads the format version at offset 4:

| Version | Header layout | ZIP starts at |
|---|---|---|
| CRX2 | magic(4) version(4) pubKeyLen(4) sigLen(4) | `16 + pubKeyLen + sigLen` |
| CRX3 | magic(4) version(4) headerLen(4), then a `CrxFileHeader` protobuf | `12 + headerLen` |

Each length is checked against the buffer. A header that fills the whole file is rejected with a CRX-specific message, because a 0-byte payload would otherwise surface later as a vague zip error.

### Recovering the Chrome ID

Chrome Web Store manifests ship without a `key`, so the Chrome ID can't be computed from the manifest alone. The CRX carries the public key, and `crxPublicKeyBase64()` digs it out:

- CRX2 stores the key right after the 16-byte header.
- CRX3 needs a small protobuf walk. `signed_header_data` (field 10000) holds the 16-byte `crx_id` (field 1), and the header lists one or more `AsymmetricKeyProof`s (fields 2 and 3). The function returns the proof key whose SHA-256, cut to 16 bytes, equals `crx_id`. If the header has no `signed_header_data`, it returns the first proof key it finds.

`extractExtension()` writes the recovered key into the extracted `manifest.json` when the manifest has none. It parses with the lenient `parseJsonc()` (BOM, comments, trailing commas), because strict `JSON.parse` would throw on a hand-edited Chrome manifest and lose the key. The file is written back as plain JSON. This edit only touches the scratch extraction, never a user's directory.

The key matters downstream. `deriveChromeId()` (`runtime/oauth-bridge.ts`) hashes it into the Chrome ID, which feeds the derived add-on ID ([[AMO Signing]]), the extension origin the shim reports, and the frame grants of the [[OAuth Bridge]]. `transformManifest()` deletes `key` from the output afterwards.

The CRX signatures themselves are never verified. lavaduct trusts the archive it was given.

### Finding the root

`resolveExtensionRoot()` handles archives that don't put `manifest.json` at the top:

1. The folder has `manifest.json`: use it.
2. It has exactly one subfolder (ignoring `__MACOSX` and `.DS_Store`) and that subfolder has a manifest: descend. This is the usual "zip wraps everything in one folder" case.
3. Exactly one of several subfolders has a manifest: descend. This covers repo-style layouts such as Chrome's native-messaging sample, with `extension/` next to `host/` and a README.
4. The only subfolder holds no manifest itself: apply rules 1 to 3 inside it, at most two levels down. GitHub's "Download ZIP" wraps a repo in `<repo>-<branch>/`, so a repo-style layout arrives one level deeper than it does as a directory (`4b6bf8e`).

Two or more subfolders with manifests is ambiguous, so the resolver stays put. `loadManifest()` then fails with `No manifest.json found in <dir>` and lists up to twelve of the entries it did find, which usually shows at once that the archive held a source tarball, a saved web page or a nested archive.

---

## The zip reader (`zip/read.ts`)

`bf53fd0` added the reader. It works on a whole archive in memory (`readFileSync`, or the CRX payload slice).

How it reads an archive:

- `findEocd()` searches backwards for the end-of-central-directory record over the 64 KiB comment window. It prefers a match whose comment length runs exactly to the end of the file, since the signature bytes can also show up inside a comment.
- Zip64 is supported: the zip64 locator and end record, and the zip64 extra field (`0x0001`) for sizes and offsets that overflow 32 bits. A 64-bit value above `Number.MAX_SAFE_INTEGER` is an error.
- Names without the UTF-8 flag (bit 11) are read as UTF-8 when they are valid UTF-8, else as code page 437, which is what Windows' built-in zipper writes (`6edea6d`).
- Offsets are trusted as written first. Firefox's `omni.ja` keeps its central directory at the very front of the file and says so in the record, and `firefox/appconstants.ts` reads `AppConstants.sys.mjs` out of it with `readZipEntry()`. If the written offset doesn't point at a central directory, the reader assumes bytes were prepended to the archive (a stub or container header), computes the shift from where the directory must end, and applies it to every local header offset. A zip64 end record whose written offset is wrong is looked for where it must sit, right before its locator, and the central directory always ends at that record (`7e71dc2`).
- Sizes come from the central directory, not the local header, because entries written with a data descriptor (flag bit 3) have zeros there.
- Only stored (0) and deflate (8) entries are read. Encrypted entries (flag bit 0) are refused.
- After inflating, the output length must equal the declared size and the CRC-32 must match, or the entry is reported as corrupt rather than written.

### Hardening: what exists

`extractZip()` validates every entry name before it writes a single file, so a rejected archive leaves nothing behind (tested in `test/zip-read.test.js`).

| Guard | Where | Effect |
|---|---|---|
| Absolute paths | `safeSegments()` | `/x` and drive-letter names (`C:...`) are refused as zip-slip. Backslashes count as separators. |
| Parent traversal | `safeSegments()` | Any `..` segment is refused. `.` and empty segments are dropped. |
| NUL bytes | `safeSegments()` | A name containing `\0` is refused. |
| File and folder clash | `extractZip()` | A path used both as a file and as a folder (`a` and `a/b.js`) is refused before anything is written, naming both entries (`67aef37`). |
| Containment | `extractZip()` | The joined target must still start with the extraction root plus a separator. |
| Symlink entries | `extractZip()` | An entry whose Unix mode (high 16 bits of the external attributes) is `S_IFLNK` is refused, so no link can be planted and followed later. |
| Inflate cap | `entryData()` | `inflateRawSync` gets `maxOutputLength` equal to the declared size, so a lying header can't inflate past what it claims. |
| Integrity | `entryData()` | Size mismatch and CRC mismatch are errors. |
| Bounds | throughout | Truncated headers, damaged central directory entries and data running past the buffer are errors, not out-of-range reads. |
| Download cap | `download.ts` | 100 MB and the timeouts above, for URL inputs only. |
| Entry count | `extractZip()` | More than 65,535 entries is refused before anything is written: the `.xpi` writer can't pack more without zip64 (`9e57b04`). |
| Declared total | `extractZip()` | More than 2 GiB declared across all entries is refused before anything is written (`9e57b04`). |
| Overlapping entries | `extractZip()` | Entries whose data ranges overlap, several names over one deflate stream, are refused. That is how small archives expand to petabytes, and a real archive never does it (`9e57b04`, `test/zip-read-resource-caps.test.js`). |

### Hardening: what does not exist

None of the following is guarded against, which matters if you feed lavaduct archives you don't trust:

- No per-entry size limit beyond the declared size and the 2 GiB total. An archive that honestly declares close to 2 GiB is still extracted.
- No size limit on local input files. The download cap applies to URLs only; a local `.crx` or `.zip` is read whole into memory.
- Duplicate names are not detected. When two entries share a name, the later one silently overwrites the earlier file (and `readZipEntry()` returns the last match). A name used both as a file and as a folder is caught (see above).
- Names that differ only in case are not detected. On case-insensitive file systems (macOS and Windows defaults) they collapse into one file.
- Windows-specific name hazards are not filtered: reserved device names (`CON`, `NUL`), trailing dots and spaces, and `:` inside a name, which NTFS reads as an alternate data stream. Only a leading drive letter is caught.
- The local header's file name is never compared with the central directory's.
- No CRX signature check (see above).
- A directory input gets no symlink check at extraction. Staging drops symlinks (below), and the [[Analyzer]]'s file walk skips a symlink whose target lies outside the input, since staging never ships one (`a431c47`, `test/analyze-symlink-outside-input.test.js`). A symlink that stays inside the input is still scanned.

---

## The zip writer (`zip/write.ts`)

`zipDirectory(srcDir, outPath)` packs the staged folder into the `.xpi` (`convert.ts`, the `pack()` helper; `--zip` copies the same file to a `.zip`). The output depends only on file paths and contents, so packing the same tree twice gives identical bytes. That matters for AMO signing, where the cache in [[AMO Signing]] decides whether a version changed.

- Files are collected recursively and sorted by path. Symlinks are skipped (`lstatSync`), and the output file is skipped if it sits inside the source tree.
- No directory entries and no permissions: the "made by" field says MS-DOS, so no Unix mode is implied.
- Every entry gets the DOS timestamp 1980-01-01 00:00.
- Each file is deflated at level 9, or stored when deflating doesn't make it smaller.
- The UTF-8 flag (bit 11) is set only for names with non-ASCII characters.
- No zip64 output: more than 65,535 files, or any offset or size reaching 4 GB, is an error.

---

## Stage (`input/stage.ts`)

`stageExtension(sourceDir, stageDir, keep)` deletes and recreates `stageDir`, then copies the extension into it. In a conversion `stageDir` is `<output>/staged_extension`, which is kept because the temporary install route loads the add-on from it in place. `--analyze` stages into the scratch directory instead and throws it away.

### What is left out

`shouldExclude()` drops a path when any of its segments matches:

- exact names (`EXCLUDE_EXACT`): `.DS_Store`, `__MACOSX`, `.git`, `.gitignore`, `.github`, `.svn`, `node_modules`, `_metadata` (Web Store signing data), `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `tsconfig.json`, `.npmrc`, `.vscode`, `.idea` and `mozilla-recommendation.json` (a Recommended add-on's AMO badge, which addons-linter refuses as `RESERVED_FILENAME`);
- suffixes (`EXCLUDE_SUFFIX`): `.map`, `.ts`, `.tsx`, `.md`, `.log`, `.pem`;
- doc files (`EXCLUDE_DOC_RE`): `README`, `CHANGELOG` or `LICENSE`, bare or with a `.txt`, `.md`, `.markdown`, `.rst` or `.adoc` extension;
- tool dotfiles (`EXCLUDE_DOTFILE`): names starting with `.eslint` or `.prettier`, and `.env` and `.env.*` files (`ENV_FILE_RE`);
- at the package root only, `META-INF/`, a signed `.xpi`'s signature, which covers files and an add-on ID the conversion changes.

A folder input used to ship Chrome's packing key, `.env` secrets and npm tokens in the `.xpi`, and upload them to AMO (`7246548`). A signed `.xpi` input kept its stale signature and the badge file (`8ded232`); on Nightly with signatures off the stale `META-INF` only marks the add-on's signature broken (signedState -2 instead of 0), and it still installs.

Checking every segment, not just the basename, is what keeps `_metadata/junk.js` out. The doc pattern is anchored on purpose: `license.js`, `changelog.html` or `READMExporter.js` are runtime files and must ship.

### What is always kept

`keep` comes from `collectReferencedPaths()` in `manifest/manifest.ts`. It lists every file the manifest declares as a runtime asset: content-script `js` and `css`, `background.scripts`, `service_worker` and `page`, popups and icons of `action`, `browser_action` and `page_action`, top-level `icons`, `options_page`, `options_ui.page`, `devtools_page`, `chrome_url_overrides`, `sandbox.pages`, DNR `rule_resources` paths, `side_panel.default_path`, `sidebar_action.default_panel`, `storage.managed_schema`, and `web_accessible_resources` in all three shapes (MV2 strings, MV3 objects, and a bare string). Entries with `*` are skipped, and `#fragment` or `?query` suffixes are cut off so the real file is kept.

A kept path is copied even if its name matches an exclusion rule, and an excluded directory is still entered when a kept path lives inside it. Without that, a web-accessible `LICENSE.txt` or a `.map` a page fetches would 404 in Firefox.

### After staging

`buildAddon()` then makes the locale folder Firefox-readable: `removeUnreadableLocales` drops each `_locales` subfolder without a catalog Chrome can parse, except the default locale's, and `normalizeLocaleCatalogs` rewrites as plain JSON each catalog Firefox can't read and Chrome can (`eb3cb66`, `2b15e7c`; [[Firefox Quirks]] B17, B18). After the manifest transform, `matchManifestPathCase` respells each manifest path the way its file is named on disk, because a packed add-on looks files up by exact name (`31559d6`, B20). After `wireBackground`, `rewriteHoistedBackgroundChecks` corrects the worker's "am I the background" checks in its own script and, as a flag test, in the files it hoisted (`b945d78`, `5474479`; [[Firefox Quirks]] A9).

The manifest names only entry points, so after copying `stageLoadedAssets()` follows what the staged pages, stylesheets and scripts actually load: `src` and `href` attributes, `url()` and `@import`, `importScripts`, relative `import` specifiers, and string arguments to `getURL` and `Worker`. Any in-package file staging left out is copied back, recursively, so a popup's `<script src="node_modules/jquery/…">` or a worker's `importScripts` into an excluded folder still loads. A relative reference is tried against the referencing file and against the package root. A word in a comment, or a `sourceMappingURL` comment, rescues nothing (`4272f98`).

### Symlinks

The tree is copied from the source folder's realpath, so a symlinked extension folder (`./dist` pointing at `build/out`) stages as a copy of what it points at; `cpSync` would otherwise copy the root itself as a link and fail with `EEXIST` (`a75f720`). The `cpSync` filter drops every symlink inside the tree. `cpSync` copies links verbatim, so a link like `evil.txt -> /etc/hosts` would ship as a dangling absolute link that leaks the build machine's layout. An `lstat` failure also excludes the entry rather than aborting the copy.

Symlinked assets are common in pnpm and monorepo builds, so a second pass handles kept paths only: it resolves the link with `realpathSync` and copies the target's bytes, provided the target is a regular file inside the source tree. The containment check compares against the realpath of the root (`realRoot`), because on macOS temp folders live under `/tmp`, a link to `/private/tmp`, and a plain prefix check would reject every in-tree target. A kept path that escapes, vanishes or fails to copy is returned in the `dropped` list, and `buildAddon()` warns: `Manifest-referenced asset not staged (broken/external symlink or copy error): <path>. It will 404 in Firefox.`

All of the staging logic above came over from viaduct-cli in `18321aa`.

---

## Source rewrites

`applySourceRewrites(stageDir, manifest, chromeId)` runs right after staging and before the shim is written, because the shim carries `chrome-extension://` strings on purpose. Pass 0 renames files; every other pass is a literal regex substitution over the staged `.js` and `.mjs` files (`walkScripts()`, which skips `node_modules` and `__MACOSX`), not a parser. `buildAddon()` logs each pass that changed something as `<name> in <n> file(s)`.

The order matters: pass 0 runs first so the others see the new names, the two `runtime.id` passes and the self-page pass have to see `chrome-extension://` before or around the scheme swap, and pass 5 runs after them so their plainer forms win.

| # | Pass | What it changes | Why Firefox needs it | Commit |
|---|---|---|---|---|
| 0 | `renameNonJsScripts` | MV3 only. Each file loaded as a script whose name doesn't end in `.js`, `.mjs` or `.jsm` gets a copy named `<name>.js`, and these references are rewritten: the manifest's `content_scripts` js, `background.scripts` and `service_worker`; `<script src>` with no type or a JavaScript or module type (keeping a `?query` or `#fragment`); literal arguments to `importScripts`, `new Worker` and `new SharedWorker`, inside `new URL("…", import.meta.url)` too; relative `import` specifiers other than `.json` and `.css` modules. Scripts found this way are followed in turn. The original is deleted unless its name still appears somewhere. Left alone: `scripting.executeScript({ files })`, which a regex can't tell from `insertCSS({ files })`, paths built at runtime, bare module specifiers, and a script whose `<name>.js` already exists. | Firefox runs a `moz-extension:` file as a script in an MV3 add-on only when its name maps to JavaScript in its MIME table, and refuses anything else ("blocked because the file extension is not allowed"). Save to Google Drive's options page loads `js/rpc.js.compiled`. | `7bc4f18` |
| 1 | `rewriteRuntimeIdUrlMatchers` | `new RegExp(chrome.runtime.id + "/popup.html")` becomes `new RegExp("/popup.html")`, only when the literal starts with `/`. | In Firefox `runtime.id` is the gecko add-on ID while page URLs carry a per-install UUID, so ports from popups never match (Grammarly hangs on "starting..."). | `18321aa` |
| 2 | `rewriteExtensionOriginFromRuntimeId` | `` `chrome-extension://${x.runtime.id}` `` and `"chrome-extension://" + x.runtime.id` become `new URL(x.runtime.getURL("/")).origin`. Origin-only literals, plain-dotted `runtime.id` only. When the Chrome ID is known and the origin is the value of a quoted referer header (a headers object, `headers.set`/`append`, `setRequestHeader`), it becomes `chrome-extension://<chromeId>` instead (`EXT_ORIGIN_HEADER_RE`). | Same mismatch, origin form. MetaMask's popup times out waiting for `BACKGROUND_INITIALIZED`. A referrer-restricted API key accepts only the Chrome origin (Google Dictionary, [[Firefox Quirks]] D8). | `18321aa`; header `f7b0a2b` |
| 3 | `rewriteChromeSchemeLiterals` | `chrome-extension:` becomes `moz-extension:`, except before a concrete host (`chrome-extension://<id>` or `${...}`). | Bundles compare sender URLs against their own scheme; every such check is false in Firefox. Concrete-host URLs are often OAuth `redirect_uri`s registered with the provider, so they stay. A `${...}` host is checked at runtime by pass 5 instead. | `18321aa`, `bf53fd0` |
| 4 | `rewriteSelfPageExtensionUrls` | A template literal that is entirely `` `chrome-extension://${chrome.runtime.id}/page.html` `` (or the `@@extension_id` message) becomes `chrome.runtime.getURL(`page.html`)`. | Self-page navigations would open a dead tab (Salesforce Inspector). | `18321aa` |
| 5 | `rewriteSelfUrlHosts` | Every remaining `chrome-extension://${X}` in a template literal, wherever it sits in the template, becomes `${(h => …)((X))}`. When the URL is built, that gives the add-on's `moz-extension://<uuid>` origin if `X` is its `runtime.id` or its own UUID host; any other value, or a context without the extension API, gives back exactly `chrome-extension://${X}`. `X` is evaluated where it was written, so `this`, `await` and side effects stay the same, and an interpolation over 400 characters is left alone. When the Chrome ID is known and the add-on's code contains it, the check also accepts that ID where the URL's static path names a packaged file (or a folder other than the root, before a computed rest), and a string or template literal that starts with `chrome-extension://<own id>/<packaged file>` is rewritten the same way; the start is found by `literalStarts()` in `src/runtime/shim.ts`. | URLs inside larger templates, and hosts held in an alias or a field, were never rewritten: Loom's `@font-face` `url()`s and permissions-check frame, Monica's `<img>`s, Compose AI's logo built from its Chrome ID. The value check keeps a probe for another extension (Grammarly's `thirdPartyExtensionsData[e].MSStoreId`) and a Chrome-ID redirect URI for a page the package doesn't ship (Claude in Chrome's `oauth_callback.html`) as written ([[Firefox Quirks]] D3). | `9c4dd64`; own Chrome ID `7bc5062` |
| 6 | `rewriteExtensionIdPlaceholderUrls` | `chrome-extension://__MSG_@@extension_id__/...` gets the `moz-extension:` scheme, in `.js`, `.mjs`, `.css`, `.html` and `.htm`. | Firefox fills in the UUID but keeps the scheme, so every font and image behind such a URL fails (Cloaked lost 18 webfonts). A placeholder host can't be an OAuth redirect. | `18321aa`, `bf53fd0` |
| 7 | `rewriteBackgroundContextChecks` | `typeof window === "undefined"` tests that return or select a background-ish literal become `true`, in background files only. | Firefox runs the worker as an event page, which has a `window`, so the bundle decides it is a content script (Cloaked's login click is dropped). | `18321aa` |
| 8 | `rewriteWorkerWindowAlias` | `self.window = self` is removed from background files of a service-worker extension, and from the modules a module worker imports by relative static import. Any other `<receiver>.window =` there becomes `(<receiver>===globalThis?{}:<receiver>).window =`. After `wireBackground`, `rewriteHoistedWindowAssignments` does the same in the hoisted `importScripts` targets. | `window` is a getter-only accessor in the event page; the assignment throws in strict code and ends the script. Bundlers make it through their own name for the global (BlockSite's webpack 4 module parameter, NaturalReader's `__webpack_require__.g`). | `eeb2c63`; imports `5a74ca5`; any receiver and hoisted targets `b396dba` |
| 9 | `guardAncestorOriginsAccess` | `location.ancestorOrigins[0].includes(x)` becomes `(location.ancestorOrigins[0] \|\| "").includes(x)`. A chain that continues a call or an index (`frames[0].location.ancestorOrigins[0]…`) is left alone, because wrapping from its `.` produced a syntax error (`bd349f7`). | Firefox popups are top-level, so the list is empty and the call throws at module top level (blank Salesforce Inspector Reloaded popup). The match is found from the `[0]` end and walked back, because a receiver-first pattern was quadratic on Floccus's inlined data. | `18321aa` |
| 10 | `rewriteFunctionGlobalLookups` | `Function("return this")()` becomes `globalThis`. | In a Firefox content script `self` is an Xray, so lodash and webpack fall through to `Function()`, which the content-script CSP refuses (1Password's autofill died on it). | `eeb2c63` |

`bf53fd0` dropped the Safari-only passes viaduct-cli has (`inlineImmutableEnums`, `guardGeckoSettingsAccess`, `idempotentContentScriptGlobals`, `guardContentScriptReruns`, `guardLocaleTailMessage`, `rewriteNativeMessagingCalls`).

README drift: the README says "`chrome-extension://` URLs in the sources become `moz-extension://`". That holds for bare scheme literals and `@@extension_id` URLs. Concrete-host URLs are deliberately left alone (pass 3), origin and self-page forms become `getURL()` expressions instead (passes 2 and 4), and a `${...}` host or the add-on's own Chrome ID becomes the add-on's origin only when a runtime check says it is the add-on's own (pass 5).

At the end of the build, `stripDanglingSourcemaps()` removes `//# sourceMappingURL=` comments that point at a local map file that is no longer there (staging drops `.map` unless the manifest references it). Inline `data:` maps, remote URLs and maps that shipped are kept; a leading `/` resolves against the package root, and a `?query` or `#fragment` is ignored when looking for the file (`a655a31`). Firefox's devtools would otherwise report a missing source map on every load.

The deeper Firefox behaviors behind these passes are on [[Firefox Quirks]].

---

## Icons (`input/icons.ts`)

`synthesizePlaceholderIcons(stageDir, manifest, appName)` runs near the end of `buildAddon()`, on the transformed manifest. Firefox shows a generic puzzle-piece glyph for an add-on without icons, so lavaduct writes a solid-color set to make the build recognizable.

It does nothing when `manifest.icons` has any entry, or when `action` or `browser_action` has a non-empty `default_icon` (MV3 allows icons declared only there). Since `b1e5190` the analyzer claims placeholder icons only when this step will write them. Otherwise:

1. `colorFor(appName)` hashes the name to a hue and converts HSL (saturation 0.55, lightness 0.5) to RGB, so the color is stable across runs and visible on light and dark toolbars.
2. `solidPng()` builds a truecolor PNG by hand: signature, `IHDR` (8-bit, color type 2), an `IDAT` of deflated scanlines, `IEND`, with CRCs from a local CRC-32 table.
3. Sizes 48, 128, 256 and 512 are written to the staging root as `icon-<size>.png`. A name the extension already ships gets `-<n>` appended (`icon-128-2.png`), so a file the popup displays is never overwritten (`731da1a`).
4. `manifest.icons` is set to the new files, and an existing `action`, `browser_action` or `page_action`, and the sidebar made from `side_panel`, get the same set as `default_icon` (page action and sidebar since `91fc132`).

The function came over from viaduct-cli and was retargeted at Firefox in `bf53fd0`.

---

### Related pages

[[Conversion Pipeline]] · [[Manifest Transform]] · [[Analyzer]] · [[Firefox Quirks]] · [[AMO Signing]] · [[CLI Reference]]

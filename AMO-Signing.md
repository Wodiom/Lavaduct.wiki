# AMO Signing

Release and Beta Firefox only install add-ons Mozilla has signed. The `amo` route gets that signature by submitting the converted add-on to addons.mozilla.org (AMO) as an unlisted version, waiting for AMO's automatic signing, and downloading the signed `.xpi`. It is the only route that produces an add-on that installs permanently in release Firefox. How the route is chosen, and how the signed file is installed afterwards, is on [[Install and Profiles]].

| File | Responsibility |
|------|----------------|
| `src/sign/credentials.ts` | Find the AMO key and secret, all from one source |
| `src/sign/jwt.ts` | Mint the HS256 token AMO wants on every request |
| `src/sign/addon-id.ts` | Validate add-on IDs and derive a stable, per-user one |
| `src/sign/amo.ts` | Upload, validate, submit, poll, download; the signed-file cache, version bumps, resume; the `--doctor` credential check |

The JWT, ID derivation and credential lookup came in `1167358`; the signing flow, cache, version bumps and resume in `5c345ab`. The protocol follows web-ext's `src/util/submit-addon.js` and the AMO v5 API docs (`docs/design.md`).

---

## Credentials

AMO API credentials are a JWT issuer (the key, like `user:12345:67`) and a secret, created on AMO's [API credentials page](https://addons.mozilla.org/developers/addon/api/key/). `resolveAmoCredentials(flag, config)` takes the first source that has either half:

| Order | Key | Secret |
|---|---|---|
| 1 | `--amo-key` | `--amo-secret` |
| 2 | `LAVADUCT_AMO_KEY` | `LAVADUCT_AMO_SECRET` |
| 3 | `WEB_EXT_API_KEY` | `WEB_EXT_API_SECRET` |
| 4 | `amo-key` in `lavaduct.config.json` | `amo-secret` in the config file |

Values are trimmed. A source with only one half set is an error naming both variables. lavaduct never pairs a key from one place with a secret from another, since that would sign as the wrong account, or fail in a confusing way. Nothing in `src/` writes the credentials to disk.

`cli.ts` resolves credentials for every run except `--analyze`. Having them set is enough for `--sign auto` to pick `amo`, with or without `--install`, so a shell that exports `LAVADUCT_AMO_KEY` uploads every conversion. Use `--sign unsigned` or `--sign temporary` to avoid that.

`--doctor` checks the credentials live with `checkAmoCredentials()`: `GET /api/v5/accounts/profile/`, reporting the account's name, username or numeric ID. It never throws.

---

## The JWT

`amoJwt(key, secret)` (`jwt.ts`) builds the token by hand with `node:crypto`, so the package needs no JWT dependency:

- Header `{"alg":"HS256","typ":"JWT"}`, base64url.
- Claims `iss` (the key), `jti` (a random UUID), `iat` (now) and `exp` (now + 300).
- HMAC-SHA256 over `header.claims` with the secret.

AMO refuses tokens whose `exp` is more than 300 s after `iat`, and it checks `iat` against its own clock. `amoFetch()` mints a fresh token for every request, polls included, so long waits never run into expiry. A 401 on upload gets the hint "check the AMO key and secret and the system clock", because a skewed clock produces the same refusal as a wrong secret. `jti` only keeps two tokens minted in the same second distinct.

---

## Add-on IDs

A Firefox add-on is identified by `browser_specific_settings.gecko.id`, and on AMO an ID belongs to whoever submits it first. If every user converting Dark Reader produced `dark-reader@lavaduct`, the first to sign would own the ID and everyone else would get a 403.

`deriveAddonId({ chromeId, name })` (`addon-id.ts`) produces `<stem>.<salt>@lavaduct` when `--addon-id` isn't given:

- The stem is the Chrome Web Store ID. For a local input without one, it is computed the way Chrome turns a key into an ID: the first 128 bits of a SHA-256 (here of the extension's name), written with the letters `a` to `p` instead of hex digits.
- The salt is 8 hex characters, created once per user in `addon-id-salt.json` in the state directory.
- The suffix is `ADDON_ID_SUFFIX` from `src/name.ts`.

So one user always gets the same ID for the same extension, which makes a new conversion an update that keeps the installed add-on's storage, and two users never collide. A typical result is 50 characters, well inside AMO's 80.

The salt is written to a temp file and published with a hard link, which fails when the file already exists, so first runs racing each other share one salt and never read it half-written (`f3ad732`). An exclusive create (`wx`), used before and still the fallback on a file system without hard links, creates the file before writing it, and a racing run that read it in between failed with the restore-or-delete error. If the file exists but doesn't hold a valid salt, the run fails rather than quietly creating a new one, because a new salt changes every derived ID and turns each future conversion into a separate add-on with empty storage. The error says to restore the file from a backup, or delete it to start over. For the same reason the suffix must never change after release; `src/name.ts` and `docs/design.md` both warn about it.

`isAmoAddonId()` is AMO's rule: at most 80 characters, either a `{UUID}` or an email-like `[A-Za-z0-9._-]*@[A-Za-z0-9._-]+`. `cli.ts` checks `--addon-id` against it before anything runs, and `signWithAmo()` checks again before uploading.

---

## The signing flow

`signWithAmo(opts)` (`amo.ts`) is called from `convert.ts` with the add-on ID, the manifest version, the credentials and a `pack(version)` callback that rewrites the staged manifest's version and repacks the `.xpi`. In order:

1. The first AMO run on a machine prints a reminder of Mozilla's add-on policies and records `amo-notice-shown.json`.
2. An ID AMO wouldn't accept is rejected locally.
3. `pack(baseVersion)` gives the `.xpi` and its SHA-256. That content hash identifies this input from here on.
4. If the signed-file cache has `<cache>/amo-signed/<id>/<hash>.xpi` with its `.json`, it is copied to `<Name>-signed.xpi` and AMO is not contacted at all.
5. If `amo-pending.json` has a submission for this ID and content hash, the run goes straight back to polling it. If AMO no longer has that version, the run says so and submits again.
6. `bumpFourthComponent()` picks the version: the manifest version if AMO hasn't seen it (according to `amo-versions.json`), otherwise the same version with a fourth component one past the highest recorded. The add-on is repacked with the new version.
7. The upload is `POST /api/v5/addons/upload/`, multipart form data with `channel=unlisted` and the file named `addon.xpi`, because AMO wants an `.xpi` file name and the local name means nothing to it. Then `GET /api/v5/addons/upload/<uuid>/` every second until `processed` is true, for at most 5 minutes.
8. `valid: false` turns the linter's errors and warnings into report issues (`category: "amo-validation"`, with file, line and description as the fix) and the run fails. Warnings on a valid upload are printed once each, with a count of places.
9. The submission is `PUT /api/v5/addons/addon/<id>/` with `{"version":{"upload":"<uuid>"}}`. This creates the add-on (201) or a new version of it (200). Unlisted add-ons need no other metadata.
10. The version goes into `amo-versions.json`, and a pending record (ID, content hash, version, version ID, status URL, time) into `amo-pending.json`, before any polling. A run killed while waiting is picked up next time.
11. `GET /api/v5/addons/addon/<id>/versions/<versionId>/` is polled every 5 seconds. `file.status` of `public` means signed; `disabled` means rejected.
12. `file.url` is downloaded with the JWT header, because unlisted files are only served to their developer. The bytes go into the cache (`.xpi` written before `.json`, both by temp file and rename, so a reader never finds metadata without the file) and to `<outDir>/<Name>-signed.xpi`. The pending record is dropped.

The outcome is `signed`, `pending` or `rejected`. With `--install`, `convert.ts` installs a signed file through Firefox's prompt. For pending it fails after the status URL has been printed. For a rejection it appends the issues to the report file in the output directory, prints them and fails. If the version AMO signed differs from the manifest version, the report is rewritten with the signed version.

| Timer | Value | Constant |
|---|---|---|
| Upload status poll | 1 s | `UPLOAD_POLL_MS` |
| Validation timeout (throws) | 5 min | `VALIDATION_TIMEOUT_MS` |
| Signing status poll | 5 s | `DEFAULT_POLL_MS` |
| Wait for signature before "pending" | 15 min | `DEFAULT_APPROVAL_TIMEOUT_MS` |
| Version resubmissions after "already exists" | 5 | `MAX_VERSION_RETRIES` |
| 429 without usable `Retry-After` | 60 s | `DEFAULT_RETRY_AFTER_SECONDS` |

`convert.ts` doesn't pass `approvalTimeoutMs` or `pollMs`, so the defaults are what users get. `baseUrl` is only overridden by the tests, which run against a fake AMO server (`test/amo-sign.test.js`).

---

## Why versions get bumped

AMO never accepts a version number twice for the same add-on, even a version that was rejected or deleted. Chrome extensions often ship changed code under an unchanged version, and a lavaduct update can change the converted output without the extension changing at all. Either way the same version would be submitted again.

`amo-versions.json` remembers every version submitted per ID. When the version is taken, lavaduct adds or raises a fourth component: `1.2.3` becomes `1.2.3.1`, then `1.2.3.2`; `1.2` becomes `1.2.0.1`. The highest recorded fourth component under that prefix is the starting point. Components stay within MV3's nine-digit limit. A version that already has four components can't be bumped, and the run fails with the hint to pass `--addon-version <x.y.z.w>` with a version never used on AMO.

The local record can be incomplete: a different machine, a wiped state directory, or an upload made with web-ext. AMO's answer is then a 409 whose message contains "already exists" or "uploaded before". lavaduct records the version, bumps, repacks and uploads again, up to five times, then gives up with the same `--addon-version` hint. The match is on English wording, so every request sends `Accept-Language: en-US`; AMO localizes its error messages.

---

## Errors and what AMO rejects

AMO's errors are Django REST Framework payloads: `{"detail": "..."}` or field names mapped to lists of messages, sometimes nested. `messagesOf()` flattens all of them into one line.

| Where | AMO's answer | What lavaduct does |
|---|---|---|
| Before upload | ID not `{UUID}` or `name@domain`, or over 80 characters | Rejected locally with the format rule |
| Before upload | A `.js`, `.mjs`, `.jsm`, `.html`, `.htm`, `.json`, `.properties`, `.ftl` or `.dtd` file of 5 MiB or more in the staged add-on, which addons-linter refuses as `FILE_TOO_LARGE` | Stops with exit 1 and uploads nothing, even with `--force` (`acc9489`, `test/amo-text-file-too-large.test.js`). LastPass, Loom and Honey ship such bundles; use the unsigned or temporary route |
| Upload | 401 | Rejected; check key, secret and system clock |
| Upload | Other 4xx | Rejected with AMO's message |
| Upload | 5xx, or no `uuid` | Throws (AMO-side failure) |
| Validation | `valid: false` | Rejected; linter errors and warnings become report issues |
| Validation | Not processed after 5 min | Throws: try again later |
| Submit | 403 with `is_disabled_by_mozilla: true` | Rejected: Mozilla disabled the add-on, so it takes no new versions; pass a new `--addon-id` (`8f31d17`) |
| Submit | Other 403 | Rejected: the ID belongs to another AMO account; use its credentials or pass a different `--addon-id` |
| Submit | 409 "already exists" / "uploaded before" | Bump the fourth component and resubmit |
| Submit | 409 "duplicate add-on id" | Rejected: an add-on with that ID was deleted or blocked, and AMO never reuses the ID; pass a new `--addon-id` |
| Submit | Other 4xx | Rejected with AMO's message |
| Submit | 5xx | Throws |
| Poll | `file.status: "disabled"` | Rejected; the status URL has the reason |
| Poll | 404 | Treated as "AMO no longer has this version" (see below) |
| Poll | Other non-2xx | Throws |
| Any request | Network failure, including a connection dropped partway through a response | Throws "Couldn't reach AMO at …" with the underlying cause (`3a9c10d`). Nothing partial reaches the output or the cache. |

A thrown error ends the run, but anything AMO accepted before that is still in `amo-pending.json`, so the next run resumes it. The exception is a lost submit response: if AMO created the version but its answer never arrived, nothing was recorded, and the next run gets a 409 for that version and signs a bumped one instead.

Beyond the protocol, Mozilla's policies apply. Unlisted add-ons are signed automatically, but they can be reviewed after signing, and a signed add-on can be disabled later. Obfuscated or minified code may be rejected, and from 2026-12-01 Mozilla requires the source code for machine-generated or minified code. Most Chrome Web Store extensions ship minified bundles, and lavaduct has no source to supply. That is what the one-time `POLICY_NOTICE` says, with a link to the [add-on policies](https://extensionworkshop.com/documentation/publish/add-on-policies/). The README adds that only extensions you may redistribute should be submitted.

AMO also wants `data_collection_permissions` in the manifest of new add-ons. lavaduct can't know what a third-party extension collects, so it only writes the key with `--data-collection` and otherwise passes AMO's validation warning on (README; see [[Manifest Transform]]).

### Rate limits

`amoFetch()` retries any 429 after its `Retry-After`, read either as seconds or as an HTTP date, at least 1 s, and 60 s when the header is missing or unparseable. It prints how long it will wait, in seconds below two minutes and minutes above. AMO allows about ten submissions per user per hour (README, `docs/design.md`), so a batch conversion will hit this and wait. The loop has no cap: lavaduct keeps waiting for as long as AMO keeps answering 429.

### Pending signatures

If AMO hasn't signed within 15 minutes, the outcome is `pending`: the run prints the status URL, exits 1, and leaves the pending record in place. Running the same command again finds the record by add-on ID and content hash and resumes polling instead of uploading again. The content hash is taken at the base version, so the lookup works even after a bump.

### The 404 problem

The README notes that, as of late October 2026, AMO answers 404 when a client polls an unlisted version for its status ([web-ext#3913](https://github.com/mozilla/web-ext/issues/3913)). `awaitSignature()` reads a 404 as "AMO no longer has this version", drops the pending record, and returns nothing. On a fresh submission the run then reports "AMO lost track of version X right after accepting it" and points at the status URL. Because the version was already recorded as used, the next run bumps to a new fourth component and uploads again, which costs another submission against the hourly limit. When this happens, the signed file can still be downloaded from the Developer Hub.

---

## Listed versus unlisted

AMO has two channels. Listed add-ons appear publicly on addons.mozilla.org, need listing metadata, and go through review before they are public. Unlisted add-ons are signed for self-distribution, need no metadata beyond the upload, and never appear on the site. lavaduct only uses the unlisted channel: `uploadForValidation()` hard-codes `channel=unlisted`, and there is no flag for listed. A converted extension is someone else's product, and publishing it on AMO is the original developer's call. Signing is all lavaduct needs.

---

## State and cache files

| File | Directory | Contents |
|---|---|---|
| `addon-id-salt.json` | state | The per-user salt in derived IDs. Must not change. |
| `amo-versions.json` | state | Every version submitted, per add-on ID. Kept when the add-on is uninstalled, because AMO never forgets a version. |
| `amo-pending.json` | state | Submissions accepted but not yet signed |
| `amo-state.lock` | state | A directory held while `amo-versions.json` or `amo-pending.json` is rewritten, so runs signing at the same time don't overwrite each other's records. A waiting run polls every 10 ms, and a lock older than 10 s is taken as left by a run that died and is removed (`8c5b600`). Every state file is written to a temp file and renamed into place; on Windows, which refuses a rename onto a file another run is replacing at that moment, the rename is retried for up to two seconds. |
| `amo-notice-shown.json` | state | When the policy notice was shown |
| `amo-signed/<id>/<sha256>.xpi`, `.json` | cache | Signed files and the version AMO signed them as |

The state and cache directories per OS are listed on [[Install and Profiles]]. `--uninstall` calls `removeSignedCache()` for the add-on's ID; the version history stays.

A cache hit is trusted as is. If Mozilla disables a version after signing, a re-run of the same input still copies the cached file. Changing the input, or uninstalling the add-on (which clears its cache), forces a new submission.

---

### See also
- [[Install and Profiles]]: route selection and installing the signed `.xpi`
- [[CLI Reference]]: `--sign`, `--amo-key`, `--amo-secret`, `--addon-id`, `--addon-version`, `--data-collection`, `--doctor`
- [[Manifest Transform]]: the gecko ID, version normalization and `data_collection_permissions`
- [[Limitations and FAQ]]

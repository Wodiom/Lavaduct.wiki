# OAuth Bridge

Chrome extensions have two ways of signing people in that a conversion has to care about. Some call `chrome.identity`: `getAuthToken` for a Google account, `launchWebAuthFlow` for any OAuth provider. Others let their own web service talk to them. The service's site is listed in the manifest's `externally_connectable`, and after the login its page calls `chrome.runtime.sendMessage(<extension id>, …)` to hand the result to the extension. Firefox implements part of the first and none of the second.

lavaduct covers them in two places:

- The `chrome.identity` members Firefox lacks are part of the [[Runtime Shim]] (`installIdentity` in `src/runtime/firefox-compat-shim.js`, `d8947c5`).
- The page bridge, which carries `externally_connectable` messages, is `applyOAuthBridge` in `src/runtime/oauth-bridge.ts` plus three templates in `src/templates/` (`4964200`).

The module keeps its name from viaduct-cli, where the bridge also rebuilt `chrome.identity` in a polyfill of its own. `4964200` deleted that polyfill when it rewrote the bridge for Firefox, so `oauth-bridge.ts` does no OAuth itself; its flag is still `--no-oauth-bridge`. Both halves depend on the extension's Chrome ID, which has its own section below.

## What can't work

No converter can change what an OAuth provider accepts. A client is registered with the provider against fixed redirect URIs, and for a Chrome extension those name the Chrome extension: `https://<chrome id>.chromiumapp.org/` for `launchWebAuthFlow`, or a page of the extension such as `chrome-extension://<chrome id>/oauth_callback.html`.

- Firefox's `launchWebAuthFlow` completes on Firefox's own redirect address, the one `identity.getRedirectURL()` returns (`https://<hash>.extensions.allizom.org/`), not on Chrome's `chromiumapp.org` one. A provider that has only the Chrome address registered refuses the flow until the extension's developer registers Firefox's. The analyzer says so wherever the code calls `chrome.identity.launchWebAuthFlow`.
- `getAuthToken` goes through Firefox's loopback redirect for Google, `http://127.0.0.1/mozoauth2/<hash>`. Firefox completes that flow, but Google refuses the loopback for a Chrome extension's OAuth client (`invalid_request`), and refuses `getRedirectURL()`'s address too (`redirect_uri_mismatch`). With the client in the manifest's `oauth2`, Google sign-in doesn't complete: the window shows Google's error page and the call fails once it's closed. It works only for a client that allows the loopback redirect. There is no browser account behind it either, so `onSignInChanged` never fires and `getAccounts` doesn't exist.
- A `chrome-extension://<chrome id>/…` redirect URI in the code stays exactly as written ([[Input Handling]]), because the provider compares it with what was registered, and a rewritten one fails as "Redirect URI … is not supported by client". If the provider then sends the browser to that address, the login ends on a page Firefox can't load: Firefox has no `chrome-extension:` scheme, and nothing in lavaduct catches the navigation. Such a login completes only when the provider's page hands the result to the extension by message, which is what the page bridge carries.
- A page on a bridged site can send messages but can't open a port. `runtime.connect` from the page returns an inert port that never connects, and `onConnectExternal` never hears from web pages.
- Without a Chrome ID (an unpacked or zipped extension with no `key` in its manifest), the page bridge can't tell messages for this extension from messages for another, sites the add-on frames aren't looked after, and no Chrome origin can be given to the add-on's backends.
- `externally_connectable.ids` names Chrome extension IDs, which other add-ons don't have in Firefox. Firefox has no `externally_connectable`, so the shim filters the senders itself: the add-on's `onMessageExternal` and `onConnectExternal` listeners hear only the senders `ids` lists, none without `ids` and all for `"*"`, and a lavaduct-converted sender matches by the Chrome ID its add-on ID starts with (`b6b4b0c`, [[Firefox Quirks]] E10). A native Firefox build of a listed extension has another ID and is refused. The analyzer's warning says so (`1c577a3`); under `--no-shim` it warns instead that any add-on may message this one.

[[Limitations and FAQ]] collects the rest of what conversion can't fix.

## chrome.identity

| Member | In Firefox | Kind | What lavaduct does | Commit |
|---|---|---|---|---|
| `getRedirectURL` | Yes | | Nothing | |
| `launchWebAuthFlow` | Yes | | Nothing | |
| `getAuthToken` | No | backfill | Google's token flow over `launchWebAuthFlow` | `d8947c5` |
| `removeCachedAuthToken`, `clearAllCachedAuthTokens` | No | backfill | Edit the shim's token cache | `d8947c5` |
| `getProfileUserInfo` | No | backfill | Google's userinfo endpoint, with a cached token | `d8947c5` |
| `onSignInChanged` | No | backfill | An event that never fires, so adding a listener doesn't throw | `d8947c5` |
| `AccountStatus` | No | backfill | Chrome's enum object, `{ SYNC, ANY }` | `4473416` |
| `getAccounts` | No | | Nothing; the analyzer notes that Firefox has no list of signed-in browser accounts | |

The methods and the event go in only where `identity.launchWebAuthFlow` exists, and `AccountStatus` wherever `identity` does, which in both cases means the extension pages and background of an add-on with the `identity` permission. Each is defined only where Firefox has nothing of that name.

### How getAuthToken gets a token

1. The OAuth client comes from the manifest's `oauth2`. Firefox's `getManifest()` leaves out keys it doesn't know, `oauth2` among them, so when it's missing there the shim fetches the packaged `manifest.json`, where the conversion leaves the key alone. Without a `client_id` the call rejects with Chrome's `Invalid OAuth2 Client ID.`
2. The scopes are the call's `scopes`, or the manifest's. Sorted and joined, they key the cache. A cached token is returned while it has more than a minute left, and overlapping calls for the same scopes and the same `interactive` share one flow. An interactive call made while a silent one is running starts its own flow, which can open the sign-in window the silent one can't (`81463d2`).
3. The flow is Google's implicit grant: `https://accounts.google.com/o/oauth2/v2/auth` with the client ID, `response_type=token`, the loopback redirect, the scopes and `include_granted_scopes=true`, plus `prompt=none` unless `interactive` is true and `login_hint` when `account.id` is given. `launchWebAuthFlow` runs it with the same `interactive`.
4. The token is read from the redirect's fragment, or from its query when the fragment has neither a token nor an error. An `error` rejects as `OAuth2 request failed: <error> (<description>)`. The granted scopes come from the redirect's `scope`, and the token lasts `expires_in` seconds, or an hour when that is missing.
5. A promise caller gets `{ token, grantedScopes }`. A callback gets `(token, grantedScopes)` as two arguments, as Chrome passes them, and on failure it runs with `runtime.lastError` set only while the callback runs.

The loopback address is `http://127.0.0.1/mozoauth2/` followed by the first label of `getRedirectURL()`'s host. Firefox's `launchWebAuthFlow` accepts it because the auth URL names it in `redirect_uri`, and intercepts it with nothing listening on port 80 (measured in Firefox 160, `test/firefox-identity-loopback.test.js`, `59baf42`). Google refuses it for Chrome extension clients (`invalid_request`, measured in November 2026 for the clients of four corpus extensions); see [[Firefox Quirks]] F2. The shim's comment says so since `c866e4f`.

Tokens are cached in `storage.session` under `__identityShimTokens`. The cache outlives the event page, the way Chrome's outlives its service worker, and the background and the extension's pages share it. Every call reads it fresh, and updates go through a queue so two flows finishing together don't drop each other's token. Without `storage.session` the cache lives in memory, one per context.

`removeCachedAuthToken({ token })` deletes every entry holding that token, and `clearAllCachedAuthTokens()` empties the cache.

`getProfileUserInfo()` looks for a live cached token whose scopes include `email`, `openid`, `profile`, or a `userinfo.email` or `userinfo.profile` scope, and asks `https://www.googleapis.com/oauth2/v3/userinfo` with it. It returns `{ email, id }` from Google's `email` and `sub`, or empty strings when there is no such token or the request fails. Chrome wants the `identity.email` permission for the email; Firefox doesn't know that permission, so the conversion drops it and the report marks it shimmed.

## The extension's Chrome ID

### Deriving it

`deriveChromeId(manifest)` in `oauth-bridge.ts` follows Chrome's rule: decode the manifest's base64 `key` (a DER public key), hash it with SHA-256, keep the first 16 bytes, and write each 4-bit half as a letter from `a` to `p`. It returns `undefined` for a manifest without a key, or with a key that decodes to nothing. `Buffer.from(…, "base64")` never throws, so that length check is the guard against a malformed key (`18321aa`, from viaduct-cli).

Web Store manifests ship without `key`, but the CRX they come in carries the public key. For a `.crx` input, and a Web Store download is one, the extractor reads the key from the header and writes it into `manifest.json` when the manifest has none: inline in a CRX2, and in a CRX3 the `AsymmetricKeyProof` whose hash matches the signed `crx_id` ([[Input Handling]]). A `.zip` or an unpacked directory has a Chrome ID only if its manifest has a `key`.

`load()` in `convert.ts` derives the ID once, from the source manifest. `transformManifest` returns a copy without `key`, and everything after it works on that copy, so the ID is passed down instead of being derived again.

### What uses it

| Consumer | Use |
|---|---|
| `deriveAddonId` (`src/sign/addon-id.ts`) | The stem of the default add-on ID |
| The page bridge (`lavaduct-page-bridge.js`) | Telling messages for this extension from messages for another |
| `framedSites`, `frame-grants-bg.js`, `frame-view-page.js` | The Chrome origin a framed site allows and checks for |
| Shim `CONFIG.extensionId` | Recognizing `chrome-extension://<id>/_favicon/` URLs, and the `Origin` set on requests to the add-on's backends |
| `registerNativeHosts` (`src/firefox/native-hosts.ts`) | Finding Chrome host manifests whose `allowed_origins` name `chrome-extension://<id>/` |

### The add-on ID

Firefox identifies an add-on by `browser_specific_settings.gecko.id`, and on AMO an ID belongs to whoever submits it first. Without `--addon-id`, `deriveAddonId` builds `<chrome id>.<salt>@lavaduct` (`1167358`). The salt is 8 hex digits created once per user in the state directory (`addon-id-salt.json`, published with a hard link so two first runs can't hand out different salts or read a half-written file). The same user always gets the same ID for the same extension, so a new conversion updates the installed add-on and keeps its data, and two users converting the same extension never collide on AMO. A local input without a Chrome ID gets a stem built the way Chrome builds an ID, but from the extension's name instead of a key: the first 128 bits of its SHA-256, written with `a` to `p`. An ID longer than 80 characters, or one AMO wouldn't accept, is an error that points at `--addon-id`. The `@lavaduct` suffix comes from `ADDON_ID_SUFFIX` in `src/name.ts` and can't change once add-ons are signed with it. [[AMO Signing]] covers the rest.

### runtime.id in Firefox

In Firefox `runtime.id` is that gecko ID, and the host of every extension page is a random per-install UUID. Neither is the Chrome ID, which is why the bridge and the frame code have it baked in at conversion rather than reading anything at runtime. The page bridge doesn't put `chrome.runtime.id` on web pages either, since Chrome exposes no extension ID to them.

## The page bridge

Chrome gives every page on a site listed in `externally_connectable.matches`, in any frame, `chrome.runtime.sendMessage(<extension id>, message, callback)`, and delivers the message to the extension's `runtime.onMessageExternal` listeners. Firefox ignores the key, with a warning, and gives web pages no `chrome.runtime` at all. A login page that hands its result over this way has no one to hand it to.

### When it is wired

`buildAddon` calls `applyOAuthBridge(stageDir, manifest, chromeId)` after the manifest transform and the DNR step and before `wireBackground`, unless `--no-oauth-bridge` is set. It does nothing without a non-empty `externally_connectable.matches`. With matches but no background (no `service_worker`, `scripts` or `page`), it stages nothing and reports `Page bridge skipped: the extension has no background to receive messages from externally_connectable pages.`

### What it changes

| Change | Detail |
|---|---|
| Three files staged | `lavaduct-page-bridge.js`, `lavaduct-page-bridge-cs.js` and `lavaduct-page-bridge-bg.js`, with the Chrome ID and the channel filled in |
| Two `content_scripts` entries, put first | The relay, then the page-world script with `world: "MAIN"`, both with `run_at: "document_start"` and `all_frames: true`, on `externally_connectable.matches` adapted for Firefox (see below) |
| The receiver loaded ahead of the background code | See [Loading the receiver first](#loading-the-receiver-first) |
| `externally_connectable` removed | Firefox only warns about it, and the bridge replaces it |
| For framed sites only | `webRequest`, `webRequestBlocking`, `declarativeNetRequestWithHostAccess` and host access to each site ([[Runtime Shim]]) |

Chrome parses `externally_connectable.matches` with every scheme allowed and accepts a port wildcard, so `http://localhost:*/*` and `chrome://newtab/*` are valid there. In `content_scripts`, one pattern Firefox's grammar refuses makes it refuse the whole add-on. `bridgedMatches` drops a port wildcard's port, which in Firefox matches every port, and leaves out any other pattern `matchPatternError` rejects, with a note naming it. When nothing is left, the bridge is skipped with `Page bridge skipped: Firefox refuses every externally_connectable pattern as a content-script match: …` (`4eac6af`). A concrete port (`http://localhost:3000/*`) is kept as written; Firefox never matches it, but dropping the port would let every local port message the add-on.

Running it again changes nothing. The content-script entries are skipped when any entry already lists the page script, and the receiver goes in only where it isn't already.

### The three scripts

| File | Runs in | Job |
|---|---|---|
| `lavaduct-page-bridge.js` | The page's own world (`world: "MAIN"`) | Provides `chrome.runtime.sendMessage` and passes each message to the relay |
| `lavaduct-page-bridge-cs.js` | Isolated content-script world | Carries each request to the background over a port and hands the answer back to the page |
| `lavaduct-page-bridge-bg.js` | Background, before the add-on's own code | Captures the add-on's `onMessageExternal` listeners and feeds them what the relay brings |

### A message from the page

```mermaid
sequenceDiagram
  participant P as Page script
  participant C as Relay
  participant B as Receiver
  participant L as onMessageExternal listeners
  P->>C: CustomEvent request (reqId, message as JSON)
  C->>B: runtime.connect, name __pageBridge, then the payload
  B->>L: listener(payload, sender, sendResponse)
  L-->>B: sendResponse(value), true, or a promise
  B-->>C: the reply on the same port
  C-->>P: CustomEvent response (reqId, response or error)
  Note over P: resolves the promise or runs the callback
```

### DOM events between the page and the relay

The page script and the relay talk through `CustomEvent`s on `window` whose `detail` is a JSON string, named `__pageBridge:<channel>:request` and `__pageBridge:<channel>:response`. Unlike `window.postMessage`, no other frame can dispatch them. And in Firefox a message posted by a content script arrives with no `source` and an empty `origin`, so it couldn't be checked anyway (`4964200`).

### One port per request

The relay opens a `runtime.connect({ name: "__pageBridge" })` port for each request instead of using `runtime.sendMessage`. In Firefox the first `onMessage` listener to return a promise answers a message, and an extension's async listeners return one for every message, so a `sendMessage` relay would get their `undefined` instead of the real answer. The receiver ignores ports with any other name, so the extension's own ports are untouched.

In Chrome a web page's message never reaches `runtime.onConnect`, so an extension's `onConnect` listener may take every port for itself: keep one per tab, or disconnect a name it doesn't know. In Firefox the relay's port reached them, and a listener that turned it away cost the page its answer ("The extension closed the connection without answering."). The receiver wraps `onConnect.addListener` so the extension's listeners never see a `__pageBridge` port; `removeListener` and `hasListener` take the extension's own functions, and if the event's methods can't be replaced a forwarding event takes its place (`449b3aa`).

### JSON messages

Messages cross as JSON, as Chrome serializes external messages too. A message that can't be serialized rejects in the page with `Message could not be serialized: …`. The receiver sends the answer through `JSON.stringify` before posting it, because Firefox's `port.postMessage` structured-clones and throws on a function where Chrome's JSON drops it; functions and `undefined` members drop out and `toJSON` applies. An answer JSON can't hold (a cycle, a `BigInt`) comes back as an error at once instead of a 30-second timeout (`3c66dfd`).

### Telling extensions apart

The Chrome ID is baked into the page script. A `sendMessage` addressed to another ID goes to whichever converted add-on bridged the page before this one, and when there is none it fails the way Chrome's does when no such extension is installed: `Could not establish connection. Receiving end does not exist.` The add-on never hears it.

Several converted add-ons can bridge the same page. Each has its own channel, the first 16 hex digits of a SHA-256 over the Chrome ID, the extension's name and its matches, derived rather than random so the packed add-on comes out the same on every run. They share one state object on the page's `chrome.runtime`. Without a Chrome ID the page script takes every message, whatever extension it is addressed to, including messages meant for another converted add-on that bridged the page earlier.

### Callbacks, lastError and timeouts

`sendMessage` takes both of Chrome's shapes, `(extensionId, message[, options][, callback])` and `(message[, callback])`, and returns a promise when there is no callback. Where the page has no `runtime.lastError`, the bridge defines a getter that is set only while a callback runs, as Chrome's is. Chrome keeps a page's message open for as long as a listener holds an answer, and a sign-in the user finishes in another window can take minutes. The relay acknowledges each request at once and then waits for the answer or for the port to close, so the page's own 31-second deadline only covers a request no relay picked up. While a listener holds an answer, the background calls `runtime.getPlatformInfo()` every 20 seconds, because Firefox suspends an idle event page after 30 seconds even with the relay's port open ([[Firefox Quirks]] E11). Until `a6f7155` the relay gave up after 30 seconds and the page after 31.

### The sender the listeners see

The receiver hands listeners what Chrome reports for a message from a web page, built from the relay port's sender: `url`, `origin`, `tab`, `frameId`, and `documentId` when Firefox provides one. There is no extension `id`.

### Answering like Chrome

A listener answers with `sendResponse`, keeps the channel open by returning `true`, or returns a promise. If none of them will answer, the page gets `undefined` at once instead of waiting out a timeout. A promise that rejects answers `undefined`. A listener that throws is logged with `console.error`, and the others still run.

### Loading the receiver first

The receiver has to run before the extension's background code, because it captures listeners as the extension adds them. It replaces `onMessageExternal.addListener` and `removeListener` with versions that record the function and still register it with Firefox, so genuine messages from other add-ons keep arriving. If the event's methods can't be replaced, it puts a forwarding event in place of `runtime.onMessageExternal`. A guard (`__pageBridgeReceiver`) keeps a second evaluation from wrapping again. The worker and page paths come from the untrusted manifest, so `wireReceiver` resolves them with `resolveInside` and never writes to one that leads out of the staged directory (`e5f3c9b`). `wireReceiver` puts the receiver first for each kind of background:

| Background | How the receiver goes in |
|---|---|
| Classic service worker | `importScripts("/lavaduct-page-bridge-bg.js");` after the worker's directive prologue, which `wireBackground` then hoists like any other target, giving `[shim, receiver, …, worker]`. Code placed ahead of `"use strict"` would turn the directive into a plain expression and cost the worker its strict mode (`directivePrologueEnd`). A `"use strict"` without a semicolon still ends the prologue when a comment follows it on the same or the next line (`319a6ea`) |
| Module service worker | An `import` of the receiver at the top of the worker, as a path relative to the worker's directory (`import "./lavaduct-page-bridge-bg.js";` for a worker at the root, `"../lavaduct-page-bridge-bg.js"` one level down); a module's imports run before its body |
| `background.scripts` | Right after the shim, or first when the shim isn't there yet (`wireBackground` puts the shim ahead of it later) |
| `background.page` | `<script src="/lavaduct-page-bridge-bg.js"></script>` at the top of `<head>` |

### Every frame, relay first

Chrome gives `chrome.runtime` to every frame on a matched origin, so both entries use `all_frames: true`. The relay comes first because in a frame of the add-on's own page it hands the page script the add-on's origin before any of the page's scripts run (`c9265c8`; until then both entries ran in the top frame only, page script first). The page-world entry needs Firefox 128 or later, the first release that runs `world: "MAIN"` content scripts; lavaduct's default minimum, 153, is well above that.

The bridge's two entries are added after the manifest transform has put the shim into the add-on's content scripts, so neither carries the shim.

### Sites the add-on frames

When the Chrome ID is known and the add-on's own pages frame a bridged site, `applyOAuthBridge` also splices in the frame code: `frame-grants-bg.js` lets the frame load where the site's `frame-ancestors` names the Chrome origin, and `frame-view-cs.js` with `frame-view-page.js` show the framed page its parent as `chrome-extension://<id>`. The conversion adds the permissions that needs and prints a line naming each site and what it relaxes for that frame: only the site's `frame-ancestors` (plus the add-on), `object-src` and `base-uri` are kept. [[Runtime Shim]] has the details.

## What the report says

- The analysis lists `externally_connectable.matches` as a shimmed info issue: Firefox doesn't support the key, the page bridge relays the sites' `runtime.sendMessage` calls, and a port from `runtime.connect` never connects (`src/manifest/manifest.ts`).
- `externally_connectable.ids` with real IDs is a warning.
- The conversion prints `Page bridge wired for externally_connectable pages: <matches>`, and for framed sites a second line naming each host and what is relaxed.

## Turning it off

`--no-oauth-bridge` (`oauthBridge: false`) skips `applyOAuthBridge`: no bridge files, no content-script entries, no frame grants. `externally_connectable` then stays in the manifest, where Firefox ignores it. The `chrome.identity` backfills belong to the shim and stay; only `--no-shim` removes them. See [[CLI Reference]].

## Tests

| Test | What it pins |
|---|---|
| `oauth-bridge.test.js` | Wiring for each kind of background, idempotency, permissions for framed sites, and the message path in `node:vm`: answers, promises, an async `onMessage` listener that can't swallow the answer, the extension's own ports untouched, messages for other IDs |
| `frame-grants.test.js` | Frame grants and frame view |
| `firefox-framed-site.test.js` | The bridge and the frame code in a real headless Firefox (skips without one) |
| `shim-identity.test.js` | `getAuthToken`, the cache, callbacks, `getProfileUserInfo`, and no `identity` without the permission |
| `firefox-identity-loopback.test.js` | In Firefox, the loopback flow end to end against a stand-in provider: the token through the flow window, then a silent call from the cache |
| `addon-id-derive.test.js` | `deriveAddonId` |
| `input-extract.test.js` | The public key a CRX gains on extraction |
| `input-stage.test.js` | A concrete `chrome-extension://<id>/` redirect URI left alone |
| `oauth-bridge-firefox-match-patterns.test.js` | Port wildcards and Chrome-only schemes in `externally_connectable.matches` become patterns Firefox accepts, checked by a real install |
| `oauth-bridge-directive-comment.test.js` | A semicolon-less `"use strict"` followed by a comment stays the worker's first statement |
| `oauth-bridge-background-outside-stage.test.js` | A background path leading out of the staged directory is never written to |
| `page-bridge-json-response.test.js` | An answer holding a function reaches the page without it; one JSON can't hold fails at once |
| `firefox-page-bridge-onconnect.test.js` | The extension's `onConnect` listeners never see the relay's ports, in a sandbox and in a real Firefox |

No unit test checks `deriveChromeId` against a known extension ID; `firefox-framed-site.test.js` only uses it to build its fixture.

## Where the docs and the code disagree

The README's description of the bridge matches the code: it carries `runtime.sendMessage`, and a port from `runtime.connect` never connects. Three things in the source are out of step:

- `ShimConfig.extensionId` in `src/runtime/shim.ts` documents only the favicon use; the shim also uses the ID for the `Origin` it sets on requests to the add-on's backends.
- `debug-ring.js` turns on the page bridge's logging only where the shim runs. The page script runs in the page's world and the relay's entry carries no shim, so neither logs in a `--debug` build unless one of the add-on's own content scripts brings the shim into the same frame ([[Runtime Shim]]).
- The analysis reports `externally_connectable.matches` as relayed by the page bridge even under `--no-oauth-bridge`, because the manifest analysis (`issuesOf` in `convert.ts`) never sees that option.

## Related pages

- [[Runtime Shim]]: the `chrome.identity` backfills in context, the frame grants and frame view, and the debug log.
- [[AMO Signing]]: add-on IDs and the salt.
- [[Input Handling]]: recovering the public key from a CRX, and the `chrome-extension:` rewrites that leave redirect URIs alone.
- [[Manifest Transform]]: what else happens to `externally_connectable`, permissions and content scripts.
- [[Limitations and FAQ]]: what conversion can't fix.

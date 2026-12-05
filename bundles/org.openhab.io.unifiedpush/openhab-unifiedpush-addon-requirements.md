# Requirements: openHAB UnifiedPush add-on (`org.openhab.io.unifiedpush`)

Status: **Draft** · 2026-12-01, reviewed 2026-12-05 (see 11) · Author: Dominik
Heidinger (GitHub `Dominik-h-hub`), Sailfish OS app maintainer, agreed in the
openHAB community thread with an openHAB maintainer.

This document is the starting point for implementing the add-on in a clone of
`openhab-addons`. It collects everything decided so far. Points marked
**(verify)** are assumptions that must be checked against the current
openHAB core / add-on code before relying on them.

---

## 1. Goal

Push notifications from openHAB rules to devices **without Firebase and without
openHAB Cloud**, using the open standards UnifiedPush / WebPush:

- RFC 8030 – Generic Event Delivery Using HTTP Push
- RFC 8291 – Message Encryption for Web Push (`aes128gcm`)
- RFC 8292 – VAPID (Voluntary Application Server Identification)

The openHAB server sends the push **directly** to the push service the device
chose (Mozilla Autopush, ntfy, Nextcloud, …). openHAB Cloud is not involved,
except as the existing reverse proxy when a device registers from outside the
home network.

Target clients:

- **Sailfish OS app** (`harbour-openhab`): receives via the distributor
  **Foghorn**, through a background service of the app.
- **Android app, F-Droid flavour** (no Firebase there): via any UnifiedPush
  distributor (ntfy, …). Coordinate with the Android team – this is likely the
  bigger user group.
- Any other UnifiedPush/WebPush client later.

## 2. Decisions already made

| # | Decision | Source |
|---|---|---|
| D-1 | Implemented as an **IO add-on** `org.openhab.io.unifiedpush`, not as a change to openHAB Cloud (a second push provider in the cloud would need DB-schema and logic rework). | maintainer |
| D-2 | Use **`org.openhab.io.openhabcloud`** as template for how notification actions are exposed and sent. | maintainer |
| D-3 | The add-on exposes its **own REST endpoints** for device registration. They work locally and through the existing cloud proxy (`myopenhab.org/rest/...`) without cloud changes. | maintainer |
| D-4 | The REST endpoints are registered with **openHAB's REST (JAX-RS) infrastructure**, so the **built-in auth filters** do authentication. The add-on never validates credentials itself. | maintainer |
| D-5 | Authentication of the device: **openHAB API token only**, sent as **`X-OPENHAB-TOKEN`** header (works locally and through the cloud proxy; the cloud forwards it – confirmed by maintainer). Basic auth is not needed (it is occupied by the cloud login when going through the proxy). | thread |
| D-6 | Better UX (optional, later): obtain the token via openHAB's **built-in OAuth flow** in an embedded browser, like the MCP add-on does for third parties. The add-on itself must not care which kind of token was used. | maintainer |
| D-7 | Recipient = **openHAB user name** (the user the token belongs to). | thread |
| D-8 | **Own action names**, no clash with the cloud's `sendNotification` in DSL rules: `sendUnifiedPushNotification(user, …)` and `sendBroadcastUnifiedPushNotification(…)` (+ hide variants, see 5). | thread |
| D-9 | **No device key / device groups.** Mirror the cloud notification structure; groups can be done in rules. | maintainer, accepted |
| D-10 | **Same message fields as openHAB Cloud notifications** (title, message, icon, tag, reference-id, on-click, media-attachment-url, action buttons, hideNotification) so existing client parsers can be reused. | thread |
| D-11 | A **GET endpoint** with the recent notifications of the calling user, as fallback/polling when push is not working. With it, clients do not need openHAB Cloud at all. | thread |
| D-12 | **Broadcasts** go to all registered devices. A device only gets them after registering once with a valid token (no anonymous sign-up). | thread |
| D-13 | Devices are **removed** when their user is deleted (and, if technically possible, when the token used for registration is revoked). | thread |

## 3. Overview

```text
Registration (once per device, again when the endpoint changes)

 Device app                     openHAB server (this add-on)        Distributor / push service
 1. GET  /rest/unifiedpush/vapid  ──►  returns VAPID public key
 2. register at distributor with VAPID key ─────────────────────────►  returns endpoint URL
 3. generate P-256 key pair + 16 byte auth secret
 4. POST /rest/unifiedpush/devices {endpoint, p256dh, auth, …}
        X-OPENHAB-TOKEN: <token>  ──►  auth filter → user "dan" → stored as dan's device

Sending

 Rule: sendUnifiedPushNotification("dan", "Garage door open", …)
   → add-on looks up dan's devices
   → per device: build JSON payload, encrypt (RFC 8291), sign VAPID JWT (RFC 8292)
   → HTTP POST to the device's endpoint
   → push service → distributor on the phone → app decrypts and shows it
```

## 4. Functional requirements

Priority: **Must** / **Should** / **Could**.

### 4.1 VAPID keys

| ID | Requirement | Prio |
|---|---|---|
| V-1 | On first start the add-on generates an ECDSA **P-256 key pair** for VAPID and persists it (openHAB `StorageService` or userdata file). It survives restarts and updates; a changed key would break all registrations. | Must |
| V-2 | Public key is served as **base64url, uncompressed point (65 bytes)** via `GET /rest/unifiedpush/vapid`. | Must |
| V-3 | VAPID `sub` claim is configurable (`mailto:` or `https:` URL). Sensible default. | Must |
| V-4 | JWT: ES256, `aud` = origin of the endpoint URL, `exp` ≤ 24 h (e.g. 12 h), cached per origin until shortly before expiry. Header `Authorization: vapid t=<jwt>, k=<publicKey>`. | Must |
| V-5 | Admin can regenerate the key (REST or console command); all devices then need to re-register (clients see this via `GET /vapid` changing). | Could |

### 4.2 Device registry

| ID | Requirement | Prio |
|---|---|---|
| R-1 | Stored per device: `deviceId` (chosen by the client, stable), `user` (from the auth context, never from the request body), `endpoint`, `p256dh`, `auth`, `deviceName`, `platform`/`app` (free text, e.g. `sailfishos`, `android-fdroid`), `vapidKey` the device registered with, `created`, `lastUpdated`, `lastSuccess`, `lastError`. | Must |
| R-2 | Registration is an **upsert** on (`user`, `deviceId`): a new endpoint or new keys replace the old ones. | Must |
| R-3 | Validation: endpoint must be `https://` (allow `http://` only via an explicit config option for local test servers), `p256dh` 65 bytes base64url, `auth` 16 bytes base64url, sane length limits. | Must |
| R-4 | Persisted (StorageService JSON), survives restarts. | Must |
| R-5 | A user can list and delete **their own** devices; admins can list and delete all. Endpoint URLs are never returned in full, at most their origin (NF-4). | Must |
| R-6 | Limit devices per user (config, default e.g. 20) to prevent abuse. | Should |
| R-7 | When a user is removed from the `UserRegistry`, their devices are deleted (registry change listener). | Must |
| R-8 | When the API token used for registration is revoked, the devices registered with it are deleted. **Verified: not feasible without a core change** (see 11, Q-3). Decided (OD-1): postponed, optional later (needs a core change); v1 stores nothing token-specific and only does R-7. | Later (optional) |
| R-9 | Push service answers **404 or 410** → device is deleted automatically (subscription gone). | Must |
| R-10 | Every endpoint except `GET /vapid` requires an **authenticated user principal**; requests without one get `401`. `@RolesAllowed` alone is not enough, because with core's default _Implicit User Role_ anonymous requests also get `Role.USER` (`AnonymousUserSecurityContext`, no principal). | Must |
| R-11 | **SSRF protection** for client-supplied endpoints: reject loopback, private (RFC 1918 / ULA) and link-local targets unless `allowPrivateEndpoints` is set; resolve and check the host at send time as well; do not follow redirects; never return the push service's response body to the caller. | Must |

### 4.3 Actions (rules)

Mirror the cloud's `NotificationAction` signatures, with own names.

| ID | Action | Prio |
|---|---|---|
| A-1 | `sendUnifiedPushNotification(user, message)` and the long form with `icon, tag, title, referenceId, onClickAction, mediaAttachmentUrl, actionButton1, actionButton2, actionButton3` – same order and meaning as the cloud's `sendNotification`. | Must |
| A-2 | `sendBroadcastUnifiedPushNotification(message)` + the same long form without `user`. | Must |
| A-3 | `hideUnifiedPushNotificationByReferenceId(user, referenceId)`, `hideBroadcastUnifiedPushNotificationByReferenceId(referenceId)`, `hideUnifiedPushNotificationByTag(user, tag)`, `hideBroadcastUnifiedPushNotificationByTag(tag)`. | Must |
| A-4 | Available in **DSL rules** **and** in scripting languages. Verified: as in `openhabcloud`, a component implementing `org.openhab.core.model.script.engine.action.ActionService` returns a class with static methods (`NotificationAction`), wired via a static setter on activate/deactivate. JS Scripting exposes action services by simple class name, so the class name is user-visible (proposed: `UnifiedPushAction` → `actions.UnifiedPushAction.sendUnifiedPushNotification(...)`). | Must |
| A-5 | Sending is **asynchronous**; the action returns immediately, never blocks the rule thread on network I/O. Errors are logged, not thrown into rules. | Must |
| A-6 | User without devices: debug log, no error; the message is still stored in the history (4.5) for the GET endpoint. Unknown user (not in `UserRegistry`): debug log, **not** stored, to keep the history bounded. | Must |
| A-7 | Optional `severity`/urgency: `tag` values like `critical`/`alarm` map to WebPush header `Urgency: high`, else `normal`. | Should |
| A-8 | **UI rule module types** (Main UI "then" actions) for send/broadcast/log/hide, as `openhabcloud` provides via `NotificationActionTypeProvider` + `NotificationModuleHandlerFactory`. Module type IDs need an own prefix (e.g. `unifiedpush.SendNotification` instead of the cloud's `notification.SendNotification`) to avoid clashes when both add-ons are installed (NF-6). Handlers call the same send logic as A-1…A-3/A-9. **Not in the first PR; added in a follow-up PR shortly after (OD-2).** | Should (follow-up PR) |
| A-9 | `sendUnifiedPushLogNotification(message[, icon, tag])`: entry only in the history, no push – mirrors the cloud's `sendLogNotification`. Like in the cloud it is visible to all users, i.e. stored with the broadcasts (`GET /notifications`). | Must (OD-3) |

Action button format as in the cloud: `"Label=command:Item:ON"`, `"Label=ui:/page/x"`, `"Label=https://…"`.

### 4.4 Push message (payload)

| ID | Requirement | Prio |
|---|---|---|
| P-1 | Payload is UTF-8 JSON, **one notification entry in the same shape as an element of openHAB Cloud's `GET /api/v1/notifications`** (see 6), so clients can reuse their cloud parser. | Must |
| P-2 | Every notification has a unique `_id` and `created` (ISO 8601 UTC, ms) – used for deduplication between push and polling on the client. `_id` uses the same format as the cloud (MongoDB ObjectId, 24 lowercase hex chars) in case clients validate it. | Must |
| P-3 | Hide commands are sent as entries with `payload.type = "hideNotification"` and `reference-id` or `tag`. | Must |
| P-4 | Encryption **RFC 8291 `aes128gcm`** (ECDH P-256 with the device's `p256dh`, HKDF-SHA256 with `auth`, AES-128-GCM, record size 4096, single record, padding delimiter `0x02`). Header `Content-Encoding: aes128gcm`. | Must |
| P-5 | Max payload ≈ 4096 bytes encrypted (≈ 3990 bytes plaintext). If the JSON is larger: first drop `actions`/`media-attachment-url`, then shorten `message`; set `"truncated": true`. The client then fetches the full entry via the GET endpoint (4.5). | Must |
| P-6 | Headers: `TTL` (config, default e.g. 86400 s), `Urgency` (A-7). Optionally `Topic` (max 32 chars, base64url, e.g. hash of `reference-id`) so an undelivered older message with the same reference-id is replaced by the push service. | Should |
| P-7 | HTTP handling: `201` ok; `404/410` → delete device (R-9); `413` → shrink further and retry once; `429/5xx` → retry with backoff honouring `Retry-After` (bounded, e.g. max 3 tries); others → log, keep `lastError` on the device. | Must |
| P-8 | Use openHAB's shared Jetty `HttpClient` from `HttpClientFactory` (no own client lifecycle), with timeouts. | Must |

### 4.5 Notification history / GET fallback

| ID | Requirement | Prio |
|---|---|---|
| H-1 | The add-on keeps the last notifications (incl. hide entries), per user plus broadcasts, bounded (config, default e.g. 100 per user and 100 broadcasts, and/or max age e.g. 30 days). | Must |
| H-2 | `GET /rest/unifiedpush/notifications?limit=N&skip=M` returns the calling user's notifications **and** broadcasts, newest first, in exactly the openHAB Cloud list format (6). `limit` default 20, max 100. | Must |
| H-3 | Optional `GET /rest/unifiedpush/notifications/{id}` for a single entry (used after `truncated`). | Should |
| H-4 | History is kept **in memory only** (thread-safe, bounded by H-1) and is lost on restart; the README states this clearly. Persistence is a possible later extension. | Must (OD-4) |

### 4.6 REST API

All under `/rest/unifiedpush`, registered via the **Jakarta RS** whiteboard of openHAB
core (namespace `jakarta.ws.rs`, not `javax`), user taken from the `SecurityContext`.
**Verified** with the existing add-on `org.openhab.io.metrics`
(`MetricsRestController`), which uses exactly this pattern:

```java
@Component(service = UnifiedPushResource.class)
@JakartarsResource
@JakartarsApplicationSelect("(" + JakartarsWhiteboardConstants.JAKARTA_RS_NAME + "=" + RESTConstants.JAX_RS_NAME + ")")
@Path("unifiedpush")
@JSONRequired
@RolesAllowed({ Role.USER, Role.ADMIN })
```

In addition, every endpoint except `GET /vapid` checks for a user principal (R-10);
admin rights via `securityContext.isUserInRole(Role.ADMIN)`.

| Method & path | Purpose | Prio |
|---|---|---|
| `GET /vapid` | `{ "publicKey": "<base64url>" }` | Must |
| `POST /devices` | Register/update own device (R-1/R-2). Body: `{ deviceId, endpoint, p256dh, auth, deviceName, platform }`. Returns the stored device. | Must |
| `GET /devices` | Own devices (admin: all, with `user`). Never return `auth`/`p256dh`; endpoint at most as origin (R-5). | Must |
| `DELETE /devices/{deviceId}` | Unregister own device. Admins can delete another user's device with `?user=<name>` (`deviceId` is only unique per user). | Must |
| `POST /devices/{deviceId}/test` | Send a test notification to the caller's **own** device; returns only the push service's HTTP status (no body, R-11). Very useful for client development. | Should |
| `GET /notifications` | History (H-2). | Must |
| `GET /notifications/{id}` | Single entry (H-3). | Should |

Errors as JSON with HTTP status (400 validation, 401/403 from auth filter, 404 unknown device).

The endpoints must also work through `https://myopenhab.org/rest/unifiedpush/...`
with the cloud login in Basic auth and the openHAB token in `X-OPENHAB-TOKEN`
(maintainer confirmed the proxy forwards it).

### 4.7 Configuration (add-on config, `addon.xml` / config description)

| Parameter | Default | Meaning |
|---|---|---|
| `vapidSubject` | e.g. `https://www.openhab.org` | VAPID `sub` (V-3) |
| `ttl` | 86400 | WebPush TTL in s |
| `maxDevicesPerUser` | 20 | R-6 |
| `historySize` | 100 | H-1 |
| `historyMaxAgeDays` | 30 | H-1 |
| `allowHttpEndpoints` | false | R-3, for local test push servers |
| `allowPrivateEndpoints` | false | R-11, allow push endpoints in private/loopback networks (self-hosted ntfy in the LAN) |

### 4.8 Non-functional

| ID | Requirement |
|---|---|
| NF-1 | **No external crypto dependency** if possible: JDK (21) has everything – `KeyPairGenerator("EC")` secp256r1, `KeyAgreement("ECDH")`, `Mac("HmacSHA256")` for HKDF, `Cipher("AES/GCM/NoPadding")`, `Signature("SHA256withECDSA")` (convert DER → raw R‖S for the JWT). Avoids BouncyCastle/OSGi/licensing trouble. If a library is used anyway, it must be EPL-compatible and embeddable. |
| NF-2 | Unit tests for encryption against the **RFC 8291 Appendix A test vector** and for the VAPID JWT; tests for registry upsert/validation, payload shrinking (P-5) and HTTP status handling (P-7) with a mocked HTTP client. |
| NF-3 | Follows openHAB add-on conventions: EPL-2.0 headers, `@NonNullByDefault`, Spotless, `README.md` with rule examples (DSL + JS), i18n properties, `addon.xml`, entry in the bundles `pom.xml` and the BOM/feature. |
| NF-4 | Logging: no endpoint URLs, keys or tokens at INFO level (endpoint URLs are secrets – anyone with the URL can push). |
| NF-5 | Thread-safe registry and history; sending in a dedicated/shared scheduler, not on the rule thread. |
| NF-6 | No dependency on `org.openhab.io.openhabcloud` at runtime – both add-ons can be installed side by side. |

## 5. Rule examples (target)

```java
// DSL
sendUnifiedPushNotification("dan", "Garage door open")
sendUnifiedPushNotification("dan", "Garage door open", "garage", "warning", "Garage",
    "garage-door", "ui:/basicui/app?sitemap=home&w=0100", null,
    "Close=command:GarageDoor:DOWN", null, null)
sendBroadcastUnifiedPushNotification("Alarm armed")
hideUnifiedPushNotificationByReferenceId("dan", "garage-door")
```

Mixed households (iOS via cloud, Sailfish/F-Droid via this add-on) need both
lines in their rules for now; a combined "notify everywhere" is out of scope (8).

## 6. Data format (compatible with openHAB Cloud)

List entry as returned by `GET /rest/unifiedpush/notifications` and sent as push payload:

```json
{
  "_id": "6751c0e2a3f4b8c9d0e1f2a3",
  "created": "2026-11-25T10:02:00.000Z",
  "message": "Garage door open",
  "severity": "warning",
  "payload": {
    "type": "notification",
    "message": "Garage door open",
    "title": "Garage",
    "icon": "garage",
    "tag": "warning",
    "reference-id": "garage-door",
    "on-click": "ui:/basicui/app?sitemap=home&w=0100",
    "media-attachment-url": "item:Cam_Snapshot",
    "actions": [ { "title": "Close", "action": "command:GarageDoor:DOWN" } ]
  }
}
```

Hide entry:

```json
{ "_id": "…", "created": "…",
  "payload": { "type": "hideNotification", "reference-id": "garage-door" } }
```

Optional top-level `"broadcast": true` and `"truncated": true`. **(verify)** the exact
field names/action format against the current openHAB Cloud server
(`openhab-cloud`, notifications model) and the Android app's `CloudNotification.kt`,
so both clients can parse cloud and add-on entries with the same code.

**Caution (review 11):** the Android app probably parses two _different_ cloud formats:
the FCM data message (flat string key/values) and the list entry of
`GET /api/v1/notifications`. Before P-1 is fixed, the Android team must say which
parser it wants to reuse for UnifiedPush payloads.

The recipient differs from the cloud: there, `userId` is the e-mail of the cloud
account; here it is the **openHAB user name** (D-7). The README must state this
clearly, so that rules are not copied 1:1.

## 7. Client side (for context, not part of the add-on)

- **Sailfish OS:** a background service (outside the store sandbox) acts as
  UnifiedPush connector for **Foghorn** (D-Bus `org.unifiedpush.Connector2`:
  `NewEndpoint`, `Message`, `Unregistered`), decrypts RFC 8291, shows a Nemo
  notification, stores it in the shared history and polls `GET /notifications`
  as fallback and for occasional reconciliation. Token: API token field in the
  app settings (later OAuth flow, D-6).
- **Android F-Droid:** UnifiedPush Android connector library; same REST calls.
- Both: dedup by `_id`; re-register whenever the distributor issues a new
  endpoint or `GET /vapid` returns a different key.

## 8. Out of scope (for now)

- Changes to openHAB Cloud or to the cloud's `sendNotification`.
- Hooking the add-on into the cloud actions so that one `sendNotification`
  reaches FCM and UnifiedPush devices (possible later via a generic
  notification extension point in core – ask maintainers once the add-on exists).
- Device groups/keys (D-9).
- Images inside the push (only the URL is passed; clients fetch it).
- Running an own push server/distributor.

## 9. Suggested implementation order

1. **Skeleton**: bundle `org.openhab.io.unifiedpush` copied in structure from
   `org.openhab.io.openhabcloud` (pom, `addon.xml`, OSGi component, config).
   Build: `mvn clean install -pl :org.openhab.io.unifiedpush`.
   Clean-up of the copied code (see 11.3) is part of this step.
1. **Crypto**: VAPID key storage + JWT, RFC 8291 encryption – with the RFC test
   vector tests first.
1. **Sender**: WebPush POST via Jetty `HttpClient`, status handling (P-7).
1. **Registry**: StorageService-backed device store, user-removal listener.
1. **REST**: `/vapid`, `/devices` (+ `/test`) via Jakarta RS whiteboard with core
   auth (mechanism verified, see 4.6), incl. R-10 and R-11.
1. **Actions**: `sendUnifiedPushNotification` & co. for DSL and scripting.
1. **History + GET** `/notifications`.
1. **End-to-end test without a phone**: subscribe to a test topic on ntfy.sh
   (or a local ntfy) with a small script that registers via REST and decrypts
   (e.g. Python `http_ece` / `cryptography`), then fire rules.
1. **Docs** (`README.md`), then a draft PR and feedback from maintainers and
   the Android team.
1. **Follow-up PR**: UI rule module types for the Main UI rule editor (A-8, OD-2),
    with own module type ID prefix `unifiedpush.`.

## 10. Open questions

| ID | Question | How to resolve | Status |
|---|---|---|---|
| Q-1 | Can an add-on still register REST resources on `/rest` with core auth (JAX-RS whiteboard, `RESTConstants.JAX_RS_NAME`)? | Look for existing add-ons doing it; ask maintainer | **Resolved**: yes, Jakarta RS, see `org.openhab.io.metrics` and 4.6 |
| Q-2 | How do DSL static actions and scripting `actions` get registered for a thing-less IO add-on today (`ActionService` vs. other)? | Check `openhabcloud` | **Resolved**: `ActionService` + static action class, see A-4; UI module types see A-8 |
| Q-3 | Can the add-on learn which token authenticated a request / be notified on token revocation (R-8)? | Check core `AuthFilter`, `UserApiToken`, `UserRegistry` | **Resolved**: no, see 11.1 |
| Q-4 | OAuth flow (D-6): which client_id/redirect_uri/scope do third parties use, does a refresh token work for a long-running background service? | Look at the MCP add-on | Open (not needed for v1) |
| Q-5 | Exact cloud notification JSON (field names, action format, `severity` vs `tag`)? | `openhab-cloud` source + Android `CloudNotification.kt` | Open, **blocks P-1**; ask Android team (see 6) |
| Q-6 | Does Foghorn pass the VAPID key on to Mozilla Autopush (Autopush requires VAPID for restricted subscriptions; ntfy does not)? | Sailfish side, Foghorn source | Open (client side, does not block) |
| Q-7 | Persistence of the history: StorageService (JSON, fine for a few hundred entries) or in-memory only? | Decide in step 7 | **Decided**: in-memory only (OD-4) |
| Q-8 | Bundle name and add-on type (`io` / `misc`) | maintainer | Proposed: id `unifiedpush`, type `misc` (like `openhabcloud`), PID `org.openhab.unifiedpush`; confirm with maintainer |

## 11. Review results (2026-12-05)

Results of checking the **(verify)** points against `openhab-addons` main and the
openHAB core 5.3.0-SNAPSHOT jars.

### 11.1 Findings

- **REST registration (Q-1):** works for add-ons via Jakarta RS whiteboard, see 4.6.
  The MCP add-on (`org.openhab.io.mcp`) takes a different route (own servlets and
  own token check via `UserRegistry.authenticate(new UserApiTokenCredentials(token))`);
  not needed here, since D-4 can be done with the core auth filter.
- **Actions (Q-2):** see A-4. `openhabcloud` additionally provides UI rule module
  types (A-8), which were missing in the original requirements.
- **Token revocation (Q-3 / R-8):** not feasible without a core change.
  - `UserSecurityContext` / `AuthenticationSecurityContext` are in
    `org.openhab.core.io.rest.auth.internal` (not exported).
  - The public `Authentication` only has username, roles and scope, no token name.
  - API tokens are stored hashed, so the token used cannot be matched later.
  - User removal (R-7) works via `RegistryChangeListener<User>` on `UserRegistry`.
- **Implicit User Role:** anonymous requests get `Role.USER` by default → R-10.
- **SSRF:** client-supplied endpoint URLs make the server send requests into
  arbitrary networks → R-11, config `allowPrivateEndpoints`.
- **Endpoint URLs are secrets:** not returned in full by `GET /devices` (R-5).
- **Admin delete:** `deviceId` is unique per user only → `?user=` (4.6).
- **History growth:** no history for unknown users (A-6).
- **Payload format:** FCM format vs. list format, Android team must decide (6, Q-5).

### 11.2 Open decisions (owner: Dominik Heidinger)

| ID | Decision | Proposal | Status |
|---|---|---|---|
| OD-1 | R-8 downgraded to _Later_ (core feature request)? | Yes | **Decided 2026-12-05: postponed**, optional later via a core feature request (issue question C-1) |
| OD-2 | UI rule module types (A-8) in v1? | Yes, as _Should_ | **Decided 2026-12-05: follow-up PR**, shortly after the first PR (keeps the first PR smaller) |
| OD-3 | Log notifications (A-9) in v1? | Optional, cheap with the history | **Decided 2026-12-05: yes, in v1 (Must)** |
| OD-4 | History persistence (Q-7 / H-4) | StorageService | **Decided 2026-12-05: in-memory only**, lost on restart; documented in the README. Reason: persistence needs DTOs, load/prune on startup and a storage write per notification; clients keep their own history anyway. |
| OD-5 | Payload format (P-1) | Wait for the Android team (Q-5) | Open |

### 11.3 Clean-up of the copied `openhabcloud` code (step 1)

- `pom.xml` still has `artifactId` **`org.openhab.io.openhabcloud`**; the package,
  add-on id, feature name, `.cfg` and config URI are also identical → full rename,
  otherwise it clashes with the real bundle.
- Remove dependencies `okhttp`, `okio`, `socket.io-client`, `engine.io-client`,
  `org.json` (Gson and Jetty come from core) and the matching `feature.xml` entries.
- Remove `CloudClient`, `CloudClientListener`, webhook/socket logic, `.idea/`,
  `doc/*.png` (copied screenshots).
- Leave the copied `internal/actions/` (UI module types) out of the first PR; keep
  them only as the template for the follow-up PR (A-8, OD-2).
- Remove the translated `openhabcloud_xx.properties`; only the base
  `unifiedpush.properties` is created (translations are managed externally).
- Register in `bundles/pom.xml`, `bom/openhab-addons/pom.xml` and `CODEOWNERS`
  (`/bundles/org.openhab.io.unifiedpush/ @Dominik-h-hub`).
- This requirements file must **not** be part of the PR (it is currently staged
  in the bundle folder).

### 11.4 Project data

- `@author Dominik Heidinger - Initial contribution` in new Java files.
- GitHub account for CODEOWNERS: `Dominik-h-hub`.
- Commits (signed off, `git commit -s`) are done by the author himself.

# Multi-User, Multi-Service Auth & Secret Management

Back to [SKILL.md](../SKILL.md).

## 1. Three-Tier Scope Model & Envelope Encryption

Model every scope with Dart 3 `extension type` IDs (`UserId`, `ServiceId`, `TenantId`, `SessionEpoch`) and composite **`CredentialKey(userId, serviceId, tenantId)`** so cross-account or cross-service mix-ups fail at compile time.

| Scope | Lifetime | Storage | Contents |
| --- | --- | --- | --- |
| **Device** | App install | `SharedPreferencesAsync` | `themeMode`, `locale`, `onboardingDone`, `hasLaunchedBefore`, opaque `installId`, active `UserId` pointer |
| **Account** | Until logout | Per-user encrypted Drift (`user_<uid>.sqlite`), Hive CE (`user_<uid>_<box>` + `HiveAesCipher`), `get_it` scope `'account_<uid>'` | Offline data, caches, `CommandHistory`, `CancelToken` tree, session Blocs |
| **Service** | Until revoke | Behind **`CredentialVault`** (`PersistencePolicy`: `vaultEncrypted` or `memoryOnly`): **Option B** Envelope Vault (1 DEK/user + Drift `sqlite3mc` or Hive CE `HiveAesCipher`), **Option C** RAM-only (`InMemoryCredentialVault`), or **Option A** namespaced `flutter_secure_storage` (small scale only) | `accessToken` (RAM), `refreshToken` / service API key (vault or RAM), `expiresAt` (−60 s skew), `issuer`, `scopes`, `status` |

### Pure-Frontend `CredentialVault` Options (Swappable Behind One Interface)

- **Option B — Envelope-Encrypted Local Vault *(Default for multi-user × multi-service on Native/Desktop)*:**
  Store **1 random 256-bit DEK per user** in `SecureStorageService` (`vault_dek_<userId>`), and keep all `M` service credentials encrypted per user in:
  - **B1 (`Drift` + `sqlite3mc`):** Best if the app already uses Drift (composite PK `(user_id, service_id, tenant_id)`, migrations, `PRAGMA cipher_version` fail-closed check — `sqlcipher_flutter_libs` is EOL).
  - **B2 (`Hive CE` + `HiveAesCipher`):** Lighter setup when SQLite tables aren't needed (one encrypted box `auth_vault_<userId>`).
  Short-lived access tokens remain in **volatile RAM only**. Crypto-shred on logout by deleting that user's DEK + `.sqlite`/`-wal`/`-shm` or Hive box.
- **Option C — RAM-Only (`InMemoryCredentialVault`):**
  Zero disk persistence — use for **ephemeral/sensitive credentials**, shared/kiosk sessions, `mock`/IT tests, and **Web** when no backend `HttpOnly` cookie exists. (Users re-auth on full restart/reload.)
- **Option A — Direct `flutter_secure_storage` *(Small-scale fallback: ≤5 users × ≤5 services)*:**
  Use namespaced keys `cred.<userId>.<serviceId>.<type>` — hits Android Keystore (1 MB IPC cap / TEE slots), iOS Keychain degradation, and Windows Credential Manager (2,560 B blob cap) at scale.
- **Strict Per-User Isolation (All Options A/B/C):**
  Never expose raw key strings outside the vault adapter. Bind an **`AccountScopedVault`** inside `get_it`'s `'account_<userId>'` scope that locks every read/write/delete to that single `UserId` — making cross-user credential access impossible from feature code or interceptors.
- **Frontend-Only Web Note:** If the existing backend issues `HttpOnly` cookies, keep access tokens in **RAM (Option C)** and let the browser send cookies. Without backend cookies, default to **Option C (RAM-only)**; `flutter_secure_storage` / WebCrypto persistence is a documented last-resort fallback (carries same-origin XSS risk).

## 2. Platform Secure Storage Guardrails

| Platform | Required Config / Pitfall |
| --- | --- |
| **Android** | `flutter_secure_storage`: **never jump v8/v9 → v11 directly** (`resetOnError` defaults to `true` in v10+, silently wiping DEKs). Bridge through **v10.x** with `migrateOnAlgorithmChange: true`, `migrateWithBackup: true`. Configure **both** `fullBackupContent` and `dataExtractionRules` (Android 12+ D2D transfer bypasses `allowBackup="false"` alone). |
| **iOS** | `IOSOptions(accountName: ..., accessibility: first_unlock_this_device, synchronizable: false)` passed identically on every call. Keychain **survives uninstall**: check `has_launched_before` in `SharedPreferencesAsync` at startup and wipe stale Keychain items + vault DBs on fresh install (verify on real hardware). |
| **macOS** | `usesDataProtectionKeychain: true` + `keychain-access-groups` entitlement in both Debug & Release. |
| **Windows / Linux** | Windows uses hybrid AES-GCM + DPAPI master key; Linux uses `libsecret`/Secret Service (handle locked keyring UX). |

## 3. Multi-Service `Dio` & Keyed Single-Flight Refresh

- **Isolated `@Named` `Dio` per Service:** Never mutate `baseUrl` dynamically. Register `@Named('<svc>ApiDio')`, `@Named('publicDio')` (zero auth), and `@Named('tokenDio')` (bare transport — **zero** auth/refresh/retry interceptors, exclusively for `/token`, `/refresh`, `/exchange`).
- **Redirect & Host Guard:** Mandate `dio_http2_adapter >= 2.8.0` *(earlier versions leak `Authorization`/`Cookie` on cross-origin 3xx redirects — CVE-2026-103030)* and set `followRedirects: false` on auth endpoints. Before attaching credentials, assert `uri.scheme == 'https' && allowedHosts.contains(uri.host)`.
- **Interceptor Order:** `Header` → `SessionStamp` (`userId`, `serviceId`, `SessionEpoch`, `CancelToken`) → `ScopedAuth` → `RefreshToken` → `MetricsDio` → `TalkerDioLogger` (`hiddenHeaders` scrubbed).
- **Keyed Single-Flight Refresh (on 401):**
  1. Never use a global `bool _isRefreshing` or recursive `dio.fetch()` inside `QueuedInterceptor`.
  2. Coalesce concurrent 401s strictly per **`CredentialKey(userId, serviceId, tenantId)`** via an in-flight `Map<CredentialKey, Future<...>>`.
  3. Bail out if `/token`/`/refresh`, already `retried`, cancelled, or **`(reqUserId != activeUserId || reqEpoch != currentEpoch)`**.
  4. Re-check `(activeUserId, currentEpoch)` **after** `await` before persisting rotated tokens or retrying (prevents Account A overwriting Account B).
- **When Backend Supports It (Optional):** Prefer consuming backend `HttpOnly` cookies (Web) or a single primary refresh token + RFC 8693 Token Exchange / RFC 8707 `resource` over storing `N × M` long-lived refresh tokens on device. Mandate PKCE `S256` (RFC 9700); consider **DPoP (RFC 9449)** for regulated mobile apps.

## 4. API Key, Attestation & Biometric Hygiene

> **AOT Reality:** Dart string literals, `.env` files, `--dart-define`, and `envied` are all recoverable from compiled binaries / Web DevTools.

| Secret Class | Allowed Location |
| --- | --- |
| Public client config (`baseUrl`, public `client_id`, publishable keys) | `.env.<flavor>` / `AppConfig` + server-side package/SHA-256/Bundle ID/Origin restriction |
| Short-lived scoped tokens (5–15 min, single `aud`) | RAM (access) / Envelope Vault (refresh) / `HttpOnly` cookie (Web) |
| Attestation proofs (`Play Integrity` / `App Attest`) | Ephemeral per-request only (SafetyNet is sunset) |
| **Server-only secrets** (AI keys, Stripe secret, AWS/GCP/Azure IAM, signing/HMAC keys) | **Backend / BFF Secret Manager ONLY — never in client** |

- **Biometric step-up (`local_auth` v3):** UI boolean check alone is hookable. For high-risk actions, bind a hardware Keystore / Secure Enclave key to sign a server-issued nonce and verify server-side; handle `LocalAuthExceptionCode` exhaustively.

## 5. Atomic Account Switching & Partial-Service Expiry

Guard switching with a single-flight mutex and execute **in exact order**:
1. Bump monotonic **`SessionEpoch`** and cancel outgoing `CancelToken` tree (create fresh tokens — cancelled tokens cannot be reused).
2. Clear & dispose outgoing **`CommandHistory`** (prevents Undo from replaying Account A mutations onto B).
3. `await` closing outgoing Drift DB and Hive CE boxes.
4. `await getIt.dropScope('account_$oldId')` → `pushNewScope(scopeName: 'account_$newId', ...)`.
5. Call `talker.cleanHistory()` and clear/reset `CrashReporter` user context.
6. Reset `GoRouter` (recreate keyed on `(userId, sessionEpoch)` or pop all `StatefulShellBranch` stacks) + wrap root in `KeyedSubtree(key: ValueKey((userId, sessionEpoch)))`.

- **Per-Account Logout:** Revoke `A`'s services best-effort, crypto-shred `A`'s DB/boxes/DEK, drop `account_A`, switch to `B` or `/login` (preserve `B` + device prefs).
- **Sign-Out-All:** Wipe every account; keep strictly device prefs (`themeMode`, `locale`, `installId`, `hasLaunchedBefore`).
- **Partial Service Expiry:** Track `CredentialStatus { valid, refreshing, reauthRequired }` per `CredentialKey`. If Service B fails refresh (`invalid_grant`), show a **scoped inline re-auth banner for B** while Service A keeps running; only log out the account if the primary IdP credential fails.

## 6. Folder Layout, Zero-Leak Logging & Required Tests

```text
lib/core/auth/
├── domain/        # Pure Dart: auth_ids.dart (extension types + CredentialKey), token_bundle.dart,
│                  #   credential_vault.dart, session_manager.dart, token_refresher.dart, AuthFailure (sealed)
├── data/          # EnvelopeVault (Drift sqlite3mc), local_credential_vault.dart (@Environment('mock')),
│                  #   scoped_auth_interceptor.dart, refresh_token_interceptor.dart, web_bff_session_adapter.dart
└── presentation/  # ActiveAccountCubit, ServiceReauthBanner, AccountSwitcherSheet
```

- **Zero-Leak Observability:** `TalkerDioLoggerSettings(hiddenHeaders: {'authorization', 'cookie', 'set-cookie', 'x-api-key', 'proxy-authorization', 'dpop'})`, disable `TalkerScreen`/bodies in `prod`, Sentry `sendDefaultPii = false` + `beforeSend` scrubber, Crashlytics sanitizing wrapper, and **never** put `userId`, email, or tokens in `MetricsPublisher` dimensions.
- **Mandated Tests (with `LocalCredentialVault` + `Completer` gates, zero `Future.delayed`):**
  1. Account-switch race (late A response/refresh dropped after `SessionEpoch` bump).
  2. Single-flight 401 storm across `(A, svc1)`, `(A, svc2)`, `(B, svc1)` (exactly 1 refresh per key; partial failure leaves `svc1` valid).
  3. Cross-origin redirect / third-party host credential-stripping guard.
  4. `CommandHistory`, `get_it` scope `@disposeMethod`, and `GoRouter` reset on switch.
  5. Storage isolation / crypto-shredding + `PRAGMA cipher_version` non-empty.
  6. Zero-leak canary test across `Dio`, `Talker`, `CrashReporter`, and `MetricsPublisher`.
  7. Physical-device release checks: `flutter_secure_storage` v9→v10 migration, iOS uninstall/reinstall wipe, Android 12+ D2D backup exclusion.

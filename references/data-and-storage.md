# Networking, Models, Error Handling & Local Storage

Back to [SKILL.md](../SKILL.md).

## 1. Networking (`dio` + `retrofit`)

- Define every REST endpoint with `@RestApi()` in `data/datasources/<feature>_remote_datasource.dart`.
- Never call `Dio` directly from repositories, use cases, Blocs, or widgets. Do not mix `package:http` with `dio`.
- **Interceptor Pipeline Order**:
  1. `HeaderInterceptor` (app version, locale, `Accept`, `Content-Type`, request ID)
  2. `AuthInterceptor` (attaches access token from `SecureStorageService`)
  3. `RefreshTokenInterceptor` (single-flight refresh lock queuing concurrent 401s; clears session & emits auth-expired on refresh failure)
  4. `TalkerDioLogger` (verbose in `dev`/`staging`; disabled or header/body-redacted in `prod`)
- Always set `connectTimeout`, `receiveTimeout`, and `sendTimeout` from `AppConfig`.
- Support `CancelToken` for search/typeahead/paginated calls that can race.
- Push heavy JSON parsing (>1 MB) or file/crypto work into background Dart isolates (`Isolate.run` / worker isolates), keeping the UI isolate jank-free (lesson from `localsend`).

## 2. Models, Entities & Mappers

- **Domain Entities** (`domain/entities/`): `@freezed` pure Dart classes. Zero `@JsonKey`, `fromJson`/`toJson`, Drift, or Hive annotations.
- **Data DTOs / Models** (`data/models/`): `@freezed` + `json_serializable` (`*.g.dart`). Match API payloads (`field_rename: snake` in `build.yaml` or `@JsonKey`).
- **Mappers**: 1:1 DTOs can expose `toEntity()` directly on the model; multi-source/complex transforms live in `data/mappers/<feature>_mapper.dart`.
- Never reuse DTOs in Blocs or widgets, even when fields currently match.

## 3. Error Handling (`sealed Result<S, F>`)

- Data sources throw typed `AppException` subclasses; `RepositoryImpl` catches specific exceptions (`DioException`, `FormatException`, `SqliteException`), adapts them via `DioErrorAdapter` / mappers, logs unexpected faults to `AppLogger`, and returns `Result<T, Failure>`.
- `Failure` is a sealed class in `core/error/failures.dart`:
  `NetworkFailure`, `ServerFailure`, `UnauthorizedFailure`, `CacheFailure`, `ValidationFailure`, `UnexpectedFailure`.
- Handle `Result` exhaustively with Dart 3 `switch` expressions in Blocs/Cubits—never swallow errors or leak `DioException` / HTTP status codes above `data/`.

## 4. Local Storage Decision Matrix

| Data Type | Package | Rules |
| --- | --- | --- |
| Access/refresh tokens, PINs, encryption keys | `flutter_secure_storage` | Never store in prefs, Hive, or logs |
| Simple flags, theme mode, locale, onboarding | `shared_preferences` (`SharedPreferencesAsync`) | Small primitives only; no JSON blobs |
| Lightweight object/API caches, TTL entries | `hive_ce` (preferred) or `isar` | Typed adapters; avoid unmaintained legacy `hive` |
| Relational, queryable, offline-first data | `drift` (SQLite) | Versioned schemas, migrations, DAOs, `.watch()` streams |

## 5. Cache Strategy Policy

Document one strategy per repository method:

- **Network-First (Cache Fallback)** *(default for mutable data)* — Fetch remote → persist local → return entity. On `NetworkFailure` (not 401/403/422), serve valid cache if present.
- **Cache-First (with TTL)** *(reference data)* — Serve local while age < TTL; otherwise refresh remote & persist.
- **Stale-While-Revalidate (Reactive)** *(Drift `.watch()`)* — Emit cached stream immediately, trigger background refresh, let DB stream update UI.
- **Network-Only** *(payments, OTP, auth, destructive deletes)* — Never return stale cache.
- **Logout Hygiene** — Clear `flutter_secure_storage` tokens and user-scoped Drift/Hive caches while keeping device-level prefs (locale, theme mode). For **multi-user, multi-service JWTs, envelope encryption (`sqlite3mc`), Web BFF `HttpOnly` cookies, and atomic account switching**, follow [auth-and-secrets.md](./auth-and-secrets.md).

## 6. Plug-and-Play Cross-Platform Adapters (Android / iOS / Web / Desktop)

Keep universally cross-platform packages consistent (`flutter_bloc`, `hydrated_bloc`, `go_router`, `dio`, `freezed`, `get_it`), and treat every platform-sensitive package as a **swappable plugin behind an interface**:

- **Never leak plugin types** (`Database`, `Box`, `SharedPreferencesAsync`, `FlutterSecureStorage`, `dart:io` `File`, `Platform`) into `domain/` or `presentation/`.
- Wrap each capability in an `abstract interface class` inside `core/` (e.g. `SecureStorageService`, `KeyValueStore`, `LocalCacheService`, `FileStorageService`, `CrashReporter`, `ConnectivityService`).
- Use **conditional imports** (`stub` / `io` / `web`) + DI `@module` registration so Web builds never pull in `dart:io`-only code or incompatible native plugins.

| Capability | Mobile / Desktop | Web Strategy / Fallback |
| --- | --- | --- |
| Relational DB (`drift`) | Native SQLite | Drift WASM (`sqlite3.wasm` + `drift_worker.js` / OPFS / IndexedDB), **or** swap to `hive_ce` / IndexedDB / memory adapter behind the same DataSource interface |
| NoSQL Cache (`hive_ce`) | Local box files | IndexedDB automatically (`hive_ce_flutter`) |
| Key-Value Prefs (`shared_preferences`) | `SharedPreferencesAsync` | `localStorage` automatically |
| Secrets (`flutter_secure_storage`) | Keychain / Keystore | Prefer `HttpOnly` secure cookies for Web auth tokens; otherwise Web Crypto / session-only adapter behind `SecureStorageService` |
| Persisted State (`hydrated_bloc`) | App documents dir | `HydratedStorageDirectory.web` (`HydratedStorage.build`) |
| File / Media / Biometrics | Native plugin impl | Web-safe adapter (`Uint8List`/blob download) or graceful `Unsupported` capability impl |

Adding or replacing a package should only touch its adapter file, its DI `@module` binding, and its contract test. For **background & scheduled jobbing** across all 6 platforms (`JobScheduler` + `workmanager ^0.10.10` + Drift outbox), see [scheduled-jobs.md](./scheduled-jobs.md).

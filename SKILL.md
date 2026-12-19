---
name: flutter-guidelines
description: >-
  Enterprise Flutter standards using feature-first Strict Clean Architecture,
  UseCase + Command pattern (undo/redo across UI gestures/buttons/shortcuts),
  TDD + integration tests, swappable Local/Fake and Remote repositories,
  flutter_bloc, Dio + Retrofit, Freezed, sealed Result types, Drift/Hive CE/
  SharedPreferences/FlutterSecureStorage, go_router, get_it + injectable,
  flutter_dotenv, Talker, Material 3, and very_good_analysis. Use when creating
  a Flutter app, scaffolding features, refactoring architecture, writing tests,
  or reviewing Flutter code.
---

# Flutter App Standards v0.0.2 (Index)

This is the lean entry point. Load only the reference file relevant to your current task:

| File | Open When Working On |
| --- | --- |
| [architecture.md](./references/architecture.md) | Folder layout, layer rules, Melos scaling path, swappable local/remote repos, reference repos & lessons |
| [state-and-commands.md](./references/state-and-commands.md) | `flutter_bloc` (Bloc vs Cubit), Freezed states/events, `UseCase` classes, Command pattern & Undo/Redo |
| [data-and-storage.md](./references/data-and-storage.md) | `dio` + `retrofit`, interceptors, mappers, `Result`/`Failure`, storage matrix, **cross-platform plug-and-play adapters** |
| [scheduled-jobs.md](./references/scheduled-jobs.md) | **Cross-platform scheduled jobs** (`JobScheduler` interface, `workmanager ^0.10.10`, Windows/Web realities, Drift outbox, headless isolate DI, idempotency) |
| [auth-and-secrets.md](./references/auth-and-secrets.md) | **Multi-user, multi-service JWTs & API keys** (`CredentialVault`: Envelope/RAM-only/isolated namespaced, keyed refresh lock, `SessionEpoch`, atomic account switching) |
| [app-foundation.md](./references/app-foundation.md) | `get_it` + `injectable`, `go_router`, `flutter_dotenv` flavors, `talker`, **experiments/feature flags (TODO: Firebase prompt)**, responsiveness, l10n, `flutter_gen` |
| [theming.md](./references/theming.md) | **Decoupled theming** (`ThemeExtension` tokens, private palettes, `ThemeRegistry`, `ThemeCubit`, Light/Dark/Multi-brand, zero `isDark` pollution) |
| [adaptive-ui.md](./references/adaptive-ui.md) | **Composable auto-UI / shell rules** (`ViewportProfile`, `ShellRule` combinators, runtime shell switching across small/large phones, iPad, Desktop/Web) |
| [observability-and-metrics.md](./references/observability-and-metrics.md) | **Annotation-based**, provider-agnostic metrics (`@Latency`/`@FailureCount`/`@TrackMetric` + `Metrics.push` + `source_gen`), AWS/GCP/Azure via OTel |
| [testing-and-tdd.md](./references/testing-and-tdd.md) | TDD workflow, `Fake`/`LocalRepository` dev mode, unit/Bloc/widget tests, Integration Tests, linting & verification |
| [templates.md](./references/templates.md) | Core Dart templates (`Result`, `Failure`, `UseCase`, `UndoableCommand`, `LocalRepo`, `DTO`/`Retrofit`/`RepoImpl`/`Bloc`, `analysis_options`, `pubspec`) |
| [templates-adapters.md](./references/templates-adapters.md) | Adapter templates (conditional-export `PlatformAdapter`, `ExperimentService`, `MetricsPublisher`/`@Latency`/`@FailureCount`/`Metrics.push`, `ThemeExtension`) |
| [sdui.md](./references/sdui.md) | **Optional** Server-Driven UI (Option 1: Custom Typed Section-Driven AST, `SduiAction` → `Bloc`/`Command`, versioning, 3-tier cache, security, SDUI testing) |

## Standard Tech Stack

| Concern | Choice |
| --- | --- |
| Architecture | Feature-first Strict Clean Architecture (`data` / `domain` / `presentation`) |
| Actions & History | `UseCase` classes + `Command` / `UndoableCommand` (`CommandHistory`) |
| State Management | `flutter_bloc` (Bloc & Cubit) + Freezed events/states |
| Networking | `dio` + `retrofit` + typed interceptors |
| Models / Errors | `freezed` + `json_serializable` + native Dart 3 `sealed class Result<S, F>` |
| DI | `get_it` + `injectable` (env-bound Remote vs Local/Fake repos) |
| Routing | `go_router` + `StatefulShellRoute` + typed routes |
| Storage | `flutter_secure_storage`, `shared_preferences` (async), `hive_ce`/`isar`, `drift` |
| Env & Logging | `flutter_dotenv` (typed `AppConfig`, flavors) + `talker` + `CrashReporter` + `MetricsPublisher` (annotation-based, provider-agnostic) |
| UI & Assets | Material 3 + decoupled `ThemeExtension`/`ThemeRegistry` ([theming.md](./references/theming.md)), composable `AdaptiveShellResolver` ([adaptive-ui.md](./references/adaptive-ui.md)), `gen_l10n`, `flutter_gen` |
| Quality & Tests | `very_good_analysis`, TDD (`bloc_test`, `mocktail`, Fakes), widget + `alchemist` goldens, **Option A (`integration_test`) baseline with zero-rewrite migration path to Option D** |
| Experiments *(TODO)* | `ExperimentService` adapter (`LocalExperimentService` default; confirm Firebase vs Statsig/GrowthBook/PostHog/etc. at project creation) |

## Non-Negotiable Rules

1. **Strict Dependency Rule**: `presentation` → `domain` ← `data`. `domain` is **pure Dart** (zero Flutter, Dio, Drift, Hive, or JSON imports).
2. **Testability & Swappable Repos**: Every repository contract must support swapping between **Remote/Real** and **Local/Fake** implementations via DI flavor/env (`mock`/`dev` vs `staging`/`prod`) so the full app runs backend-free.
3. **No Unused / Premature Scaffolding**: Add **only** packages and folders the current app actually uses and the user approved. Do **not** pre-install `firebase_*` (until approved), `patrol`, `e2e/maestro/`, `e2e/playwright/` (Option D), `retrofit`, `go_router_builder`, or `drift`/`hive_ce` unless actually wired and used.
4. **UseCases + Commands**: Blocs depend on `UseCase` classes, never directly on repositories or data sources. Triggerable user actions that can fire from multiple inputs (button, gesture, shortcut, menu) or need Undo/Redo go through a `Command` / `UndoableCommand` abstraction.
5. **TDD + Page Widget Tests + Integration Tests**: Write failing tests first (Domain → Data → Presentation), include at least **1 smoke widget test per feature page** (so uncompiled pages can't slip past `flutter test`), and ship critical-flow ITs alongside feature code.
6. **Typed Errors Only**: Data sources throw typed `AppException`s; `RepositoryImpl` catches and returns `Result<T, Failure>`. Never leak `DioException` or raw errors upward.
7. **Security, Multi-User Auth & Config**: Never store secrets/private keys in `.env`/client binaries or log tokens/PII in Talker/metrics/crashes (always set `TalkerDioLoggerSettings(hiddenHeaders: ...)`). For multi-user / multi-service JWTs, API keys, `CredentialVault` (Envelope/RAM-only/isolated namespaced), Web cookie/RAM policy, and atomic account switching, follow [auth-and-secrets.md](./references/auth-and-secrets.md).
8. **Plug-and-Play Cross-Platform Adapters**: Keep cross-platform core tools (`flutter_bloc`/`Cubit`, `go_router`, `dio`, `freezed`) consistent, and wrap platform-sensitive packages (storage, secure storage, files, biometrics, crash reporting) behind `abstract interface class` adapters. Swap implementations per platform (Android / iOS / Web / Desktop) via DI + conditional imports so no single package blocks Web or mobile builds.
9. **Single-Source Naming & Structure**: One primary class per file (`snake_case` files, `PascalCase` types). Put app-wide preferences (`ThemeCubit`, `SettingsCubit`) in `lib/app/`, never in a feature's `presentation/` layer. No dead stubs, mixed HTTP clients (`http` + `dio`), or `temp/` folders committed.
10. **Maximum Dart 3 Type Safety**: Enable `strict-casts`, `strict-inference`, and `strict-raw-types` on top of `very_good_analysis`. Ban `dynamic` outside JSON boundaries (prefer `Object?`), avoid `!` force-unwraps (use `if (x case final v?)`), exhaustively `switch` all `sealed` types, and use Dart 3 `extension type` IDs where mixing raw primitives could cause bugs. Never globally silence `deprecated_member_use` or warnings in `analysis_options.yaml` without written justification. Run CI with `flutter analyze --fatal-infos --fatal-warnings`.

## Project-Creation Prompts

Before scaffolding a new Flutter app, confirm with the user:
- **Target platforms** (Android, iOS, Web, Desktop) so platform-specific adapters are wired cleanly.
- **Experimentation / Feature Flags provider** — **TODO:** ask if Firebase (`firebase_remote_config` + A/B Testing) is approved, or pick another adapter (`Statsig`, `PostHog`, `GrowthBook`, `Flagsmith`, `LaunchDarkly`, or `LocalExperimentService`). Confirm backend/SQL constraints before locking Firebase.
- **IT / E2E profile** — default is **Option A** (`integration_test` + Robots + `LocalRepository`). Confirm if the app needs native OS/WebView automation, cross-browser Web, or unmodified RC binary smoke to opt into **Option D** upgrades (`Patrol 4.x`, `Maestro`, `Playwright`, Device Farms).
- **Server-Driven UI (optional)** — default is **none** (native Flutter). Opt in to [sdui.md](./references/sdui.md) (Option 1: Custom Typed Section-Driven AST) only for dynamic surfaces needing remote layout/copy agility.

## Quick Verification Commands

```bash
dart run build_runner build --delete-conflicting-outputs
flutter analyze --fatal-infos --fatal-warnings
flutter test --coverage
flutter test integration_test
# Web ITs (flutter test -d chrome is unsupported; use flutter drive on JS builds):
flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart -d chrome
```

## New-Feature Definition of Done

1. Pure-Dart entities, repository contract, and `UseCase`s (plus `UndoableCommand` if reversible) written with TDD unit tests.
2. `RepositoryImpl` (real) **and** `Local`/`Fake` implementation registered for the right `@Environment` / flavor, with cache strategy documented.
3. Bloc/Cubit + Freezed states + UI covering `loading`, `empty`, `error` (with retry), and `success`; uses theme tokens, `context.l10n`, and `flutter_gen`.
4. Typed `go_router` route wired; `build_runner` regenerated cleanly.
5. Bloc tests, **at least 1 smoke widget test per feature page**, and (for critical journeys) an integration test passing under `flutter analyze --fatal-infos --fatal-warnings` and `flutter test`.

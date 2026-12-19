# Testing, TDD, Integration Tests & Linting

Back to [SKILL.md](../SKILL.md).

## 1. TDD Workflow (Inside-Out Red → Green → Refactor)

Build every feature from the innermost layer outward with tests written **alongside/before** implementation:

1. **Domain Layer (Red → Green → Refactor)**
   - Write unit tests for `UseCase`s and `UndoableCommand`s (`execute`, `undo`, `redo`, stack bounds, error handling) against `Fake*Repository` or `mocktail`.
   - Implement entities, repository contract, use cases, and commands to pass.
2. **Data Layer**
   - Write tests for DTO `fromJson`/`toJson`, `toEntity()` mappers, `DioErrorAdapter`, and `RepositoryImpl` (success, network fallback to cache, 401 mapping, unexpected error).
   - Write a **shared Repository Contract test helper** and run it against both `RepositoryImpl` (mocked remote/local sources) **and** `*LocalRepository` so behavior stays identical.
3. **Presentation Layer**
   - Write `bloc_test` specs for Blocs/Cubits (initial state, loading → success, empty, failure, multi-trigger commands, undo/redo transitions).
   - Write widget tests verifying `loading`, `empty`, `error` (retry tap), and `success` states plus key gestures/shortcuts — **at least 1 smoke widget test per feature page** so uncompiled/broken pages can never slip past `flutter test`.
   - Add visual/golden snapshots with **`alchemist`** (`^0.15.0` for Flutter 3.44+/3.50+ `material_ui`; pin `0.14.x` only on legacy `package:flutter/material.dart` — replaces discontinued `golden_toolkit`). Use `CiGoldensConfig` or Dockerized Linux fonts to avoid OS glyph drift.
4. **Integration Tests (ITs) — Test Pyramid Target**
   - Maintain **60–70%** unit/BLoC/repo tests, **20–30%** widget + golden tests, and **5–10%** critical-journey IT/E2E tests.
   - **Multi-platform parity**: Run shared contract tests against every platform adapter (IO vs Web) and critical ITs on every supported target platform.

## 2. Default IT Standard: Option A (Built for Additive Migration to Option D)

Every new project starts on **Option A — Lean Cross-Platform** (`integration_test` + Robots + `@Environment('mock')`). Because Option A enforces the Robot pattern, `TestKeys` + `Semantics(identifier:)`, `resetAllLocalStorages()`, and tiered data/CI hooks from day one, upgrading to **Option D (Full Enterprise)** is purely **additive** — zero test rewrites.

| Layer | Option A *(Default Baseline)* | Additive Upgrade Path → Option D *(Anytime)* |
| --- | --- | --- |
| In-app Flutter flows & Undo/Redo | `integration_test` + Robots + `@Environment('mock')` | Keep as-is (+ add `traceAction` perf traces) |
| Native OS dialogs, permissions, WebViews, OAuth, push | Mock behind `PlatformAdapter`s / pre-grant permissions | Add **`patrol_test/`** (`Patrol 4.x`, `$.platform.*`, `--emit-test-manifest`) |
| Web E2E | `flutter drive` + `chromedriver` (JS builds; **not** Wasm `#127730`) | Add **`Patrol 4.0+` Web** (Chromium Playwright) and/or **`e2e/playwright/`** (Chromium/Firefox/WebKit via `testIdAttribute: 'flt-semantics-identifier'`) |
| Unmodified RC binary smoke | Manual QA + staging smoke | Add **`e2e/maestro/`** YAML flows on signed APK/IPA using existing `Semantics(identifier:)` |
| Visual regression | `alchemist` (`^0.15.0` on `material_ui` / `0.14.x` on `flutter/material.dart`, `CiGoldensConfig`) | Switch to Dockerized Linux real-font goldens if strict glyph/clipping gates are needed |
| CI / Device Farms | GH Actions Linux KVM (Android) + Web + optional macOS (iOS) | Add **Google Cloud DDP** *(FTL shuts down Sept 30, 2027)*, **Marathon Cloud**, or **BrowserStack** real OEM devices + Allure reporting |

> **Desktop Note:** On Windows/macOS/Linux, run `integration_test` per file in a CI matrix or via a single master runner (`all_tests.dart`) to avoid multi-file runner hangs (`flutter/flutter#135673`).

## 3. Universal IT Architecture Rules (Makes Option A → D Effortless)

### Robot Pattern
- Put raw `Finder`s / selectors **privately inside Robots** (`core/base_robot.dart`, `features/<feature>/<feature>_robot.dart`, optional `app_robot.dart` facade).
- Colocate domain-named actions **and** `expect()` assertions inside Robots. Keep DI setup, mocking, and business logic out of Robots.

### Layered Locators (`gen_l10n`-Safe)
1. **Primary (Dart ITs):** Centralized `TestKeys` (`ValueKey` constants; zero magic strings).
2. **Cross-Platform E2E (Option D-ready):** Add `Semantics(identifier: '...', label: '...')` on shared/critical widgets *from day one* (maps to Android `resource-id`, iOS `accessibilityIdentifier`, Web `flt-semantics-identifier`). Gate `ensureSemantics()` behind `--dart-define=ENABLE_SEMANTICS=true` if Web CanvasKit DOM overhead matters.
3. **Restricted:** `find.text(...)` only for non-localized static tokens or explicit copy tests.

### Determinism & `pumpAndSettle()` Safety
- **Ban raw `pumpAndSettle()`** on screens with indeterminate loaders, shimmers, Lottie/Rive, or looping animations.
- Use bounded `pumpUntilFound(finder, timeout: ...)` in `BaseRobot` (or Patrol's `SettlePolicy.trySettle` / `noSettle` after upgrading).
- Support `--dart-define=IS_TESTING=true` to collapse explicit animation durations to `Duration.zero` and wrap infinite loaders in `TickerMode(enabled: false)` when testing.

### Data Tiering & Isolation
| Tier | Data Source / Wiring | Purpose | PR Gate? |
| --- | --- | --- | --- |
| Fast Deterministic ITs | `*LocalRepository` (`@Environment('mock')`) | Core flows, `Command`/Undo-Redo, empty/error states | **Yes (Primary)** |
| Contract-Accurate ITs | Local **WireMock** + recorded HAR (`10.0.2.2:8080` on Android emu) | Real `Dio`/`Retrofit` interceptors, refresh token, mappers | **Targeted critical paths** |
| Live Smoke E2E | Live `staging` (`main_staging.dart`) | Real backend, auth, push, 3rd-party SDKs | **Nightly / RC only** |

- Provide a `resetAllLocalStorages()` hook in `setUp`/`tearDown` (close/delete Drift DB, clear Hive boxes, `SharedPreferences.clear()`, `SecureStorage.deleteAll()`); pair with Android Test Orchestrator (`clearPackageData=true`) on CI.
- Seed auth directly via storage/repository helpers before pumping; test the Login UI only in the Auth flow test.
- Never try to use test-file `mocktail` mocks to intercept live HTTP inside `integration_test` / `Patrol`.

### Failure Artifact Bundle (`if: always()`)
Archive on every failed IT/E2E run: scrubbed **`Talker`** log buffer, failure screenshots, video (Web/mobile), `logcat`/XCTest logs, and JUnit XML.

## 4. Running the App on `LocalRepository` vs Real Repository

| Mode | Command | Repositories Bound |
| --- | --- | --- |
| Offline Dev / Demo / Fast ITs | `flutter run -t lib/main_mock.dart` | `*LocalRepository` / `Fake*Repository` (in-memory or seeded Drift/JSON) |
| Development Backend | `flutter run -t lib/main_dev.dart` | `*RepositoryImpl` (`.env.dev`) |
| Staging QA | `flutter run -t lib/main_staging.dart` | `*RepositoryImpl` (`.env.staging`) |
| Production | `flutter run -t lib/main_prod.dart` | `*RepositoryImpl` (`.env.prod`) |

- **Prefer Fakes (`*LocalRepository`)** for stateful repositories, undo/redo, widget tests, and ITs.
- **Use `mocktail`** for strict interaction checks (e.g., verifying `RepositoryImpl` called `remote.save` once and fell back to `local.get` on `DioException`).

## 5. Folder Structure (Option A Baseline + Option D Slots)

```text
test/
├── helpers/                       # pumpApp(), test DI setup, fixture readers
├── fakes/                         # Reusable test-only fakes
├── goldens/                       # alchemist baselines
├── core/                          # CommandHistory, Result, DioErrorAdapter tests
└── features/<feature>/            # Mirrors lib/ (data / domain / presentation)
integration_test/                  # Option A baseline (and pure-Flutter / Desktop flows in D)
├── core/                          # base_robot.dart, app_robot.dart, test_bootstrap.dart, test_keys.dart
├── features/<feature>/            # <feature>_robot.dart, <feature>_flow_test.dart
├── all_tests.dart                 # Master runner for Desktop (#135673)
└── app_test.dart                  # Critical E2E smoke suite
test_driver/
└── integration_test.dart          # integrationDriver() for Web flutter drive (JS builds)
# Option D additive folders (create only when migrating):
# patrol_test/                     # Mobile native-boundary & Web Playwright Dart E2E
# e2e/maestro/                     # Black-box RC mobile YAML flows
# e2e/playwright/                  # Cross-browser Web E2E (Chromium/Firefox/WebKit)
```

## 6. Linting, CI Tiers & SLOs

- **Primary Linter**: `very_good_analysis` + strict Dart 3 flags (`strict-casts`, `strict-inference`, `strict-raw-types`). Never globally ignore `deprecated_member_use` or warnings in `analysis_options.yaml` without written justification.
- **Declare Test Tags (`dart_test.yaml`)**: Define `golden`, `smoke`, and `quarantine` tags in `dart_test.yaml` so `flutter test` runs cleanly with zero tag warnings.
- **Generated Files Policy (Pick One Consistently):**
  - *Option 1 (CI drift check):* Commit `*.g.dart`, `*.freezed.dart`, `*.config.dart`, and `lib/l10n/generated/`, then fail CI on `git diff --exit-code` after `flutter gen-l10n` + `build_runner`.
  - *Option 2 (Gitignored):* Add generated files to `.gitignore`, skip `git diff --exit-code`, and run `flutter gen-l10n` + `build_runner` before `analyze`/`test`.
- **CI Tiers**:
  - **Tier 0 (PR, `<5 min`, Linux):** `build_runner` diff check, `flutter analyze --fatal-infos --fatal-warnings`, `flutter test --coverage` (unit, `bloc_test`, widget, `alchemist`).
  - **Tier 1 (PR, `≤15 min` p95):** `--tags smoke` ITs on `@Environment('mock')` (Linux KVM Android + headless Web JS; iOS sharded or nightly to control macOS runner cost).
  - **Tier 2 (Nightly):** Full regression (`--exclude-tags quarantine`), WireMock/HAR + `staging` smoke, OS/browser matrix.
  - **Tier 3 (RC / Release Tag):** Release flows + real physical devices (DDP / BrowserStack / Marathon Cloud) + unmodified RC binary smoke.
- **SLOs:** Flake rate `< 0.5%` (track retried passes as `Flaky`, never hide them); quarantine SLA **14–30 days**.
- **Cloud Device Note:** **Firebase Test Lab** shuts down **Sept 30, 2027** — target **Google Cloud DDP**, **`emulator.wtf`**, **Marathon Cloud**, or **BrowserStack** for new pipelines.

```bash
dart run build_runner build --delete-conflicting-outputs
git diff --exit-code # Only if committing generated files (Option 1)
flutter analyze --fatal-infos --fatal-warnings
flutter test --coverage
flutter test integration_test
# Web ITs (flutter test -d chrome is unsupported; JS builds only):
flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart -d chrome
```

# Optional Module: Custom Typed Section-Driven SDUI (Option 1)

Back to [SKILL.md](../SKILL.md).

> **Opt-in only.** Native Flutter widgets remain the default for core, high-craft, gesture-heavy, and regulated flows (auth, payments, editors, maps). Enable this module only for surfaces that genuinely need remote layout/copy agility (home feeds, promo banners, onboarding, dynamic forms, surveys).

## 1. Architecture Fit (`presentation` → `domain` ← `data`)

Follow the **semantic section/component AST** model (Airbnb Ghost / DoorDash Mosaic / Swiggy style) — **never** mirror raw Flutter widgets 1:1 in JSON.

```text
assets/sdui/                              # Day-zero bundled fallbacks & mock fixtures
└── home_v1.json
schemas/sdui/                             # Draft 2020-12 JSON Schemas (or .proto) + N-1/N-2 snapshots
├── screen.schema.json
└── snapshots/
lib/
├── core/sdui/
│   ├── domain/                           # PURE DART ONLY (no Flutter, Dio, JSON, or Freezed imports)
│   │   ├── entities/
│   │   │   ├── sdui_ids.dart             # extension type ScreenId, NodeId, ActionId, SchemaVersion
│   │   │   ├── sdui_tokens.dart          # Semantic enums: SduiSpacing, SduiTone, SduiTextRole
│   │   │   ├── sdui_accessibility.dart   # label/hint keys, role, enabled, excludeSemantics
│   │   │   ├── sdui_node.dart            # sealed class SduiNode (+ UnknownNode)
│   │   │   ├── sdui_action.dart          # sealed class SduiAction (+ NavigateIntent, ExecuteCommandIntent, SequenceIntent, NoOpAction)
│   │   │   └── sdui_screen.dart          # SduiScreen root entity
│   │   └── value_objects/
│   │       └── sdui_localized_text.dart  # { textKey, fallbackText, args }
│   ├── data/
│   │   ├── models/                       # Freezed + json_serializable (unionKey: 'type', fallbackUnion: 'unknown')
│   │   ├── validators/
│   │   │   └── sdui_payload_validator.dart # maxDepth, maxNodeCount, maxPayloadBytes, minAppVersion
│   │   └── mappers/
│   │       └── sdui_dto_mapper.dart      # Exhaustive switch DTO -> pure-Dart domain AST
│   └── presentation/
│       ├── renderer/
│       │   ├── component_renderer.dart   # abstract interface class ComponentRenderer<T>
│       │   ├── sdui_registry.dart        # Core exhaustive switch + optional DI getAll() extensions
│       │   └── sdui_token_resolver.dart  # Maps semantic enums -> M3 ThemeExtension tokens
│       ├── dispatch/
│       │   └── sdui_action_dispatcher.dart # Allowlisted go_router / Bloc event / analytics adapter
│       └── widgets/
│           ├── sdui_error_boundary.dart  # SizedBox.shrink() (prod) / diagnostic badge (dev/mock)
│           └── sdui_semantics_wrapper.dart
└── features/<feature>/
    ├── data/datasources/                 # Retrofit (ETag / X-SDUI-* headers) + local cache + asset fallback
    ├── data/repositories/                # *SduiRepositoryImpl + *SduiLocalRepository (@Environment('mock'))
    ├── domain/                           # Repository contract (Result<SduiScreen, Failure>), UseCases, Commands
    └── presentation/                     # Entry page (ExperimentService gate), Bloc, optional feature renderers
```

## 2. Core Contracts (Strict Dart 3 Type Safety)

- **Zero `dynamic` past JSON deserialization**: Use `Map<String, Object?>` exclusively in `fromJson`/`toJson`. Zero raw property bags or `!` force-unwraps in `domain` or `presentation`.
- **Pure-Dart Domain AST**: Use `extension type` IDs (`ScreenId`, `NodeId`, `ActionId`, `SchemaVersion`) and `sealed` classes (`SduiNode`, `SduiAction`).
- **DTO Boundary**: Annotate union DTOs with `@Freezed(unionKey: 'type', fallbackUnion: 'unknown')` so newer server nodes safely map to `UnknownNode` on older app versions.
- **Form-Factor Parity**: Because SDUI emits semantic sections and design tokens (not hardcoded pixel layouts), iPhone, iPad, Desktop Web, and Windows shells render the exact same `SduiScreen` adapted to `Breakpoints` and `ThemeExtension`.

## 3. Action Dispatch (`Bloc` → `UseCase` / `Command`)

1. Widget calls `renderContext.dispatch(node.onTap)`.
2. `SduiActionDispatcher` exhaustively switches `SduiAction`:
   - `NavigateIntent` → looks up `routeKey` in a **hardcoded allowlist** → pushes typed `go_router_builder` route (never arbitrary raw URLs).
   - `ExecuteCommandIntent` / `SubmitFormIntent` → dispatches typed `flutter_bloc` event → `Bloc` runs the exact same `UseCase` or `UndoableCommand` (`CommandHistory`) used by native buttons, gestures, and shortcuts.
   - `SequenceIntent` → executes steps sequentially; short-circuits on `Failure`.
   - `TrackEventIntent` → forwards typed event to analytics adapter.
   - `NoOpAction` → debug breadcrumb in non-prod only.
3. Keep `BuildContext` strictly at the dispatcher call site — never inside `Bloc`, `UseCase`, or `Command`.

## 4. Versioning, Caching, Offline Fallback & Security

| Concern | Rule |
| --- | --- |
| **Schema & Capability Headers** | Send `X-App-Version`, `X-SDUI-Schema-Version`, `X-SDUI-Capabilities`, `X-Platform`, `Accept-Language`. Evolve schemas **additive-only**; require `minAppVersion` per component. |
| **DoS / Parse Guards** | Enforce `maxDepth` (15), `maxNodeCount` (250), and `maxPayloadBytes` (512 KB) in `SduiPayloadValidator` before mapping or rendering. |
| **Error Isolation** | Wrap each section in `SduiErrorBoundary`: `SizedBox.shrink()` (or server-declared fallback) in `prod`, diagnostic chip in `dev`/`mock`. One bad node never crashes a screen. |
| **3-Tier Caching & Offline** | **1.** HTTP `ETag` (`304 Not Modified`) → **2.** `Hive CE` / `Drift` cache (via plug-and-play storage adapter) keyed by `screenId + locale + schemaVersion + eTag` (**invalidate on `schemaVersion` bump**) → **3.** Bundled `assets/sdui/*.json` day-zero fallback. |
| **`*LocalRepository` Parity** | `@Environment('mock')` loads **real** `assets/sdui/*.json` through the exact same `fromJson` → `Validator` → `Mapper` pipeline (never hand-built AST shortcuts). |
| **Security & Store Compliance** | HTTPS + cert pinning (mobile). **No JS/eval/expression engines** (prevents RCE and Apple Guideline 2.5.2 risk). Allowlist all route keys & action IDs; re-validate authorization server-side. |
| **Tokens & Hybrid L10n** | Send semantic token enums (`SduiTone`, `SduiSpacing`, `SduiTextRole`), never raw hex colors. Support `{ textKey, fallbackText, args }` backed by `gen_l10n` + BFF `Accept-Language`. |
| **Accessibility** | Auto-wrap nodes via `SduiSemanticsWrapper` using `SduiAccessibility` fields. |
| **Rollout & Kill-Switch** | Gate `native` vs `sdui_v1` vs kill-switch via `ExperimentService` at the route entry page; share identical `UseCase`s and analytics event names across variants. |
| **Observability** | Log scrubbed non-fatal events via `Talker` + `CrashReporter` for `unknown_node_type`, `rejected_route_key`, `schema_version_mismatch`, `validator_limit_exceeded`, `cache_fallback_used`, and `kill_switch_triggered`. |

*(Optional hyperscale upgrade: swap JSON wire format for **Protobuf `oneof` AST** + `buf breaking` CI gates behind the same `SduiRepository` interface.)*

## 5. SDUI Testing Matrix (Aligned With Option A Baseline)

1. **Schema & N-1/N-2 Compat Tests (`dart test`):** Validate all `assets/sdui/*.json` fixtures against `schemas/sdui/screen.schema.json` and confirm historical snapshots parse safely with `UnknownNode` fallback.
2. **Parser / Validator / Mapper Unit Tests:** Fuzz unknown types, missing fields, malformed action params, `maxDepth`/`maxNodeCount` overflows, and `minAppVersion` downgrades.
3. **Registry Exhaustiveness Tests:** Assert every `SduiNode` subtype maps to a renderer (and handles `UnknownNode` with telemetry).
4. **Bloc & Action Dispatcher Tests (`bloc_test` + `mocktail`):** Verify allowlisted routing, rejected unknown route keys, `UseCase`/`UndoableCommand` execution, and `SequenceIntent` short-circuiting.
5. **Golden & Semantics Tests (`alchemist`):** Light/Dark `ThemeExtension` × text scale `1.0x`/`2.0x` × `compact`/`medium`/`expanded` breakpoints + `Semantics` assertions (`^0.15.0` for `material_ui`, `0.14.x` for legacy `flutter/material.dart`).
6. **ITs (Option A):** End-to-end flow on `main_mock.dart` loading bundled JSON fixtures, testing offline fallback, `ExperimentService` toggle, and kill-switch. Run Web via `flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart -d chrome` (JS builds).

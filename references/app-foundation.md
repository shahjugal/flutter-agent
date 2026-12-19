# App Foundation: DI, Routing, Env, Logging & UI

Back to [SKILL.md](../SKILL.md).

## 1. Dependency Injection (`get_it` + `injectable`)

- Use `@LazySingleton(as: Interface)` for repositories/services/data sources, `@singleton` for eagerly initialized core singletons, and `@injectable` for UseCases, Command factories, Blocs, and Cubits.
- Use `@module` abstract classes in `app/di/modules/` for third-party deps (`Dio`, `FlutterSecureStorage`, `SharedPreferencesAsync`, `Talker`, `AppDatabase`).
- **Environment tags for swappable repos**:
  - `@Environment('mock')` → `*LocalRepository` / `Fake*Repository` (runs app backend-free!)
  - `@Environment('dev')` / `@Environment('staging')` / `@Environment('prod')` → `*RepositoryImpl`
  - Pass `environment: flavor.name` into `configureDependencies(environment: ...)` inside `bootstrap.dart`.
- Optional per-feature grouping (e.g. `features/<name>/di/`) keeps large apps modular without manual `registerSingleton` wiring.
- **Constructor injection everywhere**: only call `getIt<T>()` in `bootstrap.dart`, `app_router.dart`, or route-level `BlocProvider`.
- **Platform-specific bindings**: When a package differs between Mobile/Desktop and Web, register the interface via a `@module` factory backed by conditional imports (`adapter_stub.dart`, `adapter_io.dart`, `adapter_web.dart`) or `kIsWeb` / `defaultTargetPlatform` so Web builds compile cleanly without `dart:io`. See [templates-adapters.md](./templates-adapters.md) section 9.

### Compile-Time / Boot-Time DI vs Runtime Resolution

Keep the boundary explicit — never bake runtime-varying behavior into a fixed boot-time singleton:

| Binding Type | Mechanism | Examples |
| --- | --- | --- |
| **Compile-time / Boot-time DI** | `injectable` `@Environment`, conditional `export`, `main_<flavor>.dart` | `mock` vs `prod` repositories, `io` vs `web` storage adapters, `MetricsPublisher` backend, OS-specific native plugins (e.g., iOS/Android vs Windows) |
| **Runtime / Dynamic Resolution** | Strategy/Factory class reading `ExperimentService`, `LayoutBuilder`/`Breakpoints`, `ThemeRegistry`, or `get_it.pushNewScope()` | **WebLab/experiment treatments** (per-user feature gating `C`/`T1`/`T2`), **viewport/aspect-ratio UI shells** (iPhone vs iPad vs resizable Desktop/Web window), **account-scoped services** on user switch, live **theme/color-scheme** switching |

- **Experiment-gated swap rule:** Inject a small factory/selector (or read `ExperimentService` inside the orchestrator/UseCase) instead of binding one implementation permanently in `configureDependencies()` — so treatments can flip per user or on remote refresh without restarting the app.
- **Form-factor rule:** Use compile-time OS checks only for true platform constraints (e.g., Windows title bar, iOS Cupertino plugin); use **runtime `LayoutBuilder`/aspect-ratio** resolution for layout shells so iPad Split View, foldables, and resized Desktop Web windows adapt live.

## 2. Routing (`go_router`)

- Use typed routes via `go_router_builder` in `app/router/routes.dart`. Only add `go_router_builder` to `pubspec.yaml` when you actually use `@TypedGoRoute` — don't leave it unused alongside raw string paths.
- Use `StatefulShellRoute.indexedStack` for persistent bottom nav / tab stacks.
- Handle auth and onboarding guards centrally in `GoRouter.redirect` using an auth `Listenable` / stream.
- Pass only primitive IDs/query params in URLs (deep-link safe); never rely on `extra` alone for deep-linked or restorable pages.
- Avoid `Navigator.push` for app routes; reserve `showDialog` / `showModalBottomSheet` for transient overlays.

## 3. Environment Variables & Flavors (`flutter_dotenv`)

- Flavors: `mock` (optional backend-free local mode), `dev`, `staging`, `prod` with matching entrypoints (`main_mock.dart`, `main_dev.dart`, `main_staging.dart`, `main_prod.dart`).
- Load `.env.<flavor>` inside `bootstrap.dart`, validate required keys immediately into an immutable typed `AppConfig`, and register `AppConfig` in DI.
- Commit `.env.example`; gitignore `.env.mock`, `.env.dev`, `.env.staging`, `.env.prod`.
- **Security rule**: `flutter_dotenv` bundles `.env` files as inspectable app assets. Store **only non-secret config** (base URLs, timeouts, feature flags, public client IDs). Proxy private API secrets through the backend.

## 4. Logging & Observability (`talker`)

- Initialize one `Talker` instance in `bootstrap.dart` and attach:
  - `TalkerBlocObserver` → `Bloc.observer`
  - `TalkerDioLogger` → `Dio` (**always** pass `TalkerDioLoggerSettings(hiddenHeaders: {'authorization', 'cookie', 'set-cookie', 'x-api-key', 'proxy-authorization', 'dpop'})`)
  - `TalkerRouteObserver` → `GoRouter.observers`
- Route `FlutterError.onError` and `PlatformDispatcher.instance.onError` to `AppLogger` + a `CrashReporter` abstraction (swappable between Sentry / Crashlytics / NoOp in `mock` & `dev`).
- Gate verbose logs and `TalkerScreen` behind `AppConfig.enableTalkerScreen` (`false` in `prod`).
- Never log PII, passwords, tokens, OTPs, or full `Authorization` headers.
- For **annotation-based, provider-agnostic metrics** (`@Latency`, `@FailureCount`, `@TrackMetric`, `Metrics.push`, `MetricsPublisher`, AWS/GCP/Azure via OTel), see [observability-and-metrics.md](./observability-and-metrics.md).

## 5. UI, Theming, Responsiveness, L10n & Assets

- **Theming & Color Schemes**: Follow [theming.md](./theming.md) — private palettes, semantic `ThemeExtension` tokens (`context.colors`, `context.textTokens`), centralized M3 component themes, `ThemeRegistry`, and `ThemeCubit`. Zero raw hex colors, `TextStyle`s, or `isDark` checks inside feature widgets.
- **Responsiveness & Auto-UI Shells**: Follow [adaptive-ui.md](./adaptive-ui.md) — use continuous scaling inside a layout family and a composable **`AdaptiveShellResolver`** (`ViewportProfile` + ordered `ShellRule` combinators) for runtime UI shell switching across small/large phones, iPad Split View, and Desktop/Windows landscape web. All shells share the exact same `Bloc`, `UseCase`s, and `Command`s; never sniff device model strings.
- **Localization**: All UI copy lives in `lib/l10n/app_en.arb` via `flutter_localizations` + `gen_l10n`, accessed as `context.l10n.<key>`. Blocs emit typed `Failure`s/codes, never hardcoded display strings.
- **Assets**: Use `flutter_gen` (`Assets.images.logo.svg()`), never raw string paths.
- **Required UI States**: Every data-driven screen explicitly renders `loading`, `empty`, `error` (with retry), and `success`.

## 6. Experimentation & Feature Flags (WebLab-Style, Plug-and-Play)

Always abstract A/B testing, dial-ups, and feature flags behind a single `ExperimentService` (or `FeatureFlagService`) interface in `core/experiments/`—never call a vendor SDK directly in Blocs, UseCases, or widgets.

- **Default fallback until a vendor is picked**: Bind `LocalExperimentService` across `mock` **and** `dev` (or all envs initially with `@LazySingleton(as: ExperimentService)`) so `getIt<ExperimentService>()` never throws at runtime in `staging`/`prod`. Once a vendor adapter is wired, restrict `LocalExperimentService` to `@Environment('mock')` (and optionally `'dev'`).
- **Project-creation decision (TODO)**: Ask the user at project bootstrap whether connecting **Firebase** is okay (pending check on backend/SQL setup and vendor constraints). Keep Firebase Remote Config / A/B Testing as a `TODO` option until confirmed.
- **Vendor Candidates (swap behind `ExperimentService`)**:

| Option | Best Fit | Notes |
| --- | --- | --- |
| **Statsig** | Strongest statistical A/B engine + flags | Generous free tier; local evaluation avoids startup flicker |
| **PostHog** | All-in-one flags + analytics + session replay | Great for tying treatments to UX replays |
| **GrowthBook** | Open-source, warehouse-native (SQL/Postgres/Snowflake) | Self-hostable, zero vendor lock-in; fits SQL-backed stacks |
| **Flagsmith** | Lightweight open-source flags & remote config | Simple self-hosting (Docker) or cloud SaaS |
| **LaunchDarkly** | Large-enterprise RBAC & scale | First-class mobile SDKs, higher cost |
| **Firebase Remote Config + A/B** *(TODO)* | Apps already on Firebase | Easy setup, but slower A/B audience updates; confirm at project creation |

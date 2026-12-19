# Architecture, Folder Structure & Reference Lessons

Back to [SKILL.md](../SKILL.md).

## 1. Feature-First Strict Clean Architecture

```text
lib/
├── main_mock.dart                 # Optional: runs full app on Local/Fake repositories (zero backend)
├── main_dev.dart                  # Dev flavor (.env.dev)
├── main_staging.dart              # Staging flavor (.env.staging)
├── main_prod.dart                 # Prod flavor (.env.prod)
├── app/
│   ├── app.dart                   # MaterialApp.router, theme, l10n, observers
│   ├── bootstrap.dart             # Shared init: dotenv, Talker, DI, DB/Hive, Bloc.observer
│   ├── config/                    # app_config.dart, flavors.dart
│   ├── di/                        # injection.dart, injection.config.dart, modules/
│   ├── router/                    # app_router.dart, routes.dart (typed GoRouteData)
│   └── theme/                     # app_theme.dart, ThemeExtensions, spacing, breakpoints
├── core/
│   ├── commands/                  # Command, UndoableCommand, CommandHistory
│   ├── error/                     # exceptions.dart, failures.dart, dio_error_adapter.dart
│   ├── experiments/               # ExperimentService interface, LocalExperimentService, vendor adapter
│   ├── logging/                   # app_logger.dart (Talker), crash_reporter.dart, app_bloc_observer.dart
│   ├── network/                   # dio_client.dart, interceptors/, network_info.dart
│   ├── storage/                   # secure_storage, preferences, database/ (Drift), cache/ (Hive CE)
│   ├── usecases/                  # UseCase<T, Params>, NoParamsUseCase<T>, StreamUseCase<T, Params>
│   ├── utils/                     # result.dart, typedefs.dart
│   └── widgets/                   # Domain-agnostic shared UI primitives
├── features/
│   └── <feature>/
│       ├── di/                    # Optional feature DI module (inspired by employee_master)
│       ├── data/
│       │   ├── datasources/       # <feature>_remote_datasource.dart (Retrofit), _local_datasource.dart
│       │   ├── models/            # Freezed DTOs + fromJson/toJson + toEntity()
│       │   ├── mappers/           # Dedicated DTO <-> Entity mappers (when non-trivial)
│       │   └── repositories/
│       │       ├── <feature>_repository_impl.dart   # @Environment('dev'/'staging'/'prod')
│       │       └── <feature>_local_repository.dart  # @Environment('mock'); instantiated directly in tests
│       ├── domain/
│       │   ├── entities/          # Pure Dart Freezed entities
│       │   ├── repositories/      # Abstract interface returning Result<T, Failure>
│       │   ├── usecases/          # Single-responsibility UseCase classes
│       │   └── commands/          # Reversible/reusable domain commands (if needed)
│       └── presentation/
│           ├── bloc/              # Bloc (event/state/bloc) or Cubit (state/cubit)
│           ├── pages/             # Route-level screens (*_page.dart)
│           └── widgets/           # Feature-scoped widgets
├── gen/                           # flutter_gen output
└── l10n/                          # ARB files + generated localizations
```

## 2. Layer Boundaries & Cross-Feature Rules

- `presentation` → `domain` only (no DTOs, Retrofit, Drift, Dio, or `data` imports).
- `data` → `domain` (implements contracts, maps DTOs to entities, adapts exceptions to `Failure`).
- `domain` → pure Dart only (no Flutter or I/O packages).
- Features never import another feature's `data` or `presentation`. Share through `domain` contracts, use cases, or `go_router` navigation. Cross-cutting app-wide state (e.g., `ThemeCubit`, `SettingsCubit` / unit preferences) lives in `lib/app/`, never inside a feature's `presentation/` layer.
- Scope feature Blocs at route/shell level (`BlocProvider`) rather than mounting every feature Bloc globally in `app.dart`.

## 3. Swappable Local / Fake vs Real Repositories

Every feature repository has a single domain interface (e.g. `UserRepository`) and at least two implementations:

- **`*RepositoryImpl`** — bound to `dev`, `staging`, `prod` (`@Environment('dev')` etc.); coordinates remote Retrofit + local cache.
- **`*LocalRepository`** (or **`Fake*Repository`**) — bound to `mock` (and reusable in `test/` + `integration_test/`); backed by in-memory state or seeded local JSON/Drift DB with deterministic IDs and optional simulated latency.

This lets you run UI/QA demos, develop screens before APIs exist, and execute fast deterministic ITs with `flutter run -t lib/main_mock.dart`.

## 4. Enterprise Scaling Path (Single App → Melos Monorepo)

Start as a single package with the folder structure above. Promote to a **Melos workspace** when multiple apps share packages, build times hurt, or teams need compiler-enforced boundaries:

- `packages/core`, `packages/api_client`, `packages/app_ui`, `packages/storage`
- `features/<name>/<name>_domain`, `<name>_data`
- `apps/<app_name>`

## 5. Naming Suffixes Cheat Sheet

| Artifact | File | Class |
| --- | --- | --- |
| Entity | `user_entity.dart` | `UserEntity` |
| DTO / Model | `user_model.dart` | `UserModel` |
| Mapper | `user_mapper.dart` | `UserMapper` / `extension UserModelX` |
| Repo Contract | `user_repository.dart` | `abstract interface class UserRepository` |
| Real Repo | `user_repository_impl.dart` | `UserRepositoryImpl` |
| Local/Fake Repo | `user_local_repository.dart` | `UserLocalRepository` |
| Use Case | `get_user_usecase.dart` | `GetUserUseCase` |
| Command | `delete_item_command.dart` | `DeleteItemCommand` |
| Remote Source | `user_remote_datasource.dart` | `UserRemoteDataSource` |
| Local Source | `user_local_datasource.dart` | `UserLocalDataSource` |
| Bloc / Cubit | `user_bloc.dart` / `theme_cubit.dart` | `UserBloc` / `ThemeCubit` |
| Page / Widget | `user_profile_page.dart` / `user_avatar.dart` | `UserProfilePage` / `UserAvatar` |
| Drift DAO | `users_dao.dart` | `UsersDao` |

## 6. Research Takeaways (Top 10 Flutter Repos + Local Project)

### Top Open-Source / Enterprise Flutter References

| Repository | Scale / Focus | Pattern Adopted Into Our Standard |
| --- | --- | --- |
| `immich-app/immich` | ~115k⭐ photo platform | Strict API contract decoupling, background sync queues, local caching |
| `localsend/localsend` | ~104k⭐ cross-platform transfer | Workspace package split (`core`, isolates) & heavy I/O off the UI isolate |
| `AppFlowy-IO/AppFlowy` | ~80k⭐ modular workspace | Hard boundary between core engine logic and Flutter presentation shell |
| `team-spotube/spotube` | ~50k⭐ media client | Interface-driven provider abstraction decoupling data sources from UI lifecycle |
| `flutter/samples` (`compass_app`) | ~19k⭐ official reference | Multiple `main_<env>.dart` entrypoints, **Local/Fake repos**, **Command pattern** |
| `felangel/bloc` (`flutter_todos`) | ~12k+⭐ Bloc reference | Repository separation, pure Bloc/Cubit presentation, `bloc_test` idioms |
| `VeryGoodOpenSource/very_good_core` | VGV enterprise template | Flavors, `very_good_analysis`, strict coverage discipline, Melos scaling |
| `krille-chan/fluffychat` | ~3k+⭐ Matrix client | Feature-first UI isolated from protocol SDK, adaptive Material You layouts |
| `guilherme-v/flutter-clean-architecture-example` | ~880+⭐ Clean Arch showcase | Layer isolation with swappable state management, M3, full unit/widget tests |
| ResoCoder TDD + `growerp/growerp` | Reference blueprint & ERP | Inside-out **TDD workflow**, `UseCase` classes, ERP multi-module scaling |

*(Note: Most very high-star consumer apps like Immich, AppFlowy, and LocalSend adapt Clean Architecture pragmatically rather than dogmatically; we combine their proven modularity, isolate/sync, and env-swapping practices with strict Clean Architecture boundaries.)*

### Inspiration & Improvements From Your Local Project (`employee_master`)

Inspected from `C:\Users\Jugal\GitProjects\Employee-Master\Accuera\Flutter application\employee_master`:

- **Kept & evolved**: Feature-first `data`/`domain`/`presentation`, per-feature DI modularity (`di_init.dart` → `injectable` modules), explicit `UseCase<Type, Params>` contract, `DioErrorAdapter` (now inside `core/error/`), global `auth_notifier` driving `go_router` redirects, and explicit `ProcessState` / `DataState` (upgraded to Freezed + Dart 3 `sealed Result<S, F>`).
- **Fixed in our new standard**: No mixing `http` + `dio`, no manual `GetIt` registration boilerplate, no committed `lib/temp/` or empty skeleton features, strict DTO↔Entity separation, `very_good_analysis` instead of default `flutter_lints`, and full TDD + IT coverage instead of a lone default `widget_test.dart`.

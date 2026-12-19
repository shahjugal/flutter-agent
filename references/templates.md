# Flutter Standards â€” Starter Templates

Back to [SKILL.md](../SKILL.md).

## 1. `Result<S, F>` & `Failure`

`lib/core/utils/result.dart`:

```dart
sealed class Result<S, F> {
  const Result();

  const factory Result.success(S value) = Success<S, F>;
  const factory Result.failure(F failure) = Err<S, F>;

  R fold<R>({
    required R Function(S value) onSuccess,
    required R Function(F failure) onFailure,
  }) =>
      switch (this) {
        Success(:final value) => onSuccess(value),
        Err(:final failure) => onFailure(failure),
      };

  bool get isSuccess => this is Success<S, F>;
  bool get isFailure => this is Err<S, F>;
}

final class Success<S, F> extends Result<S, F> {
  const Success(this.value);
  final S value;
}

final class Err<S, F> extends Result<S, F> {
  const Err(this.failure);
  final F failure;
}
```

`lib/core/utils/typedefs.dart`:

```dart
import 'package:your_app/core/error/failures.dart';
import 'package:your_app/core/utils/result.dart';

typedef ResultFuture<T> = Future<Result<T, Failure>>;
typedef ResultStream<T> = Stream<Result<T, Failure>>;
typedef ResultVoid = Future<Result<void, Failure>>;
```

`lib/core/error/failures.dart`:

```dart
sealed class Failure {
  const Failure({required this.message, this.code});
  final String message;
  final String? code;
}

final class NetworkFailure extends Failure {
  const NetworkFailure({super.message = 'No internet connection', super.code});
}

final class ServerFailure extends Failure {
  const ServerFailure({required super.message, super.code, this.statusCode});
  final int? statusCode;
}

final class UnauthorizedFailure extends Failure {
  const UnauthorizedFailure({super.message = 'Session expired', super.code});
}

final class CacheFailure extends Failure {
  const CacheFailure({super.message = 'Local storage error', super.code});
}

final class ValidationFailure extends Failure {
  const ValidationFailure({required super.message, super.code});
}

final class UnexpectedFailure extends Failure {
  const UnexpectedFailure({
    super.message = 'An unexpected error occurred',
    super.code,
  });
}
```

## 2. Base `UseCase`

`lib/core/usecases/usecase.dart`:

```dart
import 'package:your_app/core/utils/typedefs.dart';

abstract interface class UseCase<T, Params> {
  ResultFuture<T> call(Params params);
}

abstract interface class NoParamsUseCase<T> {
  ResultFuture<T> call();
}

abstract interface class StreamUseCase<T, Params> {
  ResultStream<T> call(Params params);
}

final class NoParams {
  const NoParams();
}
```

## 3. `Command`, `UndoableCommand` & `CommandHistory`

`lib/core/commands/command.dart`:

```dart
import 'package:your_app/core/utils/result.dart';
import 'package:your_app/core/utils/typedefs.dart';

abstract interface class Command {
  String get label;
  ResultVoid execute();
}

abstract interface class UndoableCommand implements Command {
  ResultVoid undo();
}

class CommandHistory {
  CommandHistory({this.maxSize = 50});

  final int maxSize;
  final List<UndoableCommand> _undoStack = [];
  final List<UndoableCommand> _redoStack = [];
  bool _isBusy = false;

  bool get canUndo => _undoStack.isNotEmpty && !_isBusy;
  bool get canRedo => _redoStack.isNotEmpty && !_isBusy;
  bool get isBusy => _isBusy;

  ResultVoid execute(UndoableCommand command) async {
    if (_isBusy) return const Result.success(null);
    _isBusy = true;
    try {
      final result = await command.execute();
      if (result.isSuccess) {
        _undoStack.add(command);
        if (_undoStack.length > maxSize) _undoStack.removeAt(0);
        _redoStack.clear();
      }
      return result;
    } finally {
      _isBusy = false;
    }
  }

  ResultVoid undo() async {
    if (!canUndo) return const Result.success(null);
    _isBusy = true;
    try {
      final command = _undoStack.last;
      final result = await command.undo();
      if (result.isSuccess) {
        _undoStack.removeLast();
        _redoStack.add(command);
      }
      return result;
    } finally {
      _isBusy = false;
    }
  }

  ResultVoid redo() async {
    if (!canRedo) return const Result.success(null);
    _isBusy = true;
    try {
      final command = _redoStack.last;
      final result = await command.execute();
      if (result.isSuccess) {
        _redoStack.removeLast();
        _undoStack.add(command);
      }
      return result;
    } finally {
      _isBusy = false;
    }
  }

  void clear() {
    _undoStack.clear();
    _redoStack.clear();
  }
}
```

Example reversible command (`domain/commands/rename_task_command.dart`):

```dart
import 'package:your_app/core/commands/command.dart';
import 'package:your_app/core/utils/typedefs.dart';
import 'package:your_app/features/tasks/domain/usecases/rename_task_usecase.dart';

class RenameTaskCommand implements UndoableCommand {
  const RenameTaskCommand({
    required RenameTaskUseCase renameTask,
    required this.taskId,
    required this.oldTitle,
    required this.newTitle,
  }) : _renameTask = renameTask;

  final RenameTaskUseCase _renameTask;
  final String taskId;
  final String oldTitle;
  final String newTitle;

  @override
  String get label => 'Rename task';

  @override
  ResultVoid execute() =>
      _renameTask(RenameTaskParams(id: taskId, title: newTitle));

  @override
  ResultVoid undo() =>
      _renameTask(RenameTaskParams(id: taskId, title: oldTitle));
}
```

## 4. Swappable `LocalRepository` vs `RepositoryImpl`

`lib/features/tasks/data/repositories/tasks_local_repository.dart`:

```dart
import 'package:injectable/injectable.dart';
import 'package:your_app/core/error/failures.dart';
import 'package:your_app/core/utils/result.dart';
import 'package:your_app/core/utils/typedefs.dart';
import 'package:your_app/features/tasks/domain/entities/task_entity.dart';
import 'package:your_app/features/tasks/domain/repositories/tasks_repository.dart';

@Environment('mock')
@LazySingleton(as: TasksRepository)
class TasksLocalRepository implements TasksRepository {
  @factoryMethod
  TasksLocalRepository() : this.seeded();

  TasksLocalRepository.seeded({List<TaskEntity>? seed})
      : _items = {for (final item in seed ?? _defaultSeed) item.id: item};

  static const _defaultSeed = <TaskEntity>[
    TaskEntity(id: '1', title: 'Set up Clean Architecture'),
    TaskEntity(id: '2', title: 'Write TDD unit & IT tests'),
  ];

  final Map<String, TaskEntity> _items;
  bool shouldFail = false;

  @override
  ResultFuture<List<TaskEntity>> getTasks() async {
    if (shouldFail) return const Result.failure(NetworkFailure());
    return Result.success(_items.values.toList());
  }

  @override
  ResultVoid renameTask({required String id, required String title}) async {
    if (shouldFail) return const Result.failure(NetworkFailure());
    final existing = _items[id];
    if (existing == null) {
      return const Result.failure(ValidationFailure(message: 'Task not found'));
    }
    _items[id] = existing.copyWith(title: title);
    return const Result.success(null);
  }
}
```

> Tag the real `TasksRepositoryImpl` with `@LazySingleton(as: TasksRepository, env: ['dev', 'staging', 'prod'])`.

## 5. `AppConfig` (`flutter_dotenv`)

`lib/app/config/app_config.dart`:

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

enum Flavor { mock, dev, staging, prod }

final class AppConfig {
  const AppConfig({
    required this.flavor,
    required this.baseUrl,
    required this.connectTimeoutMs,
    required this.receiveTimeoutMs,
    required this.enableTalkerScreen,
  });

  factory AppConfig.fromEnv(Flavor flavor) {
    String requireKey(String key) {
      final value = dotenv.env[key];
      if (value == null || value.isEmpty) {
        throw StateError('Missing required env key: $key');
      }
      return value;
    }

    int parseTimeout(String key, int fallback) {
      final raw = dotenv.env[key];
      if (raw == null || raw.isEmpty) return fallback;
      final parsed = int.tryParse(raw);
      if (parsed == null) {
        throw StateError('Invalid integer for env key $key: "$raw"');
      }
      return parsed;
    }

    return AppConfig(
      flavor: flavor,
      baseUrl: flavor == Flavor.mock ? '' : requireKey('BASE_URL'),
      connectTimeoutMs: parseTimeout('CONNECT_TIMEOUT_MS', 15000),
      receiveTimeoutMs: parseTimeout('RECEIVE_TIMEOUT_MS', 15000),
      enableTalkerScreen: flavor != Flavor.prod,
    );
  }

  final Flavor flavor;
  final String baseUrl;
  final int connectTimeoutMs;
  final int receiveTimeoutMs;
  final bool enableTalkerScreen;
}
```

## 6. TDD Command & History Test Skeleton

`test/core/commands/command_history_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:your_app/core/commands/command.dart';
import 'package:your_app/features/tasks/data/repositories/tasks_local_repository.dart';
import 'package:your_app/features/tasks/domain/commands/rename_task_command.dart';
import 'package:your_app/features/tasks/domain/usecases/rename_task_usecase.dart';

void main() {
  late TasksLocalRepository repo;
  late RenameTaskUseCase renameTask;
  late CommandHistory history;

  setUp(() {
    repo = TasksLocalRepository.seeded();
    renameTask = RenameTaskUseCase(repo);
    history = CommandHistory();
  });

  test('execute, undo, and redo update entity state cleanly', () async {
    final cmd = RenameTaskCommand(
      renameTask: renameTask,
      taskId: '1',
      oldTitle: 'Set up Clean Architecture',
      newTitle: 'Strict Clean Architecture',
    );

    expect((await history.execute(cmd)).isSuccess, isTrue);
    expect(history.canUndo, isTrue);

    expect((await history.undo()).isSuccess, isTrue);
    expect(history.canRedo, isTrue);

    expect((await history.redo()).isSuccess, isTrue);
  });
}
```

## 7. `analysis_options.yaml` (`very_good_analysis` + Maximum Type Safety)

```yaml
include: package:very_good_analysis/analysis_options.yaml

analyzer:
  language:
    strict-casts: true       # No implicit downcasts (Object/dynamic -> T)
    strict-inference: true   # No silent fallback to dynamic
    strict-raw-types: true   # No bare generic types (List, Map)
  errors:
    missing_required_param: error
    missing_return: error
    invalid_annotation_target: ignore # Freezed + json_serializable
    todo: ignore # Keep intentional TODOs from breaking --fatal-infos
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"
    - "**/*.config.dart"
    - "lib/gen/**"
    - "lib/l10n/**"

linter:
  rules:
    public_member_api_docs: false
    always_declare_return_types: true
    avoid_annotating_with_dynamic: true
    avoid_dynamic_calls: true
    unawaited_futures: true
    discarded_futures: true
```

> Zero-cost strongly typed IDs in Dart 3 (`domain/entities/`):
> `extension type const TaskId(String value) {}` â€” prevents accidentally passing a `UserId` where a `TaskId` is expected, with zero runtime overhead.
> Enforce in CI with `flutter analyze --fatal-infos --fatal-warnings`.

## 8. Baseline `pubspec.yaml` Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter
  intl: any
  flutter_bloc: any
  bloc_concurrency: any
  dio: any
  retrofit: any
  get_it: any
  injectable: any
  go_router: any
  freezed_annotation: any
  json_annotation: any
  # Local Storage (include ONLY what the app uses)
  drift: any
  drift_flutter: any
  hive_ce: any
  hive_ce_flutter: any
  shared_preferences: any
  flutter_secure_storage: any
  # hydrated_bloc: any # Optional: cross-platform persisted Bloc/Cubit state
  flutter_dotenv: any
  talker: any
  talker_flutter: any
  talker_dio_logger: any
  talker_bloc_logger: any
  flutter_screenutil: any # Optional: mobile-first proportional scaling only

dev_dependencies:
  flutter_test:
    sdk: flutter
  integration_test:
    sdk: flutter
  bloc_test: any
  mocktail: any
  alchemist: ^0.15.0 # Use ^0.15.0 for Flutter 3.44+/3.50+ material_ui (^0.14.0 only on legacy flutter/material.dart)
  # patrol: any # Optional (Option D migration): add ONLY when opted in
  build_runner: any
  freezed: any
  json_serializable: any
  retrofit_generator: any
  injectable_generator: any
  go_router_builder: any
  drift_dev: any
  hive_ce_generator: any
  flutter_gen_runner: any
  very_good_analysis: any
```

> Replace `any` with real pinned caret versions using `flutter pub add` / `flutter pub add --dev` when bootstrapping a project â€” never commit `any` to a real app.

## 8b. DTO, Retrofit, `RepositoryImpl` & Freezed `Bloc` Snippets

`lib/features/tasks/data/models/task_model.dart`:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:your_app/features/tasks/domain/entities/task_entity.dart';

part 'task_model.freezed.dart';
part 'task_model.g.dart';

@freezed
class TaskModel with _$TaskModel {
  const factory TaskModel({
    required String id,
    required String title,
  }) = _TaskModel;

  const TaskModel._();

  factory TaskModel.fromJson(Map<String, Object?> json) =>
      _$TaskModelFromJson(json);

  TaskEntity toEntity() => TaskEntity(id: id, title: title);
}
```

`lib/features/tasks/data/datasources/tasks_remote_datasource.dart`:

```dart
import 'package:dio/dio.dart';
import 'package:injectable/injectable.dart';
import 'package:retrofit/retrofit.dart';
import 'package:your_app/features/tasks/data/models/task_model.dart';

part 'tasks_remote_datasource.g.dart';

@RestApi()
@lazySingleton
abstract class TasksRemoteDataSource {
  @factoryMethod
  factory TasksRemoteDataSource(Dio dio) = _TasksRemoteDataSource;

  @GET('/tasks')
  Future<List<TaskModel>> getTasks();
}
```

`lib/features/tasks/data/repositories/tasks_repository_impl.dart`:

```dart
@LazySingleton(as: TasksRepository, env: ['dev', 'staging', 'prod'])
class TasksRepositoryImpl implements TasksRepository {
  const TasksRepositoryImpl(this._remote, this._local, this._logger);

  final TasksRemoteDataSource _remote;
  final TasksLocalDataSource _local;
  final AppLogger _logger;

  @override
  ResultFuture<List<TaskEntity>> getTasks() async {
    try {
      final models = await _remote.getTasks();
      await _local.cacheTasks(models);
      return Result.success(models.map((m) => m.toEntity()).toList());
    } on DioException catch (e, st) {
      if (e.type == DioExceptionType.connectionError ||
          e.type == DioExceptionType.connectionTimeout) {
        final cached = await _local.getTasks();
        if (cached.isNotEmpty) {
          return Result.success(cached.map((m) => m.toEntity()).toList());
        }
        return const Result.failure(NetworkFailure());
      }
      if (e.response?.statusCode == 401) {
        return const Result.failure(UnauthorizedFailure());
      }
      _logger.error('Failed to fetch tasks', e, st);
      return Result.failure(
        ServerFailure(
          message: e.message ?? 'Server error',
          statusCode: e.response?.statusCode,
        ),
      );
    } on Object catch (e, st) {
      _logger.error('Unexpected error fetching tasks', e, st);
      return const Result.failure(UnexpectedFailure());
    }
  }
}
```

`lib/features/tasks/presentation/bloc/tasks_bloc.dart`:

```dart
part 'tasks_event.dart';
part 'tasks_state.dart';
part 'tasks_bloc.freezed.dart';

@injectable
class TasksBloc extends Bloc<TasksEvent, TasksState> {
  TasksBloc(this._getTasks) : super(const TasksState.initial()) {
    on<_Started>(_onStarted);
  }

  final GetTasksUseCase _getTasks;

  Future<void> _onStarted(_Started event, Emitter<TasksState> emit) async {
    emit(const TasksState.loading());
    final result = await _getTasks();
    switch (result) {
      case Success(:final value):
        emit(TasksState.loaded(value));
      case Err(:final failure):
        emit(TasksState.error(failure));
    }
  }
}
```


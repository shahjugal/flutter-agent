# State Management, UseCases & Command Pattern (Undo/Redo)

Back to [SKILL.md](../SKILL.md).

## 1. UseCase Classes

Every domain action is a single-responsibility callable class in `domain/usecases/`:

- Implements `UseCase<T, Params>`, `NoParamsUseCase<T>`, or `StreamUseCase<T, Params>` from `core/usecases/usecase.dart`.
- Coordinates one business operation (calling 1+ repository contracts, applying pure domain rules/validation).
- Returns `ResultFuture<T>` / `Stream<Result<T, Failure>>`.
- Blocs and Cubits **only** depend on UseCases (or a `CommandInvoker` wrapping UseCases), never directly on repositories or data sources.

## 2. Command Pattern & Undo / Redo

Use the **Command Pattern** alongside UseCases whenever:

- The same action can be triggered from **multiple inputs** (toolbar button, swipe gesture, context menu, keyboard shortcut, voice/deep-link) without duplicating logic.
- A single app ships **different UI shells per form factor** (e.g., iPhone portrait, iPad split-view, Windows/Desktop landscape web) — swapping or maintaining completely separate presentation layouts stays trivial because every shell dispatches the exact same `UseCase`s and `Command`s without duplicating business rules or rollback logic.
- Actions must support **Undo / Redo** (`execute()` + `undo()`).
- You want centralized **re-entrancy guarding**, **execution logging** (Talker), or **history limits**.

### How UseCases and Commands Fit Together

- **`UseCase`**: Encapsulates the *business rule* (e.g., `DeleteTaskUseCase`, `RestoreTaskUseCase`, `RenameItemUseCase`). Stateless and pure.
- **`UndoableCommand`**: Encapsulates a *reversible user action instance* holding the minimal state/delta needed to undo & redo (e.g., `oldTitle`, `newTitle`, or deleted `TaskEntity`), delegating actual work to `UseCase`s.
- **`CommandHistory` (Invoker)**: Maintains bounded `_undoStack` and `_redoStack` (e.g. `maxSize: 50`), clears redo stack on new command execution, guards against concurrent/re-entrant execution while an async command is in flight, and exposes `canUndo`, `canRedo`, `execute(cmd)`, `undo()`, and `redo()`.

### Multi-Input Wiring Example

Because the command is decoupled from widgets:
- **Button `onPressed`**: `bloc.add(const EditorEvent.undoRequested())`
- **Swipe / drag gesture**: `bloc.add(EditorEvent.itemDeleted(item))` → executes `DeleteItemCommand` (records undo)
- **Keyboard shortcut (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`)**: `Shortcuts`/`Actions` dispatches `EditorEvent.undoRequested()` / `redoRequested()`
- **Snackbar "Undo"**: triggers the exact same `undoRequested` event—zero duplicated rollback code.

### Rules for Undo/Redo Safety

1. Prefer **delta / snapshot of the affected entity** rather than deep-copying an entire large document/list on every action.
2. For optimistic remote mutations, only push onto `_undoStack` once the command succeeds (or roll back the local state and emit a `Failure` if `execute()` fails).
3. If `undo()` itself fails (e.g., network error on server restore), keep the command available for retry or clear history and surface a `Failure`—never silently swallow undo errors.
4. Keep `CommandHistory` scoped to the feature Bloc/Cubit (or editor session) and cap stack size to avoid unbounded memory growth.
5. Never put `BuildContext`, snackbars, or widgets inside a `Command` or `UseCase`.

## 3. `flutter_bloc`: Bloc vs Cubit

| Use **Bloc** When | Use **Cubit** When |
| --- | --- |
| Complex user flows with event audit trail | Simple, direct UI state (tabs, filters, theme toggle) |
| Need `bloc_concurrency` (`restartable`, `droppable`, `debounce`) | Single straightforward fetch/update |
| Multi-input command dispatching / undo-redo stacks | Local form step or dialog state |

### State & Event Conventions

- **Events**: Always `@freezed sealed class` unions.
- **States**:
  - Use a single `@freezed` state class with an explicit status enum (`initial`, `loading`, `success`, `failure`) when keeping previous data visible during refresh or showing `canUndo` / `canRedo` flags.
  - Use a `@freezed sealed class` union (`initial`, `loading`, `loaded`, `error`) when states are mutually exclusive.
- **UI Separation**:
  - Provide via `BlocProvider(create: (_) => getIt<FeatureBloc>())` at page/route scope.
  - Side effects (navigation, snackbars, dialogs) live strictly in `BlocListener` / `BlocConsumer` (`listenWhen`), never inside `builder`.
  - Use `BlocSelector` / `buildWhen` to prevent needless rebuilds.
  - Register `TalkerBlocObserver` globally in `bootstrap.dart`.

# Cross-Platform Scheduled Jobs & Background Execution

Back to [SKILL.md](../SKILL.md).

## 1. Unified Plug-and-Play Contract (`JobScheduler`)

Wrap background scheduling behind a single **`JobScheduler`** interface in `core/jobs/` — never call `Workmanager()` directly inside `domain/`, `presentation/`, or feature repositories.

```text
lib/core/jobs/
├── domain/
│   ├── job_models.dart              # extension type JobId, JobSchedule, JobConstraints, JobRetryPolicy, JobResult
│   ├── job_handler.dart             # abstract interface class JobHandler (idempotent execute(payload))
│   └── job_scheduler.dart           # abstract interface class JobScheduler (schedule, cancel, cancelForAccount)
├── data/
│   ├── workmanager_job_scheduler.dart # Adapter over workmanager ^0.10.10 (Android/iOS/macOS/Web/Linux)
│   ├── windows_job_scheduler.dart   # In-process Timer/Isolate (system tray) or Task Scheduler IPC adapter
│   ├── local_job_scheduler.dart     # @Environment('mock') / tests: in-memory queue + runNow(jobId)
│   ├── job_outbox_store.dart        # Drift table for durable pending jobs (per-user scoped)
│   └── job_dispatcher.dart          # @pragma('vm:entry-point') + minimal headless bootstrap
```

## 2. Platform Support & Realities (`workmanager ^0.10.10`)

| Platform | Adapter / Underlying API | Real-World Constraints |
| --- | --- | --- |
| **Android** | `workmanager_android` (native `WorkManager`) | Most reliable. Survives app kill & reboot. Supports constraints (network, charging), retries, and `ForegroundServiceConfig` for long uploads/syncs. |
| **iOS** | `workmanager_apple` (`BGTaskScheduler`) | Opportunistic only (OS decides timing; ≥15 min minimum; throttled on low battery). Never exact wall-clock. |
| **macOS** | `workmanager_apple` (`NSBackgroundActivityScheduler`) | Runs only while app is open/backgrounded — not reliably after full quit. |
| **Web** *(experimental)* | `workmanager_web` (Service Worker + Web Worker) | Periodic Background Sync requires **Chromium + installed PWA** (~12 hr min interval). No exact closed-tab cron; Safari/Firefox need foreground/resume fallback. |
| **Linux** *(experimental)* | `workmanager_linux` (`systemd` user units) | `.timer`/`.service` with `Persistent=true`; requires active `systemd` user session. |
| **Windows** | Custom `windows_job_scheduler.dart` | Not supported by `workmanager`. Use in-process `Timer`/background `Isolate` (if kept in system tray) or native Windows Task Scheduler / Service via local IPC. |

> **Authoritative Timing Rule:** Never rely on client-side schedulers for exact business-critical deadlines (billing, compliance reminders, SLA jobs). Trigger those from backend schedulers (EventBridge / Cloud Scheduler / Azure Timer) + push notifications.

## 3. Enterprise Design Rules

1. **Durable Outbox + Opportunistic Drain:** Persist pending work in a Drift outbox table (`job_outbox_store.dart`) instead of trusting OS schedulers as the sole source of truth. Drain the queue from **both** the OS scheduler **and** foreground resume (`AppLifecycleState.resumed`) / network reconnect.
2. **Headless Isolate Bootstrap:** `@pragma('vm:entry-point') callbackDispatcher()` executes in a **separate background isolate** with no existing `get_it` singletons, `Bloc`s, or `BuildContext`. Run a **minimal headless bootstrap** (`dotenv`, `AppConfig`, `SecureStorageService`, `CredentialVault`, `MetricsPublisher`, and `JobHandler` registry — zero UI/Theme/`GoRouter` init).
3. **Mandatory Idempotency:** OS schedulers may run the same job twice (retries, catch-up, process kill mid-write). Every `JobHandler` must accept an idempotency key and tolerate duplicate execution safely.
4. **Return Accurate Retry Signals:** Map transient network/5xx errors to `retry` (bounded exponential backoff + max attempts), permanent 4xx/validation errors to `permanentFailure` (do not spin forever), and publish counts/latency via `MetricsPublisher` (`@Latency` / `@FailureCount`).
5. **Multi-Account Safety:** Never read a global "active user" pointer inside a background job. Carry explicit `UserId` in the job payload, confirm the account is still signed in before executing, and call `cancelForAccount(userId)` during per-account logout (extends [auth-and-secrets.md](./auth-and-secrets.md)).
6. **Battery & Constraints:** Default sync jobs to `requiresNetwork: true`; gate large uploads/backups on unmetered Wi-Fi + charging when non-urgent. Keep payloads tiny primitive maps (never large blobs — reference Drift row IDs instead).

## 4. Testing (`LocalJobScheduler`)

- Use `LocalJobScheduler` under `@Environment('mock')` and unit/IT tests: assert `schedule(...)` stored the expected `JobId`/constraints, invoke `runNow(jobId)` deterministically (zero real timers or native plugins), and verify `cancelForAccount(userId)` cancels only that user's jobs.
- Unit-test every `JobHandler` for **idempotency** (running twice produces the same state), transient retry vs permanent failure handling, and **signed-out account skip**.
- On mobile release gates, verify one real background execution via `adb shell cmd jobscheduler run` (Android) and Xcode `BGTaskScheduler` simulate command (iOS).

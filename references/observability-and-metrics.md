# Provider-Agnostic Annotation-Based Metrics & Observability

Back to [SKILL.md](../SKILL.md).

## 1. Core Principle: Zero Vendor Lock-In

All apps publish **structured metrics** (failure count, success count, latency, and custom domain counters/gauges) through a single **`MetricsPublisher`** interface in `core/metrics/`. Today it can target **AWS CloudWatch** (via backend ingestion/OTel); tomorrow it can swap to **OpenTelemetry (OTel)**, **Datadog**, **Prometheus**, **GCP Cloud Monitoring**, or **Firebase Performance** by changing only the DI binding — zero edits in `domain/`, `data/`, or `presentation/`.

```text
lib/core/metrics/
├── metric_models.dart                 # MetricPoint, MetricUnit, MetricDimensions (pure Dart, typed)
├── metric_annotations.dart            # @TrackMetric, @Latency, @FailureCount (pure Dart annotations)
├── metrics.dart                       # Metrics.push(name, value, ...) facade delegating to MetricsPublisher
├── metrics_publisher.dart             # abstract interface class MetricsPublisher
├── local_metrics_publisher.dart       # @Environment('mock'/'dev') -> Talker / in-memory buffer for tests
├── batching_metrics_publisher.dart    # Optional decorator: flush queue, retry, drop-on-overflow
└── adapters/                          # Provider-specific impls (CloudWatchProxy, OTel, Datadog, etc.)
```

*(Note: Because Flutter AOT forbids `dart:mirrors`, Dart annotations **never** intercept calls via runtime reflection. Pair annotations with a **`build_runner` / `source_gen` generator** emitting typed wrapper/decorator classes.)*

## 2. Two-Tier Automatic Capture

### Tier A — Annotation-Driven Codegen (`@Latency`, `@FailureCount`, `@TrackMetric`)
Annotate methods on `UseCase`s, `RepositoryImpl`s, or services using pure-Dart annotations (`core/metrics/metric_annotations.dart`):

- **`@Latency('user.fetch.latency')`** — wraps execution in a `Stopwatch` and records duration in `milliseconds`.
- **`@FailureCount('order.submit.failure')`** — counts failures (and tags optional `failureType` dimension, e.g., `network`, `server`, `unauthorized`).
- **`@TrackMetric(name: '...', measureLatency: true, countFailures: true, unit: MetricUnit.milliseconds)`** — combines latency + success/failure count + static dimensions.
- A local codegen package (`packages/metrics_generator` using `source_gen` + `analyzer`) generates a **`*WithMetrics`** typed decorator class (`*.metrics.g.dart`) registered with `@LazySingleton(as: Interface, ...)` in DI — zero `Stopwatch` or `try/catch` boilerplate inside business logic.

### Tier A.2 — Custom / User-Defined Metrics (`Metrics.push`)
For ad-hoc domain metrics inside methods or callbacks, call:
```dart
Metrics.push('checkout.cart_value', total, unit: MetricUnit.count, dimensions: {'tier': 'pro'});
```
`Metrics` is a thin static facade initialized in `bootstrap.dart` that delegates directly to the DI-bound `MetricsPublisher` (defaulting to a no-op if uninitialized, with `Metrics.configure(publisher)` / `Metrics.resetForTest()` for isolated tests). Use constructor-injected `MetricsPublisher` in pure-Dart domain classes if you want zero static access.

### Tier B — Cross-Cutting Interceptors / Observers (Zero Annotations Needed)
Auto-publish baseline operational metrics globally:
1. **`MetricsDioInterceptor`** — HTTP request latency, status-code buckets (`2xx`/`4xx`/`5xx`), timeout/failure counts by **normalized route template** (e.g., `/users/:id`, never raw UUIDs!).
2. **`MetricsBlocObserver`** — unhandled Bloc/Cubit errors and slow event handling.
3. **`CommandHistory` hook** — `execute()` / `undo()` / `redo()` latency and failure counts by `command.label`.

*(Confirmed: no turnkey Spring/Micrometer-style AOP `@Latency`/`@FailureCount` package exists on `pub.dev` because Dart AOT forbids `dart:mirrors`. Our internal pluggable pair — **`packages/metrics_annotations`** + **`packages/metrics_generator`** using `source_gen` — is the clean idiomatic solution.)*

## 3. Provider Adapter Options

| Target Backend | Recommended Client Adapter Strategy |
| --- | --- |
| **OpenTelemetry (OTel)** *(Best portable choice)* | Export OTLP/HTTP metrics via your backend collector (`ADOT` / OTel Collector); collector fans out to **AWS CloudWatch**, **GCP Cloud Monitoring**, **Azure Monitor**, **Datadog**, or **Prometheus** with **zero app releases**. |
| **AWS CloudWatch** | **Never embed AWS IAM write keys in the app binary.** Flush batched `MetricPoint`s over HTTPS to a thin backend endpoint / API Gateway → CloudWatch **EMF (Embedded Metric Format)** or `PutMetricData`. |
| **GCP Cloud Monitoring / Azure Monitor** | Route via the OTel Collector (preferred) or add a dedicated `adapters/*_metrics_publisher.dart` behind `MetricsPublisher` + DI `@module`. |
| **Datadog / Firebase Perf** | Plug into a dedicated `adapters/*_metrics_publisher.dart` behind `MetricsPublisher` + DI `@module`. |
| **`mock` / `dev` / Tests** | `LocalMetricsPublisher` records metrics in memory (assertable in unit/IT tests!) and optionally logs summaries to `Talker`. |

## 4. Strict Guardrails (Cardinality, Privacy, Resilience & Performance)

1. **Non-blocking & Fail-Safe:** `publish()` must be fire-and-forget (buffered/batched) and **never** throw into or block user flows. On queue overflow, drop oldest metrics safely and record a local diagnostic via `Talker`.
2. **Low-Cardinality Dimensions Only:** Allowed dimensions include `appVersion`, `flavor`, `platform` (`android`/`ios`/`web`), `routeTemplate`, `experimentTreatment`, `failureType`. **Never** put `userId`, `email`, `requestId`, raw URLs with IDs, or free-form error messages as metric dimensions (prevents CloudWatch/Datadog bill explosion).
3. **Zero PII / Secrets:** Scrub tokens, credentials, and personal fields before emitting.
4. **Offline / Lifecycle Flushing:** Flush batches periodically (e.g., every 30 s or N items), on app background (`AppLifecycleState.paused`), and discard/cap retries when offline so metrics never starve real user API traffic.
5. **Typed Names & Units:** Define metric name constants/enums centrally per feature (e.g., `AuthMetrics.loginLatency`) and always pass explicit `MetricUnit` (`count`, `milliseconds`, `bytes`, `percent`).

## 5. Testing Standards

- Unit-test generated `*WithMetrics` decorators using `LocalMetricsPublisher`: verify latency `>= 0`, `success` counter increments on `Result.success`, `failure` counter + `failureType` dimension increment on `Result.failure`, and original `Result` is returned untouched.
- Unit-test `BatchingMetricsPublisher` (flush threshold, timer, drop-on-overflow, swallows transport errors).
- Assert zero high-cardinality or PII keys in contract tests for every provider adapter.

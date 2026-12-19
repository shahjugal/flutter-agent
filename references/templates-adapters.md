# Flutter Standards — Adapter, Metrics & Theme Templates

Back to [SKILL.md](../SKILL.md) · Core templates: [templates.md](./templates.md).

## 9. Plug-and-Play Platform Adapter (Conditional Export + DI)

`lib/core/storage/secure_storage_service.dart`:

```dart
abstract interface class SecureStorageService {
  Future<void> write(String key, String value);
  Future<String?> read(String key);
  Future<void> delete(String key);
  Future<void> clear();
}
```

`lib/core/storage/secure_storage_factory.dart`:

```dart
export 'secure_storage_stub.dart'
    if (dart.library.io) 'secure_storage_io.dart'
    if (dart.library.js_interop) 'secure_storage_web.dart';
```

Each target file (`*_io.dart`, `*_web.dart`, `*_stub.dart`) exposes:

```dart
SecureStorageService createSecureStorageService() => /* platform impl */;
```

Register once via `@module` in `lib/app/di/modules/storage_module.dart`:

```dart
import 'package:injectable/injectable.dart';
import 'package:your_app/core/storage/secure_storage_factory.dart';
import 'package:your_app/core/storage/secure_storage_service.dart';

@module
abstract class StorageModule {
  @lazySingleton
  SecureStorageService get secureStorage => createSecureStorageService();
}
```

> Apply the exact same `interface` + conditional `export` + `@module` pattern for Drift/SQLite vs IndexedDB/Hive, file picking, biometrics, or crash reporting. Swap a package without touching a single line in `domain/` or `presentation/`.

## 10. Plug-and-Play `ExperimentService` (WebLab-Style Flags & Treatments)

`lib/core/experiments/experiment_service.dart`:

```dart
abstract interface class ExperimentService {
  /// Returns treatment key (e.g. 'C', 'T1', 'T2') or defaultValue.
  String getTreatment(String experimentKey, {String defaultValue = 'C'});

  /// Simple boolean dial-up / feature flag.
  bool isEnabled(String flagKey, {bool defaultValue = false});

  /// Records exposure/assignment only when the treatment affects behavior.
  void logExposure(String experimentKey, String treatment);
}
```

`lib/core/experiments/local_experiment_service.dart` (for `mock`, `dev`, and tests):

```dart
import 'package:injectable/injectable.dart';
import 'package:your_app/core/experiments/experiment_service.dart';

// Default binding until a vendor adapter is selected.
// Once a vendor adapter is added, narrow to @Environment('mock').
@LazySingleton(as: ExperimentService)
class LocalExperimentService implements ExperimentService {
  @factoryMethod
  LocalExperimentService() : this.withOverrides();

  LocalExperimentService.withOverrides({
    Map<String, String>? treatmentOverrides,
    Map<String, bool>? flagOverrides,
  })  : _treatments = {...?treatmentOverrides},
        _flags = {...?flagOverrides};

  final Map<String, String> _treatments;
  final Map<String, bool> _flags;

  @override
  String getTreatment(String experimentKey, {String defaultValue = 'C'}) =>
      _treatments[experimentKey] ?? defaultValue;

  @override
  bool isEnabled(String flagKey, {bool defaultValue = false}) =>
      _flags[flagKey] ?? defaultValue;

  @override
  void logExposure(String experimentKey, String treatment) {
    // No-op in mock mode (or log via Talker in dev).
  }
}
```

> TODO: Add `FirebaseExperimentService` (using `firebase_remote_config`) only after confirming Firebase approval at project creation time, or plug in Statsig / PostHog / GrowthBook / Flagsmith / LaunchDarkly behind the same interface.

## 11. Annotation-Based Provider-Agnostic Metrics (`MetricsPublisher`)

`lib/core/metrics/metric_annotations.dart` (pure Dart, zero reflection):

```dart
enum MetricUnit { count, milliseconds, bytes, percent }

base class TrackMetric {
  const TrackMetric({
    required this.name,
    this.unit = MetricUnit.milliseconds,
    this.measureLatency = true,
    this.countFailures = true,
    this.dimensions = const {},
  });

  final String name;
  final MetricUnit unit;
  final bool measureLatency;
  final bool countFailures;
  final Map<String, String> dimensions;
}

final class Latency extends TrackMetric {
  const Latency(String name, {super.dimensions})
      : super(name: name, countFailures: false);
}

final class FailureCount extends TrackMetric {
  const FailureCount(
    String name, {
    super.dimensions,
  }) : super(
          name: name,
          unit: MetricUnit.count,
          measureLatency: false,
          countFailures: true,
        );
}
```

`lib/core/metrics/metrics_publisher.dart`:

```dart
final class MetricPoint {
  const MetricPoint({
    required this.name,
    required this.value,
    required this.unit,
    this.dimensions = const {},
    this.timestamp,
  });

  final String name;
  final num value;
  final MetricUnit unit;
  final Map<String, String> dimensions;
  final DateTime? timestamp;
}

abstract interface class MetricsPublisher {
  /// Fire-and-forget; implementations must never throw into caller flows.
  void publish(MetricPoint point);

  Future<void> flush();
}
```

`lib/core/metrics/local_metrics_publisher.dart` (assertable in unit/IT tests):

```dart
import 'package:injectable/injectable.dart';
import 'package:your_app/core/metrics/metric_annotations.dart';
import 'package:your_app/core/metrics/metrics_publisher.dart';

// Default binding until CloudWatchProxy / OTel / Datadog adapter is wired.
// Narrow to @Environment('mock') once a real provider adapter is registered.
@LazySingleton(as: MetricsPublisher)
class LocalMetricsPublisher implements MetricsPublisher {
  final List<MetricPoint> recorded = [];

  @override
  void publish(MetricPoint point) => recorded.add(point);

  @override
  Future<void> flush() async {}
}
```

`lib/core/metrics/metrics.dart` (ergonomic facade for user-defined metrics):

```dart
import 'package:your_app/core/metrics/metric_annotations.dart';
import 'package:your_app/core/metrics/metrics_publisher.dart';

abstract final class Metrics {
  static MetricsPublisher? _publisher;

  static void configure(MetricsPublisher publisher) => _publisher = publisher;

  static void push(
    String name,
    num value, {
    MetricUnit unit = MetricUnit.count,
    Map<String, String> dimensions = const {},
  }) {
    _publisher?.publish(
      MetricPoint(
        name: name,
        value: value,
        unit: unit,
        dimensions: dimensions,
      ),
    );
  }

  static Future<void> flush() async => _publisher?.flush();

  static void resetForTest() => _publisher = null;
}
```

> Pair `@Latency` / `@FailureCount` / `@TrackMetric` with a small `source_gen` codegen package (`packages/metrics_generator`) to emit `*WithMetrics` decorators â€” zero runtime reflection (`dart:mirrors`), AOT-safe on iOS/Android/Web. Never embed cloud IAM write keys in client apps; ship AWS/GCP/Azure metrics via a backend ingestion endpoint or OTel collector.

## 12. Decoupled `ThemeExtension` & `ThemeRegistry`

`lib/app/theme/tokens/app_color_tokens.dart`:

```dart
import 'package:flutter/material.dart';

@immutable
final class AppColorTokens extends ThemeExtension<AppColorTokens> {
  const AppColorTokens({
    required this.surfaceElevated,
    required this.textMuted,
    required this.success,
    required this.warning,
    required this.border,
  });

  final Color surfaceElevated;
  final Color textMuted;
  final Color success;
  final Color warning;
  final Color border;

  @override
  AppColorTokens copyWith({
    Color? surfaceElevated,
    Color? textMuted,
    Color? success,
    Color? warning,
    Color? border,
  }) =>
      AppColorTokens(
        surfaceElevated: surfaceElevated ?? this.surfaceElevated,
        textMuted: textMuted ?? this.textMuted,
        success: success ?? this.success,
        warning: warning ?? this.warning,
        border: border ?? this.border,
      );

  @override
  AppColorTokens lerp(ThemeExtension<AppColorTokens>? other, double t) {
    if (other is! AppColorTokens) return this;
    return AppColorTokens(
      surfaceElevated:
          Color.lerp(surfaceElevated, other.surfaceElevated, t) ??
              surfaceElevated,
      textMuted: Color.lerp(textMuted, other.textMuted, t) ?? textMuted,
      success: Color.lerp(success, other.success, t) ?? success,
      warning: Color.lerp(warning, other.warning, t) ?? warning,
      border: Color.lerp(border, other.border, t) ?? border,
    );
  }
}

extension ThemeContextX on BuildContext {
  AppColorTokens get colors =>
      Theme.of(this).extension<AppColorTokens>() ??
      (throw StateError('AppColorTokens missing from ThemeData.extensions'));
  ColorScheme get colorScheme => Theme.of(this).colorScheme;
  TextTheme get textTheme => Theme.of(this).textTheme;
}
```

`lib/app/theme/theme_registry.dart`:

```dart
enum AppThemeId { defaultBrand, ocean, highContrast }

abstract final class ThemeRegistry {
  static ThemeData build(AppThemeId id, Brightness brightness) {
    // Look up private palette + AppColorTokens by (id, brightness),
    // attach ThemeExtensions + centralized component themes, and return ThemeData.
    // Adding a new brand/scheme edits ONLY palettes/ + this file.
    throw UnimplementedError('Wire palettes and ThemeBuilder per project');
  }
}
```

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Animus-VPN (based on Hiddify) is a cross-platform Flutter proxy client built on top of [Sing-box](https://sing-box.sagernet.org/). It supports Android, iOS, Windows, macOS, and Linux. The native proxy engine (`hiddify-core`) is a Go/C library that is either pre-built (downloaded via Makefile) or compiled from a Git submodule. The app communicates with the core via FFI (desktop) and gRPC (streaming stats/state).

## Essential Commands

All platform builds are orchestrated through the Makefile. Run `make` with no arguments to see targets.

### Setup & Code Generation

```sh
# Install Flutter dependencies
make get          # flutter pub get

# Run ALL code generators (required after model/DB/translation changes)
make gen          # build_runner + slang + ffigen

# Translations only
make translate    # slang code gen from assets/translations/

# Download pre-built hiddify-core libraries
make android-libs
make linux-libs
make windows-libs
make macos-libs
```

> **Code generation must run before building.** Generated files live in `lib/gen/` and `*.g.dart` / `*.freezed.dart` files throughout `lib/`.

### Running & Building

```sh
# Development (uses lib/main.dart)
flutter run

# Production (uses lib/main_prod.dart)
flutter run -t lib/main_prod.dart

# Release builds per platform
make android-release   # produces APK + AAB
make linux-release     # produces DEB + AppImage
make windows-release   # produces ZIP + EXE + MSIX
make macos-release     # produces DMG + PKG
make ios-release       # produces IPA

# Linux release inside Docker (avoids local deps)
make linux-docker-release
```

### Testing

```sh
# Full test suite
flutter test

# Single test file
flutter test test/core/utils/ip_utils_test.dart

# Database migration tests
flutter test test/drift/db/
```

> Note: `flutter_test` is commented out in `pubspec.yaml`'s `dev_dependencies`. The tests themselves exist and use Drift's migration testing schema; you may need to uncomment `flutter_test` to run them.

### Linting & Formatting

```sh
flutter analyze          # Dart static analysis (strict lint rules)
dart format lib/ test/   # Format to 120-char page width
```

The project uses `lint/strict.yaml` as the base with `custom_lint` (Riverpod-specific rules). Line width is 120. Generated files (`lib/gen/**`, `**.g.dart`) are excluded from analysis.

### Protobuf Generation

```sh
make protos   # Regenerates Dart + Go + Kotlin protobuf bindings
```

## Architecture

### Entry Points

- `lib/main.dart` — dev entry, calls `bootstrap()` then `runApp()`
- `lib/main_prod.dart` — prod entry (enables Sentry, sets `CHANNEL=prod`)
- `lib/bootstrap.dart` — startup sequence: dirs → prefs → Sentry → logs → DB → active profile → hiddify-core → platform services → `runApp(ProviderScope(...))`

### Layer Structure

```
lib/
├── core/           # Infrastructure (no business logic)
│   ├── db/         # Drift SQLite (ProfileEntries, AppProxyEntries) — schema v5
│   ├── router/     # GoRouter config + adaptive layout shell
│   ├── preferences/# SharedPreferences wrapper (GeneralPreferences)
│   ├── http_client/# Dio instance with retry interceptors
│   ├── theme/      # Material 3 + dynamic color theming
│   ├── localization/# Slang type-safe i18n (10 languages)
│   └── model/      # Core entities (Environment, AppInfo, Region)
│
├── features/       # 22 feature modules (each is self-contained)
│   ├── profile/    # Best-structured example to follow for new features
│   ├── connection/ # VPN connect/disconnect state
│   ├── home/       # Main screen
│   ├── proxy/      # Node selection & latency testing
│   ├── stats/      # Real-time traffic counters via gRPC stream
│   ├── route_rules/# DNS, domain, IP, per-app routing rules
│   ├── settings/   # User preferences UI
│   ├── system_tray/# Desktop tray (window_manager + tray_manager)
│   ├── deep_link/  # Custom URL scheme (hiddify://)
│   └── per_app_proxy/ # Android per-app routing
│
├── hiddifycore/    # Native library integration
│   ├── hiddify_core_service.dart  # FFI wrapper (desktop)
│   └── lib/gen/    # Auto-generated FFI bindings from desktop.h (ffigen)
│
├── singbox/model/  # Sing-box config enums and option types
└── gen/            # All slang-generated i18n code (do not edit manually)
```

### State Management Pattern

Uses Riverpod 2 with code generation (`@riverpod` annotation). The standard pattern per feature:

- `*_provider.dart` — Riverpod providers/notifiers (annotated with `@riverpod`)
- `*_notifier.dart` — `AsyncNotifier` or `Notifier` subclasses for complex state
- `*_state.dart` — `@freezed` state models
- `*_repository.dart` — data access (DB or gRPC calls)
- `view/` — Flutter widgets (consume providers via `ConsumerWidget` / `HookConsumerWidget`)

### Native Core Communication

- **FFI (desktop)**: `lib/hiddifycore/` wraps the `.so`/`.dll`/`.dylib` via `dart:ffi`. Bindings auto-generated by `ffigen` from `desktop.h`. Call `make gen` to regenerate.
- **gRPC**: Bidirectional streams for real-time data (traffic stats, connection events). Proto definitions live alongside the core submodule; regenerate with `make protos`.

### Database

Drift ORM, SQLite, schema version 5. Migrations defined in `lib/core/db/`. Tables:
- `ProfileEntries` — proxy profiles (URL, last update, active flag)
- `AppProxyEntries` — per-app proxy assignments

When adding a new table or column, increment the schema version and add a migration step.

### Routing

GoRouter with an adaptive shell (`AdaptiveLayout`): mobile uses bottom navigation, tablet/desktop uses a sidebar. Route definitions are in `lib/core/router/`. Deep links (`hiddify://`) map directly to named routes.

## Key Conventions

- **Model generation**: Use `@freezed` for immutable state/DTOs, `@JsonSerializable` for JSON, `@riverpod` for providers. Run `make gen` after any annotation change.
- **Translations**: Add keys to all locale files under `assets/translations/` then run `make translate`. Access via `context.t.featureName.keyName` (type-safe).
- **Platform guards**: Feature availability (tray, auto-start, window management) is gated by `Platform.isDesktop` / `Platform.isAndroid` helpers from `lib/core/model/environment.dart`.
- **Build channels**: `CHANNEL` env var (`prod`/`dev`) controls Sentry reporting and update-check behavior. Set in Makefile release targets.
- **Pre-built core libs**: hiddify-core binaries are downloaded (not compiled) by `make {platform}-libs`. The submodule at `hiddify-core/` is for building from source only (`make build-{platform}-libs`).

## CI/CD

`.github/workflows/build.yml` runs on every PR/push: `pub get` → `build_runner` → `flutter build apk --debug`. It patches the submodule SSH URLs to HTTPS before checkout. Release builds are triggered separately via `release.yml` / Makefile tags.

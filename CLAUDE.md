# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Animus VPN is a fork of Hiddify — a multi-platform proxy client (Android, iOS, Windows, macOS, Linux) built with Flutter on top of the [sing-box](https://github.com/SagerNet/sing-box) proxy toolchain. The Dart package is still named `hiddify`, so all internal imports use `package:hiddify/...`.

The Go proxy engine lives in the `hiddify-core` git submodule. Prebuilt core binaries are normally downloaded from GitHub releases rather than built from source.

## Common Commands

```sh
make get        # flutter pub get
make gen        # dart run build_runner build --delete-conflicting-outputs (REQUIRED after changing annotated code)
make translate  # dart run slang (regenerate translations)

# Full environment setup per platform (pub get + codegen + translations + download core libs):
make android-prepare | windows-prepare | linux-prepare | macos-prepare | ios-prepare

flutter run                       # run dev build (lib/main.dart)
flutter test                      # run all tests
flutter test test/features/profile/data/profile_parser_test.dart   # run a single test file
flutter analyze                   # lint

# Release packaging (uses fastforge / flutter_distributor):
make android-release | windows-release | linux-release | macos-release | ios-release
```

Building the Go core from source is optional: `make build-<platform>-libs` (requires the `hiddify-core` submodule checked out).

## Code Generation (critical)

This codebase relies heavily on generated code; it will not compile without running `make gen` first. Generators in use:

- **riverpod_generator** — providers (`@riverpod` annotations)
- **freezed** / **json_serializable** / **dart_mappable** — models
- **drift_dev** — database (`lib/core/db/db.dart`, schema snapshots in `lib/core/db/schemas`)
- **slang** — type-safe translations from `assets/translations/*.i18n.json` into `lib/gen/translations.g.dart` (base locale: `en`)
- **flutter_gen** — asset references in `lib/gen/`
- **ffigen** — FFI bindings to the core (`lib/gen/hiddify_core_generated_bindings.dart` from `hiddify-core/bin/desktop.h`)
- **protoc** — gRPC stubs in `lib/hiddifycore/generated` (regenerate with `make protos`)

Generated files (`*.g.dart`, `lib/gen/**`) are excluded from analysis — never edit them by hand.

## Architecture

### Entry points and bootstrap
- `lib/main.dart` (dev) and `lib/main_prod.dart` (prod) both call `lazyBootstrap` in `lib/bootstrap.dart`, which sequentially initializes services through a Riverpod `ProviderContainer` (directories → preferences → window/tray on desktop → profile repository → translations → hiddify-core service) before `runApp`. The environment is injected via `environmentProvider` override.

### State management
Riverpod (`hooks_riverpod` + generated providers) throughout. Functional error handling uses `fpdart` (`TaskEither`-based repositories). Logging via `loggy` (`Logger.*` namespaces).

### Layered feature structure
- `lib/core/` — infrastructure: `db` (drift), `preferences`, `router` (go_router + deep linking), `theme`, `localization`, `logger`, `notification`, `model`, shared `widget`s.
- `lib/features/<feature>/` — each feature follows the same layering: `data/` (repository + data source + mappers), `notifier/` (Riverpod notifiers), `model/`, `widget/` (UI). Key features: `profile` (subscription management), `connection`, `proxy`, `home`, `settings`, `per_app_proxy`, `system_tray`, `window`, `log`, `stats`.
- `lib/singbox/model/` — sing-box configuration option models.
- `lib/utils/` — shared helpers (e.g. `PlatformUtils`).

### Core (Go engine) integration — `lib/hiddifycore/`
`HiddifyCoreService` talks to the Go core. The transport differs by platform via `core_interface/`:
- **Desktop**: loads the shared library via FFI and communicates over gRPC (`core_interface_desktop.dart`, mTLS channel creds).
- **Mobile**: platform channels to native wrappers in `android/` (Kotlin) and `ios/` (Swift) (`core_interface_mobile.dart`).

### Database migrations
Drift schema versions are snapshotted in `lib/core/db/schemas` and verified by `test/drift/migration_test.dart` (generated test schemas in `test/drift/db/generated`). When changing tables, bump the schema version and add a migration + schema snapshot.

## Conventions

- Lint: `package:lint/strict.yaml` plus `custom_lint` (riverpod `provider_parameters` rule); line width is 120 (`analysis_options.yaml`).
- The Flutter version in `pubspec.yaml` (`environment.flutter`) is strictly pinned — it is parsed by the Makefile and Dockerfile; do not remove it.
- Translations: edit only the JSON files in `assets/translations/`, then run `make translate`. English is the fallback locale.
- Prod builds use `lib/main_prod.dart` and the prod core release channel (`CHANNEL=prod` in the Makefile).

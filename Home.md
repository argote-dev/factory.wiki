# Factory Wiki

Factory provides explicit, scoped dependency injection for Dart and Flutter. Flutter apps can expose selected dependencies through Provider and keep using `context.read`, `context.watch`, `context.select`, and `Consumer`. Module generation is optional.

## Choose your path

| Goal | Start here |
| --- | --- |
| Add Factory to a Flutter app | [[Getting started]] |
| Use Factory without Flutter | [[Dart core]] |
| Understand scopes, ownership, and observation | [[Concepts and lifecycle]] |
| Integrate existing Provider values and nested flows | [[Flutter and Provider]] |
| Generate module lists from annotations | [[Code generation]] |
| Diagnose an error or check supported SDKs | [[Troubleshooting and support]] |
| Work on Factory itself | [[Contributing]] |

Factory has three packages: [`factory_core`](https://github.com/argote-dev/factory/tree/main/packages/factory_core) is the standalone Dart runtime, [`factory_provider`](https://github.com/argote-dev/factory) is the Flutter adapter, and [`factory_generator`](https://github.com/argote-dev/factory/tree/main/packages/factory_generator) is the optional builder. The [public API guide](https://github.com/argote-dev/factory/blob/main/docs/api-guide.md) is the detailed reference; the [README](https://github.com/argote-dev/factory#readme) has a complete runnable counter example.

## Requirements

- Dart runtime: Dart 3.3 or later.
- Flutter runtime: Flutter 3.19 or later and Provider 6.1.5+1 or later.
- Optional generation: Dart 3.11 or later.

See the [support matrix](https://github.com/argote-dev/factory/blob/main/docs/support.md) for dependency combinations and verified platforms.


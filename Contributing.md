# Contributing

Factory is a small monorepo: the root is `factory_provider`, `packages/factory_core` is the Dart runtime, `packages/factory_generator` is the optional builder, and `example` runs shared business code through three composition styles.

## Local setup

```sh
flutter pub get
(cd packages/factory_core && dart pub get)
(cd packages/factory_generator && dart pub get)
(cd example && flutter pub get)
```

Run tests and analysis for the packages you change. Before a pull request, follow the complete [validation checklist](https://github.com/argote-dev/factory/blob/main/CONTRIBUTING.md), including generated-output drift and external consumer checks. Write repository contributions in English and include tests for behavior changes.

## Project policies

- [Compatibility policy](https://github.com/argote-dev/factory/blob/main/docs/compatibility-policy.md) and [public API inventory](https://github.com/argote-dev/factory/blob/main/docs/api-guide.md) define the 1.x contract.
- [Migration from 0.3 to 1.0](https://github.com/argote-dev/factory/blob/main/docs/migration-0.3-to-1.0.md) explains coordinated package updates.
- [Release guide](https://github.com/argote-dev/factory/blob/main/docs/publishing.md) describes validation and publication order for maintainers.
- [Dependency canary](https://github.com/argote-dev/factory/blob/main/docs/dependency-canary.md) checks published packages against newer allowed dependencies; it is informational.

Use the [contribution guide](https://github.com/argote-dev/factory/blob/main/CONTRIBUTING.md) as the source of truth for development rules.


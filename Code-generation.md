# Code generation

The optional `factory_generator` collects annotated declarations into `FactoryModule` lists. It does not create your business classes or infer their constructors. Start with manual composition, then add generation when module lists become repetitive.

## Setup

Add `factory_generator: ^1.0.0` and `build_runner: ^2.15.1` as development dependencies. Generation requires Dart 3.11 or later. Use `factory_core` for Dart or `factory_provider` for Flutter as a runtime dependency.

```dart
@Register(module: 'app', expose: true)
final greeting = Factory<String>((_) => 'Hello, Ada!');
```

Create a top-level registry function in another `lib/` file:

```dart
@FactoryRegistry(
  include: ['lib/composition/**.dart'],
  runtime: FactoryRuntime.flutter,
)
void configureFactories() {}
```

Import the selected runtime facade in both files. For standalone Dart, select `FactoryRuntime.dart`. Run `dart run build_runner build`, then import the generated `registry.factory.dart` and install `appModule` in a `FactoryScope` or `FactoryContainer`.

Registrations must be public top-level `final Factory<T>` values. A registry scans only globs in its package's `lib/` directory. Do not edit generated files by hand; rerun the builder after registration changes. The [generator guide](https://github.com/argote-dev/factory/blob/main/packages/factory_generator/README.md) includes complete file layouts and validation rules.


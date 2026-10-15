# Getting started with Flutter

Use `factory_provider` when a Flutter application already uses Provider. Factory creates and owns dependencies; your widgets keep their usual Provider APIs.

## 1. Install

Add `factory_provider: ^1.0.0` and `provider: ^6.1.5+1` to your app's dependencies, then run `flutter pub get`. Keep Provider as a direct dependency when your widgets import it. Manual composition needs no generator.

## 2. Declare and install

```dart
final counter = Factory<Counter>(
  (_) => Counter(),
  dispose: (value) => value.dispose(),
);

final appModule = FactoryModule(
  factories: [counter],
  expose: [counter],
);

runApp(
  FactoryScope(
    modules: [appModule],
    child: const MaterialApp(home: CounterPage()),
  ),
);
```

`Counter` can be a `ChangeNotifier`; add `import 'package:factory_provider/factory_provider.dart';` and the Flutter imports in your app. Keep declarations and modules stable outside widget `build` methods. If you also import `package:flutter/foundation.dart`, hide Flutter's `Factory` class on that import.

## 3. Consume

Inside a descendant widget, call `context.watch<Counter>()` to rebuild on notification and `context.read<Counter>()` in callbacks. Only entries in `expose` become Provider values. Other installed factories remain available to construction callbacks through `FactoryRef`.

Start with the [complete counter example](https://github.com/argote-dev/factory#connect--manual-usage). Run the [profile example](https://github.com/argote-dev/factory/blob/main/example/README.md) to compare manual Factory, generated Factory, and Provider-only composition using the same widgets and domain classes.

Next: [[Concepts and lifecycle]] · [[Flutter and Provider]]


# Dart core

Use `factory_core` when no Flutter widget tree is involved. Add `factory_core: ^1.0.0` to your Dart package and run `dart pub get`.

```dart
import 'package:factory_core/factory_core.dart';

final message = Factory<String>((_) => 'Hello, Ada!');
final appModule = FactoryModule(factories: [message]);

Future<void> main() async {
  final container = FactoryContainer(modules: [appModule]);
  try {
    print(container.read(message));
  } finally {
    await container.close();
  }
}
```

`FactoryContainer` can have a parent, local declarations, and overrides. A declaration is resolved in its owning container. Supply external resources through `overrideWithValue` and close them in the application after the container's dependents. For a full startup and shutdown recipe, use [async startup](https://github.com/argote-dev/factory/blob/main/docs/async-startup.md).

`ref.select` requires a `FactoryObserver` adapter outside Flutter. The [core package guide](https://github.com/argote-dev/factory/blob/main/packages/factory_core/README.md) and [public API guide](https://github.com/argote-dev/factory/blob/main/docs/api-guide.md) cover its contract.


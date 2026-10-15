# Flutter and Provider

Install `FactoryScope` above the widgets that need its exposed declarations. Those widgets continue to use Provider directly. `FactoryScope` retains disposal ownership of values it constructs, including exposed `ChangeNotifier` values, so register their `dispose` callbacks on the declarations.

## Adopt an existing value

Declare an external factory, install it in a module, and borrow the Provider-owned value:

```dart
final session = Factory<Session>.external();

FactoryScope(
  modules: [appModule],
  overrides: [session.overrideWithValue(context.watch<Session>())],
  child: const MyApp(),
);
```

The caller still owns `Session`. Updating `overrides` can replace it without changing the installed module. Keep the module and `local` declaration lists stable after mounting.

## Give a child flow local dependencies

Child scopes inherit parent instances. Install a declaration locally to build it against a child override:

```dart
FactoryScope(
  modules: [profileModule],
  overrides: [session.overrideWithValue(previewSession)],
  local: [userRepository],
  child: const ProfilePage(),
);
```

Expose a child declaration through its local module if widgets must read it. The [runnable profile flow](https://github.com/argote-dev/factory/blob/main/example/README.md) demonstrates parent reuse and child cleanup. For an opt-in notifier that resolves dependencies after construction, see [`FactoryChangeNotifier` in the README](https://github.com/argote-dev/factory#optional-dependency-access-inside-notifiers).

Next: [[Concepts and lifecycle]] · [[Troubleshooting and support]]


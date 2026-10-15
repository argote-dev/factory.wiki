# Troubleshooting and support

Start with the failing boundary: installation, resolution, observation, generation, or shutdown. Error text is diagnostic; the [public API guide](https://github.com/argote-dev/factory/blob/main/docs/api-guide.md) defines the supported behavior.

| Symptom | Check |
| --- | --- |
| A factory is not installed | Put its declaration in a module or `local` list in the scope that should own it. A child otherwise resolves the parent's declaration in the parent scope. |
| An external factory needs an override | Supply `overrideWithValue` for a borrowed instance or `overrideWith` for a replacement constructor in its owning scope. |
| `context.watch<T>()` cannot find a value | Add that declaration to the module's `expose` list and place `FactoryScope` above the widget. Only one declaration per type can be exposed in a scope. |
| A dependency cycle is reported | Follow the reported construction path and break the cycle in the declarations. Retained resolvers also reject cycles. |
| `watch` or `select` does not update as intended | Set `onChange` to `recreate` or `update`; provide `update` for the latter. `select` needs an observer adapter and a changing selected result. |
| Generation fails | Check Dart 3.11+, the registry runtime, package-local `lib/` globs, public `final Factory<T>` registrations, and duplicate exposed types. |
| Cleanup fails | Await `close()` or handle `FactoryScope.onError`; inspect `FactoryCleanupException.errors`. A failed eager opening supplies `FactoryInitializationException.cleanup`. |

The [support matrix](https://github.com/argote-dev/factory/blob/main/docs/support.md) lists SDK minimums, validation scope, and a known Flutter 3.41 generator resolution conflict. Use the [issue tracker](https://github.com/argote-dev/factory/issues) for reproducible bugs and the [security policy](https://github.com/argote-dev/factory/blob/main/SECURITY.md) for private vulnerability reports.


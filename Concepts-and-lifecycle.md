# Concepts and lifecycle

The central rule is simple: a `Factory<T>` declares construction, a `FactoryModule` installs declarations, and the owning scope manages the values it creates.

## Composition

| Piece | Responsibility |
| --- | --- |
| `Factory<T>` | Construct a typed value; choose creation timing, reuse, observation policy, and optional cleanup. |
| `FactoryModule` | Group declarations in `factories`; list widget-visible declarations in `expose`. |
| `FactoryContainer` | Resolve declarations and explicitly close a Dart scope. |
| `FactoryScope` | Own a container for a Flutter subtree and bridge exposed values to Provider. |
| `FactoryRef` | Read or observe dependencies during construction and updates. |

Declarations resolve lazily by default. `Lifetime.scoped` reuses one value in its owning scope; `Lifetime.unique` constructs one on every container resolution. `lazy: false` resolves when the scope opens. Creation is synchronous: [prepare asynchronous resources first](https://github.com/argote-dev/factory/blob/main/docs/async-startup.md) and pass ready values in as overrides.

## Dependencies and observation

| Access | Observes replacement? | Observes selected state? |
| --- | --- | --- |
| `ref.read(factory)` | No | No |
| `ref.watch(factory)` | Yes | No |
| `ref.select(factory, selector)` | Yes | Yes, when the selected result changes |

For `watch` or `select`, declare `onChange: ChangePolicy.recreate` to construct a replacement, or `ChangePolicy.update` with an `update` callback to mutate the current value. An update callback must re-declare its observations. State selection needs an observer adapter; the Flutter runtime supplies one for `Listenable`.

## Ownership and closure

- Values supplied with `overrideWithValue` are borrowed; their caller closes them.
- Values created by Factory use the declaration's `dispose` callback. `overrideWith` can supply its own cleanup callback.
- Closing a container closes child scopes first, then releases dependents before dependencies. Await `container.close()` in Dart code.
- Flutter starts closure when `FactoryScope` unmounts; use `onClose` to receive its future and `onError` to handle cleanup failure.

Previously returned owned values may remain alive until scope closure after a replacement. A failed eager construction exposes an awaitable cleanup future in `FactoryInitializationException`; cleanup failures are aggregated in `FactoryCleanupException`.

For precise API rules and tests, read the [public API guide](https://github.com/argote-dev/factory/blob/main/docs/api-guide.md).


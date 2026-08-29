#### `default`
The default features are always enabled unless specifically disabled. The `default` feature enables the feature `safe_api + zeroize`.

Example:
```toml
[dependencies.orion]
version = "*" # Replace * with the most recent version
```


#### `safe_api`

This feature enables the optional dependencies on `getrandom` and `ct-codecs`. `getrandom` is the dependency that allows for secure generation of keys, nonces, and other types that require cryptographically strong randomness. `ct-codecs` is used for the high-level API only, whereas `getrandom` also enables hazardous-level functionality.

All functionality that is enabled through the two aforementioned dependencies must be enabled through `safe_api`. In other words, you cannot only specify the `getrandom` feature (a different feature for each dependency is automatically generated) to make the `T::generate()` available for newtypes.

The `safe_api` feature requires access to `std`.

Example: Same as `default`.

#### `serde`
This enables (de)serialization of select types by enabling the optional `serde` dependency. The dependency itself uses Rust `alloc` module, because it requires heap-allocations.

The `serde` feature is expected to be enabled with __either__ Orion's `alloc` or `safe_api`/`default` features.

Example:
```toml
[dependencies.orion]
version = "*" # Replace * with the most recent version
features = ["serde"] 
```

```toml
[dependencies.orion]
version = "*" # Replace * with the most recent version
default-features = false
features = ["alloc", "serde"] 
```

#### `alloc`
The `alloc` feature is defined for APIs that require heap-allocations but without the use of `std`. The feature enables the use of Argon2i in `hazardous`, where the user has access to a heap-allocator but not `std`.

It is assumed that if `alloc` is enabled, `safe_api` is not.

Example:
```toml
[dependencies.orion]
version = "*" # Replace * with the most recent version
default-features = false
features = ["alloc"] 
```

#### `no_std`
Orion is defined as `no_std` as long as `safe_api` is not enabled. When no additional features have been enabled and the default is disabled (as shown in the example below), Orion performs __no heap allocations__.

Example: 

```toml
[dependencies.orion]
version = "*" # Replace * with the most recent version
default-features = false
```

#### `zeroize`
This features is enabled as part of `default` and is what determines whether or not sensitive key material should be zeroed from memory when it goes out of scope.

#### `experimental`
These APIs may contain breaking changes in any non SemVer-breaking crate releases.

#### `ct-test`
This is intended as a testing-only feature, which exposes internal APIs that are tested with `orion-dudect`.
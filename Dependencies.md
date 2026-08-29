This section explains what libraries Orion depends on and what they are used for. To see how much unsafe code is in these dependencies, check the [Security section of the wiki](https://github.com/orion-rs/orion/wiki/Security).

#### [subtle](https://github.com/dalek-cryptography/subtle)
subtle is used for constant-time comparisons.

#### [getrandom](https://github.com/rust-random/getrandom)
getrandom is used to provide a CSPRNG through randomness provided by the [operating system](https://docs.rs/getrandom/).

#### [zeroize](https://github.com/iqlusioninc/crates/tree/master/zeroize)
zeroize is used to wipe sensitive memory. Requires the `zeroize` feature enabled.

#### [ct-codecs](https://github.com/jedisct1/rust-ct-codecs)
ct-codecs is used to encode password hashes when hashing with Argon2id, Argon2i and scrypt. 

#### [serde](https://github.com/serde-rs/serde)
Requires the `serde` feature. If enabled, it implements `serde::{Serialize, Deserialize}` for relevant types. This creates a dependency on `serde` *without* its derive feature enabled, and *with* its `alloc` feature enabled.

#### [fiat-crypto](https://github.com/mit-plv/fiat-crypto)
This provides formally-verified arithmetic for Curve25519 and Poly1305 implementations, proven with Coq.
This section explains what libraries orion depends on and what they are used for. To see how much unsafe code is in these dependencies, check the [Security section of the wiki](https://github.com/brycx/orion/wiki/Security).

#### [subtle](https://github.com/dalek-cryptography/subtle)
subtle is used for constant-time comparisons. subtle is also used in [curve25519-dalek](https://github.com/dalek-cryptography/curve25519-dalek) which has been [independently audited](https://github.com/dalek-cryptography/x25519-dalek#warnings).

#### [byteorder](https://github.com/BurntSushi/byteorder)
byteorder is used for endianness conversion. byteorder is also used in [curve25519-dalek](https://github.com/dalek-cryptography/curve25519-dalek) which has been [independently audited](https://github.com/dalek-cryptography/x25519-dalek#warnings).

#### [rand](https://github.com/rust-random/rand)
rand is used to provide a CSPRNG through randomness provided by the [operating system](https://docs.rs/rand/0.5.5/rand/rngs/struct.OsRng.html).

#### [clear_on_drop](https://github.com/cesarb/clear_on_drop)
clear_on_drop is used to wipe sensitive memory. clear_on_drop is also used in [curve25519-dalek](https://github.com/dalek-cryptography/curve25519-dalek) which has been [independently audited](https://github.com/dalek-cryptography/x25519-dalek#warnings).

#### [sha2](https://github.com/RustCrypto/hashes)
sha2 provides a SHA512 implementation.

#### [tiny-keccak](https://github.com/debris/tiny-keccak)
tiny-keccak provides a Keccak permutation.

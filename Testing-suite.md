#### Continuous Integration (CI):
The entire test suite is run with [Travis CI](https://travis-ci.org/brycx/orion) using latest stable and nightly Rust. On nightly Rust (with the `nightly` feature both enabled and not), all tests (except for doctests) are run with AddressSanitizer(with ODR violation detection disabled) and LeakSanitizer.

For LeakSanitizer to be more effective, the `opt-level` for tests are set to `1` in `Cargo.toml` via. `[profile.dev]`. MemorySanitizer and ThreadSanitizer are not included when testing. [See rust-san](https://github.com/japaric/rust-san) for more information.

orion is also tested with targets:
- `thumbv7em-none-eabihf` (to ensure building as `no_std` works)
- `i686-unknown-linux-gnu` (32-bit)
- `x86_64-apple-darwin` (OSX)
- `mips64-unknown-linux-gnuabi64` (Big-endian)
- `i686-pc-windows-msvc` (Windows, Visual Studio 2017)
- `x86_64-pc-windows-msvc` (Windows, Visual Studio 2017)
- `wasm32-unknown-unknown` (WebAssembly)

On stable Rust, [cargo-audit](https://github.com/RustSec/cargo-audit) is used to check for dependencies with reported vulnerabilities.

Automated code coverage is provided by [tarpaulin](https://github.com/xd009642/tarpaulin) and [Codecov](https://codecov.io/gh/brycx/orion).

#### Official test vectors:
- **HMAC**: [RFC 4231](https://tools.ietf.org/html/rfc4231). NIST CAVP test vectors. [Wycheproof](https://github.com/google/wycheproof) test vectors.
- **ChaCha20**: [RFC 8439](https://tools.ietf.org/html/rfc8439).
- **Poly1305**: [RFC 8439](https://tools.ietf.org/html/rfc8439).
- **ChaCha20Poly1305**: [RFC 8439](https://tools.ietf.org/html/rfc8439).
- **BLAKE2b**: [KAT](https://github.com/BLAKE2/BLAKE2/tree/master/testvectors) test vectors. [OpenSSL](https://github.com/openssl/openssl/blob/2d0b44126763f989a4cbffbffe9d0c7518158bb7/test/evptests.txt) test vectors.
- **SHA512**: NIST CAVP test vectors.

#### Custom test vectors:
- **PBKDF2**: These test vectors have been generated with the
[cryptography.io](https://cryptography.io/en/latest/) Python package. More information [here](https://github.com/brycx/Test-Vector-Generation).
- **HKDF**: Test vectors from [here](https://www.kullo.net/blog/hkdf-sha-512-test-vectors/). Other test vectors from [here](https://github.com/brycx/Test-Vector-Generation). [Wycheproof](https://github.com/google/wycheproof) test vectors.


#### Other test vectors:
- **Poly1305**: [Monocypher](https://github.com/LoupVaillant/Monocypher/blob/master/tests/vectors/poly1305) test vectors. [BoringSSL](https://boringssl.googlesource.com/boringssl/+/master/crypto/poly1305/poly1305_tests.txt) test vectors.
- **ChaCha20**: [BoringSSL](https://boringssl.googlesource.com/boringssl/+/master/crypto/chacha/chacha_test.cc) test vectors.
- **ChaCha20Poly1305**: [BoringSSL](https://boringssl.googlesource.com/boringssl/+/master/crypto/cipher_extra/test/chacha20_poly1305_tests.txt) test vectors. [Wycheproof](https://github.com/google/wycheproof) test vectors.
- **HChaCha20**: [Monocypher](https://github.com/LoupVaillant/Monocypher/tree/master/tests/gen) generated test vectors.
- **XChaCha20**: [draft RFC](https://github.com/bikeshedders/xchacha-rfc/blob/master/) test vectors.
- **XChaCha20Poly1305**: [sodiumoxide](https://github.com/sodiumoxide/sodiumoxide/blob/master/src/crypto/aead/xchacha20poly1305_ietf.rs) test vectors. [BoringSSL](https://boringssl.googlesource.com/boringssl/+/master/crypto/cipher_extra/test/xchacha20_poly1305_tests.txt) test vectors. [Wycheproof](https://github.com/google/wycheproof) test vectors.
- **Argon2i**: [Monocypher](https://github.com/LoupVaillant/Monocypher/tree/master/tests/gen) generated test vectors. [PyNaCl](https://github.com/pyca/pynacl) test vectors. [Reference implementation](https://github.com/P-H-C/phc-winner-argon2/) generated test vectors.

#### Fuzzing
orion is fuzzed using [honggfuzz-rs](https://github.com/rust-fuzz/honggfuzz-rs) in [orion-fuzz](https://github.com/brycx/orion-fuzz). 

Fuzzing is done both to detect unwanted behavior but also verify results. Below is a list of other libraries that are used to cross-check the results that orion produces:

- **HMAC**: [ring](https://github.com/briansmith/ring).
- **HKDF**: [ring](https://github.com/briansmith/ring).
- **PBKDF2**: [ring](https://github.com/briansmith/ring).
- **Poly1305**: [sodiumoxide](https://github.com/sodiumoxide/sodiumoxide) (binding to libsodium).
- **ChaCha20**: [chacha](https://github.com/PeterReid/chacha).
- **ChaCha20Poly1305**: [sodiumoxide](https://github.com/sodiumoxide/sodiumoxide) (binding to libsodium).
- **HChaCha20**: None currently.
- **XChaCha20**: [chacha](https://github.com/PeterReid/chacha).
- **XChaCha20Poly1305**: [sodiumoxide](https://github.com/sodiumoxide/sodiumoxide) (binding to libsodium).
- **BLAKE2b**: [blake2-rfc](https://github.com/cesarb/blake2-rfc).
- **SHA512**: [ring](https://github.com/briansmith/ring).
- **Argon2i**: [rust-argon2](https://github.com/sru-systems/rust-argon2).

#### Testing for timing-based side-channel vulnerabilities
orion is tested in CI, to ensure that relevant parts execute in constant-time. These tests use [dudect](https://eprint.iacr.org/2016/1123.pdf) and can be found in [orion-dudect](https://github.com/brycx/orion-dudect). orion is also tested for constant-time execution with WASM at [orion-sidefuzz](https://github.com/brycx/orion-sidefuzz).
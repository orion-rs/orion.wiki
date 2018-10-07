This section explains how orion is being tested.

#### Official test vectors
- RFC 4231 test vectors for HMAC
- NIST CAVP HMACVS test vectors (Only test cases where the MAC length matches the digest size)
- KeccakCodePackage test vectors for cSHAKE
- RFC 8439 test vectors for ChaCha20, Poly1305 and ChaCha20Poly1305.

#### Custom test vectors
- Custom test vectors for PBKDF2. These test vectors have been generated with the
[cryptography.io](https://cryptography.io/en/latest/) Python package. More information [here](https://github.com/brycx/Test-Vector-Generation).
- Test vectors from [here](https://www.kullo.net/blog/hkdf-sha-512-test-vectors/) for HKDF.
- Custom test vectors for HKDF. These test vectors have been generated with the
[cryptography.io](https://cryptography.io/en/latest/) Python package. More information [here](https://github.com/brycx/Test-Vector-Generation).

#### Other test vectors
- OpenSSL test vectors for Poly1305 that [*ring* uses](https://github.com/briansmith/ring/blob/master/src/poly1305_test.txt).
- BoringSSL test vectors for ChaCha20 and ChaCha20Poly1305.
- Monocypher [test vectors](https://github.com/LoupVaillant/Monocypher/blob/master/tests/vectors/poly1305) for Poly1305.
- Wycheproof test vectors for ChaCha20Poly1305.

#### Fuzzing
orion is fuzzed using libFuzzer through cargo-fuzz. Fuzzing is done both to detect
unwanted behavior but also verify the results. Right now, orion is fuzzed along with
[*ring*](https://github.com/briansmith/ring) (amongst others) to see if the results that orion produces
match those that *ring* does.

This section explains how orion is being tested.

#### Official test vectors
- RFC 4231 test vectors for HMAC
- NIST CAVP HMACVS test vectors (Only test cases where the MAC length matches the digest size)
- KeccakCodePackage test vectors for cSHAKE
- RFC 8439 test vectors for ChaCha20
- BoringSSL test vectors for ChaCha20

#### Custom test vectors
- Custom test vectors for PBKDF2. These test vectors have been generated with the
[cryptography.io](https://cryptography.io/en/latest/) Python package. More information [here](https://github.com/brycx/Test-Vector-Generation).
- Test vectors from [here](https://www.kullo.net/blog/hkdf-sha-512-test-vectors/) for HKDF.
- Custom test vectors for HKDF. These test vectors have been generated with the
[cryptography.io](https://cryptography.io/en/latest/) Python package. More information [here](https://github.com/brycx/Test-Vector-Generation).

#### Fuzzing
orion is fuzzed using libFuzzer through cargo-fuzz. Fuzzing is done both to detect
unwanted behavior but also verify the results. Right now, orion is fuzzed along with
[*ring*](https://github.com/briansmith/ring) (amongst others) to see if the results that orion produces
match those that *ring* does.

The following benchmarks provide an overview of the performance that can be expected from Orion. If performance is of great
importance, users are encouraged to benchmark Orion on their own systems.

The following benchmarks were run with: 
- Rust version: `rustc 1.98.0 (88d9e12ae 2026-08-18)`
- Command: `cargo bench`
- Orion version: `0.18.0`


##### Intel(R) Core(TM) i7-4790K CPU @ 4.00GHz
| Algorithm                                             | Input (KiB)    | Time (ms) | Throughput (MiB/s) |
| ----------------------------------------------------- | :-------------:| :--------:| ------------------:|
| Poly1305                                              | 128            | N/A       | 1329.766           |
| HMAC-SHA512                                           | 128            | N/A       | 437.09             |
| ChaCha20Poly1305                                      | 128            | N/A       | 275.66             |
| XChaCha20Poly1305                                     | 128            | N/A       | 275.19             |
| SHA512                                                | 128            | N/A       | 438.23             |
| BLAKE2b                                               | 128            | N/A       | 916.73             |
| ChaCha20                                              | 128            | N/A       | 341.84             |
| XChaCha20                                             | 128            | N/A       | 341.32             |
| HKDF-HMAC-SHA512 (512 bytes output)                   | N/A            | 0.0080766 | 60.456             |
| PBKDF2-HMAC-SHA512 (10000 iter., 64 bytes output)     | N/A            | 7.1347    | N/A                |
| Argon2i (3 iter., 32 bytes output, 128 KiB memory)    | N/A            | 0.21043   | 0.5800977          |
| X25519 (time pr. key exchange)                        | N/A            | 0.052499  | N/A                |

##### Raspberry Pi 5 Model B 4GB (`Linux raspberrypi 6.18.39+rpt-rpi-2712`)

| Algorithm                                             | Input (KiB)    | Time (ms) | Throughput (MiB/s) |
| ----------------------------------------------------- | :-------------:| :--------:| ------------------:|
| Poly1305                                              | 128            | N/A       | 624.61             |
| HMAC-SHA256                                           | 128            | N/A       | 155.58             |
| HMAC-SHA512                                           | 128            | N/A       | 247.49             |
| ChaCha20Poly1305                                      | 128            | N/A       | 200.88             |
| XChaCha20Poly1305                                     | 128            | N/A       | 200.49             |
| SHA256                                                | 128            | N/A       | 155.70             |
| SHA384                                                | 128            | N/A       | 248.77             |
| SHA512                                                | 128            | N/A       | 248.31             |
| BLAKE2b                                               | 128            | N/A       | 504.18             |
| BLAKE3                                                | 128            | N/A       | 326.46             |
| ChaCha20                                              | 128            | N/A       | 304.52             |
| XChaCha20                                             | 128            | N/A       | 304.08             |
| Argon2i (3 iter., 32 bytes output, 128 KiB memory)    | N/A            | 0.52571   | N/A                |
| HKDF-HMAC-SHA256 (256 bytes output)                   | N/A            | 0.018126  | 26.938             |
| HKDF-HMAC-SHA512 (512 bytes output)                   | N/A            | 0.014909  | 32.752             |
| PBKDF2-HMAC-SHA256 (10000 iter., 64 bytes output)     | N/A            | 18.227    | N/A                |
| PBKDF2-HMAC-SHA512 (10000 iter., 64 bytes output)     | N/A            | 13.207    | N/A                |
| X25519 (time pr. key exchange)                        | N/A            | 0.21683   | N/A                |
| ML-KEM-512 (Encap+Decap roundtrip)                    | N/A            | 0.17724   | N/A                |
| ML-KEM-768 (Encap+Decap roundtrip)                    | N/A            | 0.26502   | N/A                |
| ML-KEM-1024 (Encap+Decap roundtrip)                   | N/A            | 0.3751    | N/A                |
| ML-DSA-44 (KeyGen)                                    | N/A            | 0.2279    | N/A                |
| ML-DSA-65 (KeyGen)                                    | N/A            | 0.37221   | N/A                |
| ML-DSA-87 (KeyGen)                                    | N/A            | 0.59852   | N/A                |
| ML-DSA-44 (Sign)                                      | N/A            | 0.93318   | N/A                |
| ML-DSA-65 (Sign)                                      | N/A            | 1.5400    | N/A                |
| ML-DSA-87 (Sign)                                      | N/A            | 1.7844    | N/A                |
| ML-DSA-44 (Verify)                                    | N/A            | 0.15438   | N/A                |
| ML-DSA-65 (Verify)                                    | N/A            | 0.21971   | N/A                |
| ML-DSA-87 (Verify)                                    | N/A            | 0.30934   | N/A                |
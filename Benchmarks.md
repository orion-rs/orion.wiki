The following benchmarks provide an overview of the performance that can be expected from Orion. If performance is of great
importance, users are encouraged to benchmark Orion on their own systems.

The following benchmarks were run with: 
- Rust version: `rustc 1.98.0 (88d9e12ae 2026-08-18)`
- Command: `cargo bench`
- Orion version: `0.18.0`


##### AMD Ryzen AI 5 340 (`Linux 7.0.0-30-generic #30-Ubuntu`)
| Algorithm                                             | Input (KiB)    | Time (ms) | Throughput (MiB/s) |
| ----------------------------------------------------- | :-------------:| :--------:| ------------------:|
| Poly1305                                              | 128            | N/A       | 915.78             |
| HMAC-SHA256                                           | 128            | N/A       | 178.36             |
| HMAC-SHA512                                           | 128            | N/A       | 277.87             |
| ChaCha20Poly1305                                      | 128            | N/A       | 273.52             |
| XChaCha20Poly1305                                     | 128            | N/A       | 273.06             |
| SHA256                                                | 128            | N/A       | 177.97             |
| SHA384                                                | 128            | N/A       | 278.01             |
| SHA512                                                | 128            | N/A       | 277.83             |
| BLAKE2b                                               | 128            | N/A       | 688.93             |
| BLAKE3                                                | 128            | N/A       | 386.98             |
| ChaCha20                                              | 128            | N/A       | 407.86             |
| XChaCha20                                             | 128            | N/A       | 408.12             |
| Argon2i (3 iter., 32 bytes output, 128 KiB memory)    | N/A            | 0.38256   | N/A                |
| HKDF-HMAC-SHA256 (256 bytes output)                   | N/A            | 0.016109  | 30.311             |
| HKDF-HMAC-SHA512 (512 bytes output)                   | N/A            | 0.01214   | 40.220             |
| PBKDF2-HMAC-SHA256 (10000 iter., 64 bytes output)     | N/A            | 16.475    | N/A                |
| PBKDF2-HMAC-SHA512 (10000 iter., 64 bytes output)     | N/A            | 10.826    | N/A                |
| X25519 (time pr. key exchange)                        | N/A            | 0.070775  | N/A                |
| ML-KEM-512 (Encap+Decap roundtrip)                    | N/A            | 0.14465   | N/A                |
| ML-KEM-768 (Encap+Decap roundtrip)                    | N/A            | 0.21169   | N/A                |
| ML-KEM-1024 (Encap+Decap roundtrip)                   | N/A            | 0.29732   | N/A                |
| ML-DSA-44 (KeyGen)                                    | N/A            | 0.14824   | N/A                |
| ML-DSA-65 (KeyGen)                                    | N/A            | 0.24325   | N/A                |
| ML-DSA-87 (KeyGen)                                    | N/A            | 0.38781   | N/A                |
| ML-DSA-44 (Sign)                                      | N/A            | 0.61195   | N/A                |
| ML-DSA-65 (Sign)                                      | N/A            | 0.98711   | N/A                |
| ML-DSA-87 (Sign)                                      | N/A            | 1.1484    | N/A                |
| ML-DSA-44 (Verify)                                    | N/A            | 0.098603  | N/A                |
| ML-DSA-65 (Verify)                                    | N/A            | 0.13657   | N/A                |
| ML-DSA-87 (Verify)                                    | N/A            | 0.18724   | N/A                |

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
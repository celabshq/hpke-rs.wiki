
| Operation           | Rust Crypto | Evercrypt |
| ------------------- | ----------- | --------- |
| HKDF SHA256 Extract | 3.9949 us   | 2.9457 us |
| HKDF SHA256 Expand  | 2.9981 us   | 2.4953 us |
| P256 Derive         | 354.37 us   | 5.2221 ms |
| P256 Derive Base    | 323.63 us   | 1.7386 ms |
| x25519 Derive       | 82.166 us   | 65.978 us |
| x25519 Derive Base  | 28.111 us   | 65.241 us |

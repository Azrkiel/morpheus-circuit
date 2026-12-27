# Morpheus circuit engine

The compiled engine that [Mirum](https://github.com/Azrkiel/Mirum) uses to simulate circuits and to make and check circuit boards. Mirum
fetches it by itself the first time you need it, so there is nothing to download here by hand.

| | |
|---|---|
| File | `morpheus_circuit.wasm`, 3,825,402 bytes |
| Version | 0.4.0 |
| SHA-256 | `2c56ec85137a1e21d0c608ece77295f4bf5f2f3d876d1c867366d2f809d7948d` |

It is one WebAssembly module. It has no access to files or to the network: Mirum hands it a circuit and gets an answer back.

This is not open-source software. You may use the file free of charge as a part of Mirum, under [its own licence](LICENSE.md). The names and
licences of the open-source parts inside it are in [NOTICES.txt](NOTICES.txt).

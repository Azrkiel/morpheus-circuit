# Morpheus circuit engine

The compiled engine that [Mirum](https://github.com/Azrkiel/Mirum) uses to simulate circuits and to make and check circuit boards. Mirum
fetches it by itself the first time you need it, so there is nothing to download here by hand.

| | |
|---|---|
| File | `morpheus_circuit.wasm`, 2,407,665 bytes |
| Version | 0.1.0 |
| SHA-256 | `8fd59fb98eeae3c1b8aae7b5d8f68b6ab732e38f2d24c4066950ba0dfb90d7f1` |

It is one WebAssembly module. It has no access to files or to the network: Mirum hands it a circuit and gets an answer back.

This is not open-source software. You may use the file free of charge as a part of Mirum, under [its own licence](LICENSE.md). The names and
licences of the open-source parts inside it are in [NOTICES.txt](NOTICES.txt).

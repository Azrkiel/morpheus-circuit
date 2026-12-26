# Morpheus circuit engine

The compiled engine that [Mirum](https://github.com/Azrkiel/Mirum) uses to simulate circuits and to make and check circuit boards. Mirum
fetches it by itself the first time you need it, so there is nothing to download here by hand.

| | |
|---|---|
| File | `morpheus_circuit.wasm`, 3,172,396 bytes |
| Version | 0.2.0 |
| SHA-256 | `d12c750ecb37c411329ae982ea64c520b011a11b80b931d7c2decc038902fa6e` |

It is one WebAssembly module. It has no access to files or to the network: Mirum hands it a circuit and gets an answer back.

This is not open-source software. You may use the file free of charge as a part of Mirum, under [its own licence](LICENSE.md). The names and
licences of the open-source parts inside it are in [NOTICES.txt](NOTICES.txt).

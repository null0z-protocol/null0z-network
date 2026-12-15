# null0z-network

The Null0z network's cryptography: the encrypted link between nodes, and onion routing through relays under
ML-KEM-1024. No elliptic curves. The `.nlz` services and NLZ Router, the client, build on these in
[null0z](https://github.com/null0z-protocol/null0z).

This repository is a published copy. Development happens in
[null0z-protocol/null0z](https://github.com/null0z-protocol/null0z), where issues and pull requests go; each
release of Null0z publishes this copy and its crates together.

Its crates build inside [null0z](https://github.com/null0z-protocol/null0z), where they come from, at the same paths: clone null0z and run `cargo build` there.

## Crates

| Crate | What it is |
|---|---|
| `null0z-link` | The encrypted link two nodes talk over: an ML-KEM-1024 handshake, then AES-256-GCM with a key for each direction; a message changed, dropped, repeated, moved or sent back does not open. A link has a name, which an end signs to show who it is |
| `null0z-route` | A packet wrapped for a path of relays, a layer each under ML-KEM-1024, and its answer back; a relay learns only the hops before and after it, and the packet keeps its size and shares no byte with itself a hop before |
| `null0z-circuit` | Two-way circuits through relays, built hop by hop under ML-KEM-1024; cells of one size; each layer a wide-block cipher, so a changed byte turns the rest of the cell to noise for every later hop and a relay cannot tag a cell for another to see |

The design is [`docs/network.md`](https://github.com/null0z-protocol/null0z/blob/main/docs/network.md) in
`null0z`.

## Usage

```toml
[dependencies]
circuit = { package = "null0z-circuit", version = "=0.1.0" }
```

## Tests

```
cargo test
```

Every crate has `#![forbid(unsafe_code)]`, and what arrives from the network is parsed into types and never
panics.

## Security

Report a vulnerability privately through `null0z`'s Security tab ("Report a vulnerability"), not in public.

## Audits

Reports of audits of these crates go in [`audits/`](audits/).

## Licence

MIT.

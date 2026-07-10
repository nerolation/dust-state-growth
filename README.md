# dust-state-growth

Static page exploring the state-trie cost of native ETH transfers to fresh addresses
on Ethereum mainnet — and how much of it is *dust*: EOAs that receive ETH once and
never do anything again.

Data: xatu (`canonical_execution_native_transfers`, `canonical_execution_transaction`,
`canonical_execution_contracts`, `execution_state_size`), 2023-07-10 → 2026-07-03,
at a `cityHash64(addr) mod 100 = 0` sample.

Live page: [nerolation.github.io/dust-state-growth](https://nerolation.github.io/dust-state-growth/)
(enable in Settings → Pages → Source: `main` / root).

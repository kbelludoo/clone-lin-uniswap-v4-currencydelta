# clone-lin-uniswap-v4-currencydelta

Experimental **LIN** clone of Uniswap v4 `CurrencyDelta` leftover (uint64-scale
packed slot + checked signed apply).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/CurrencyDelta.sol` sha256 `dfbb3d232c2d52bb09c8dcbb38b4a8fd16c616b8e6bf49e6f4ee948760530f7b` blob `a1049067aee49890a0b93ee605bc2bf8a06d07f7`
  - License BUSL-1.1. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_currencydelta.lin`](src/lin_uniswap_v4_currencydelta.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_currencydelta_c11.c`](test/oracles/uniswap_v4_currencydelta_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_currencydelta_kernel.c`](test/oracles/uniswap_v4_currencydelta_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_currencydelta/` and `make uniswap-v4-currencydelta-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet int256. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale, 16+16 pack leftover of keccak256(target||currency)):

| id | inputs | result |
|---|---|---|
| pack(1,2) | account=1 currency=2 | **131073** |
| unpack | slot=131073 | account=**1** currency=**2** |
| apply credit | prev=0 d=+1000 | **1000** |
| apply partial | prev=1000 d=-400 | **600** |
| apply settle | prev=1000 d=-1000 | **0** |
| apply debt | prev=0 d=-500 | **-500** |
| apply repay | prev=-500 d=+500 | **0** |
| get token0/token1/miss | pair (1000,-500) | **1000** / **-500** / **0** |
| pair token0 credit | empty pair +1000 on c=0 | **1000** |
| pair token1 debt | after credit, -500 on c=1 | **-500** |
| WAD / I64MAX+1 / I64MIN-1 | | **ok=0** |

Account / currency / prev / delta are arguments (Solidity uses keccak256 of
address+Currency and tload/tstore of int256). Distinct from LiquidityMath.addDelta
leftover (unsigned liquidity cannot go negative) and PositionInfo leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-currencydelta-proof
```

## Not claimed

Yul / `tload` / `tstore` / `keccak256` / `int256` / `int128` / `address` / `Currency`.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
LiquidityMath.addDelta leftover (cloned separately). PositionInfo leftover
(cloned separately).

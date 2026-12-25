# Supported chains

More than 40 EVM chains are listed (41 today). Every one uses a **public RPC endpoint only** (no API keys). The list lives in `evm/chains/chains.json` and is built by `evm/chains/build.py` from the public ethereum-lists/chains registry; the web app and the relayer each carry a copy of that file.

## What a chain needs

The ML-DSA verifier uses the `MCOPY` opcode (Cancun), so a chain must run Cancun opcodes. It also needs the standard CREATE2 proxy at `0x4e59b44847b379578588920cA78FbF26c0B4956C`, so the pool gets the same address everywhere.

Both are tested on-chain before anything is sent: the app does it when someone deploys on a chain, and `node evm/deploy/check-chains.mjs` does it for every chain at once (needs network, no key).

## How sure we are

- **confirmed**: the chain's own documentation or upgrade notes say Cancun/MCOPY is live.
- **expected**: the chain runs the same stack as a confirmed one (for example an OP Stack or Arbitrum chain), but we did not find a page that says so. The on-chain test decides.
- **check**: the chain's documentation is unclear. The on-chain test decides.

This was read from documentation in December 2026. It was not tested against live RPCs, because the authoring environment blocks them. Run `check-chains.mjs` once from a normal machine.

| Chain | Chain ID | Native | L2 | Cancun (MCOPY) |
| --- | --- | --- | --- | --- |
| Robinhood Chain | 4663 | ETH | yes | expected |
| Ethereum | 1 | ETH | no | confirmed |
| HyperEVM | 999 | HYPE | no | expected |
| Elysium | 99901 | HYPE | yes | expected |
| BNB Chain | 56 | BNB | no | confirmed |
| Base | 8453 | ETH | yes | confirmed |
| Polygon | 137 | POL | no | confirmed |
| Arbitrum One | 42161 | ETH | yes | expected |
| Optimism | 10 | ETH | yes | confirmed |
| Linea | 59144 | ETH | yes | confirmed |
| Scroll | 534352 | ETH | yes | confirmed |
| Mantle | 5000 | MNT | yes | expected |
| Mode | 34443 | ETH | yes | confirmed |
| Zora | 7777777 | ETH | yes | confirmed |
| Taiko | 167000 | ETH | yes | expected |
| Manta Pacific | 169 | ETH | yes | expected |
| Fraxtal | 252 | FRAX | yes | confirmed |
| Ink | 57073 | ETH | yes | confirmed |
| Unichain | 130 | ETH | yes | confirmed |
| World Chain | 480 | ETH | yes | confirmed |
| Soneium | 1868 | ETH | yes | confirmed |
| opBNB | 204 | BNB | yes | expected |
| Katana | 747474 | ETH | yes | expected |
| Avalanche C-Chain | 43114 | AVAX | no | confirmed |
| Gnosis | 100 | XDAI | no | expected |
| Celo | 42220 | CELO | yes | confirmed |
| Sonic | 146 | S | no | expected |
| Cronos | 25 | CRO | no | confirmed |
| Moonbeam | 1284 | GLMR | no | confirmed |
| Moonriver | 1285 | MOVR | no | confirmed |
| Aurora | 1313161554 | ETH | no | expected |
| Sei | 1329 | SEI | no | confirmed |
| Berachain | 80094 | BERA | no | expected |
| Flare | 14 | FLR | no | confirmed |
| Core | 1116 | CORE | no | check |
| Monad | 143 | MON | no | expected |
| Plasma | 9745 | XPL | no | expected |
| Arc | 5042 | USDC | no | expected |
| Stable | 988 | USDT0 | no | check |
| ApeChain | 33139 | APE | yes | confirmed |
| Kaia | 8217 | KAIA | no | confirmed |

Arc and Stable pay gas in a dollar stablecoin, so their native coin and its ERC-20 form are the same money with different decimals (18 as the native coin, 6 as the ERC-20). Use the ERC-20 form for pools on these chains. Arc's public RPC and explorer are listed in its docs, but one provider notes Circle labels them permissioned, so the app may not reach it from every network. Stable's Cancun support is not confirmed in its docs, which is why it is marked `check`; the on-chain test settles it.

## Not supported

- **MegaETH (4326):** removed from the list in December 2026 after most of its ecosystem moved to other chains. The chain itself still runs, and it can come back.
- **Metis Andromeda (1088):** documentation lists Berlin opcodes and PUSH0, not Cancun.
- **Kava EVM (2222):** rejects PUSH0 and the Cancun opcodes.
- **Polygon zkEVM (1101):** older EVM and being retired.
- **zkSync Era (324) and Abstract (2741):** a different VM, so the same bytecode would not give the same addresses.
- **Story:** left out for now. The public registry lists chain ID 1514 under another network, so the entry could not be trusted.

## Deploying on a chain

Anyone can deploy the pool on a chain. In the app, open **Chains**, press **Deploy** and confirm three transactions in your wallet: a hashing helper, the ML-DSA verifier and the pool. You pay the one-time gas. The contracts and the address are identical on every chain, the pool has no owner, and deploying gives you no special rights. If the chain already has part of it deployed, only the missing steps are sent.

For the site owner, once, before anyone can deploy from the app:

```
node evm/deploy/deploy.mjs export --treasury 0x… --out web/apps/web/public/activation.json
```

Set `VITE_VAULT_ADDRESS` to the vault address it prints. The treasury address is part of the contract and cannot change afterwards.

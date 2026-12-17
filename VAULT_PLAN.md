# Nullpools Shared Pool + ML-DSA — Final Plan (draft for review)

Status: DRAFT. Lives only in the private monorepo. Contracts are written but **not compiled or tested** in the authoring sandbox (`forge` is blocked there). Run `forge build && forge test` locally/CI before relying on anything here. Not audited. Do not deploy to mainnet before an audit.

Scope of phase 1: **EVM chains only**. Solana is a later phase.

## 1. Model

- One **shared pool per EVM chain**. Same bytecode on every chain, same address via CREATE2.
- **Accounts** are identified by `keccak256(mldsaPublicKey)`. One seed in the browser yields the same account id on every chain. Balances are per chain.
- Every user action is a **signed order** (ML-DSA) executed by any **relayer** in one vault transaction, so each action has its own explorer hash.
- The vault is **ownerless and non-upgradeable**: no owner, no proxy, no pause, no admin setter. Configuration is immutable and fixed at deployment.
- No cross-chain value movement and no cross-chain messaging in the vault. Pairs live on one chain. (The optional Starknet ledger only carries signed orders.)
- Invariant: for every asset, `sum(account balances) + protocol-held fees == vault token balance` (modulo exact-transfer checks that reject fee-on-transfer tokens).

## 2. Features

| Feature | How |
| --- | --- |
| Deposit any token | Permissionless. Anyone calls `deposit(token, amount, accountId)` from any wallet. Exact-transfer check (balance delta must equal `amount`). Native ETH supported. |
| Withdraw | Signed order, pays to any address on the same chain. |
| Swap | Signed order. Either an external route (aggregator) or a built-in Nullpools pool, with measured balance deltas and a user `minOut`. Pool swaps pay a 1% output fee (10% creator, 20% treasury, 70% stays for LPs). |
| Create market | Signed order, seeded from the creator's vault balance. One constant-product pool per pair per chain, full range, price set by the first deposit. |
| Add / remove LP | Signed order. Pools are accounting inside the vault, accounts hold shares. |
| Claim fees | Creator claims by signed order. LPs earn through the pool (their share stays in reserves). Treasury fees go to an address fixed at deployment. |
| Portfolio | UI reads vault balances per account id and shows a tx hash per action. |

Pool prices follow trades and arbitrage, with no oracle. The vault never sets a price. LPs carry price risk; the vault carries none.

## 3. Relayers

- Anyone may relay: fund an EOA with gas on a chain, submit `withdraw` / `swap` with the signed order. The first action of an account also carries the key blob.
- The relayer fee is signed **inside the order** (`relayerFee`, in `feeToken`). The app signs the network gas of the order with a 20% margin plus 0.2% of the order value (a flat 0.25% for a token with no market price). The contract enforces a hard cap of 1% of the order's value and requires the fee to come out of the account's own balance.
- A flat percentage does not work for very small orders (ML-DSA verification is ~1.23M gas), which is why the fee is part of the signed order.
- Users can always self-relay. This is the liveness guarantee, since no admin can fix a censoring relayer set.
- Known risks: fee front-running on chains with a public mempool (optional `relayer` field in the order, 0 = anyone); relayers see the user's IP (mitigate with multiple relayers / proxies).
- Web UI (`/app`, Feed section): anyone can execute a posted order from their own wallet. The page dry-runs it, shows the real gas, and pays the signed fee to that wallet. Running the relayer bot (`nullpools-relayer`) is the automated version of the same thing.

## 4. ML-DSA

- ML-DSA-44 (FIPS 204), pure signatures with an empty context. The verifier is `fireblocks-labs/evm-ml-dsa-verifier` (MIT; its README says it is unaudited research code). It is vendored for tests under `evm/third_party/` and referenced by the vault as an immutable address.
- **Account id = `keccak256(prepared key blob)`.** The blob is the 20,545-byte output of the verifier's `prepare.py` (ported to TypeScript in `web/apps/web/src/lib/mldsa/prepareKey.ts`, checked byte for byte against the Python reference). The blob is deployed once per account per chain as a data contract, by the vault, inside the user's first signed action (the relayer fronts the gas and is paid its signed fee). Nobody can register a blob under someone else's account id because the id is the blob's own hash.
- Measured (hardhat EVM, Cancun, real signatures from `@noble/post-quantum`): first action including key registration ~5.80M gas; later actions ~1.33M gas (verification ~1.23M + vault logic). Signature calldata is 2,420 bytes; the key blob is sent only once.
- Safety notes from the verifier's SAFETY.md: a degenerate key can allow forgeries for *that key's own account only*. Clients must derive keys from their own seed and never deposit into an account id handed to them by a third party. The web library refuses keys below the centred-lift floor.
- EIP-8051 / EIP-8355 precompiles are drafts. They can only be adopted in a *new* vault version.
- Orders carry `chainId`, `vault`, `nonce`, `deadline`. Nonces are per account bitmaps.

## 5. Honest claims for the site

Allowed: "pseudonymous accounts", "ML-DSA-authorized accounts", "vault with no owner and no upgrade".
Not allowed: "untraceable", "quantum-proof funds". The chain, token contracts and Uniswap stay classical. Privacy depends on the anonymity set (amount and timing correlation).

## 6. Ownerless trade-offs

- Bugs cannot be fixed in place. Mitigations: audits, invariant tests, per-asset deposit caps by formula in code, withdrawal rate limits, bug bounty.
- No pause. A bug in a verifier or vault cannot be stopped by anyone.
- Upgrades happen only by deploying a new vault version; users opt in by signing a migration order.
- Issuers with blacklists (USDC, USDT) can freeze the vault address, which affects every depositor of that token. Show this risk in the UI.

## 7. Removed from the old design

Cross-chain messaging in the vault, everything under `starknet/`, `registerStarknetRecipient`, Shield/Unshield/STRK20 panels in the web app, server-side custodial Stark keys in the API, and the NetworkGate.

## 8. Phases

1. Vault core: deposit, withdraw, relayer fee, verifier interface. (this commit)
2. Swap through external routes and the Nullpools pool; fee split. (built)
3. Create market, LP add/remove, claims. (built, covered by tests)
4. Relayer node (CLI) and order feed API; relayer UI (browser mode started).
5. Testnet on one L2, invariant and fuzz tests, audit, then chain-by-chain rollout.

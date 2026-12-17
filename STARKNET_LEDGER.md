# Starknet ledger

Status: design. Nothing in this document is built yet.

## Idea

Starknet is the communication and record layer. The shared pool on each EVM chain is where funds live and where actions execute. ML-DSA signatures are the only authority.

```
user ──signs (ML-DSA)──▶ Starknet ledger ──events──▶ relayer ──tx──▶ EVM vault
                          accounts, orders,                        verifies the ML-DSA
                          nonces, status                           signature itself, moves funds
```

## What each part holds

| Part | Holds | Never holds |
| --- | --- | --- |
| Starknet ledger | account directory (account ID and key), open orders, nonces, reported status | funds or balances |
| EVM vault (one per chain, shared, no owner, no upgrade key) | all deposits and per-account balances (`balanceOf[account][token]`) | any trust in Starknet |
| Relayer | nothing; sends the vault transaction and pays gas, earns the fee signed into the order | custody, power to change an order |

## Trust model

- The vault never reads Starknet state. It checks the ML-DSA signature on the order, the chain, the vault address, the nonce, the deadline and the fee cap itself. A forged or altered order fails on chain.
- Starknet only carries the message. If the ledger were wrong or offline, funds are still safe, and a user can sign an order and execute it directly on the vault.
- Status on the ledger ("executed") is reported by relayers and is informational. The truth is `nonceUsed` on the vault.
- No bridge and no cross-chain messaging: nothing crosses chains.

## Ledger contract (Cairo), planned surface

- `register_account(account_id, key)`: binds an account ID to its ML-DSA key. The ID is the hash of the prepared key blob, the same ID the EVM vault uses.
- `submit_order(order, signature)`: stores an order and emits `OrderSubmitted`. The order carries chain ID, vault, nonce, deadline, relayer fee (capped at 1%) and an optional locked relayer.
- `cancel_order(account_id, nonce, signature)`.
- `report_execution(order_id, chain_id, tx_hash)`: relayer-reported, informational.
- Events: `AccountRegistered`, `OrderSubmitted`, `OrderCancelled`, `ExecutionReported`.

Open question: whether the ledger verifies the ML-DSA signature on Starknet or only stores it. Verifying costs gas on Starknet; not verifying means relayers filter invalid orders off chain, which is cheap and safe because the vault is the real check.

## Changes elsewhere

1. Relayer reads orders from Starknet events instead of the HTTP feed.
2. Exchange submits orders to the ledger. "Execute myself" on the vault stays available.
3. The HTTP order feed becomes a cache and fallback, never the source of truth.
4. Users need Starknet gas to submit. Options: an account with a paymaster, or a relayer that submits on the user's behalf.

## Limits

- Balances in the vault are public. A direct deposit links your wallet to your account on-chain; the private route avoids that link by paying in from a one-time wallet. Neither is part of the ledger.
- The contract builds with Scarb 2.14.0 and passes its 12 Starknet Foundry tests in CI. It is deployed on Starknet mainnet and its source is verified on Voyager.


## Implementation status (2026-12-16)

- Cairo contract `starknet-ledger/`: builds with Scarb 2.14.0 and passes 12/12 Starknet Foundry tests on GitHub Actions. Deployed on Starknet mainnet, source verified on Voyager.
- Event format and the web codec (`web/.../lib/starknet/ledgerCodec.ts`) are tested in TypeScript (8 tests, including max-size orders).
- Relayer reads the ledger over a public Starknet RPC (`LEDGER_ADDRESS`, `STARKNET_RPC_URL`, `LEDGER_LOOKBACK_BLOCKS`), verifies every ML-DSA signature itself and drops forged or altered orders and cancels (10 relayer tests).
- Exchange can post `submit_order` / `cancel_order` with a Starknet wallet when `VITE_LEDGER_ADDRESS` is set, and falls back to the HTTP relayer feed.
- Not implemented: `report_execution` from the relayer back to the ledger. Status shown to users comes from the vault.

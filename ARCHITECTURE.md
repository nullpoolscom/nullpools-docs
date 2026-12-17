# Architecture

## Parts

| Part | Role |
| --- | --- |
| Web app | Creates the account, signs orders in the browser, shows balances and markets. |
| Vault (`evm/src/vault/NullpoolsVault.sol`) | Holds all funds on one chain. Verifies ML-DSA-44 signatures on-chain. No owner, proxy or pause. |
| DepositForwarder | A CREATE2 address per account and token that sweeps received funds into the vault. |
| Relayers | Submit signed orders and pay gas. Paid by the fee inside each order, capped at 1%. |
| Starknet ledger | Optional public mailbox for signed orders. Holds no funds. |
| API | Public data and proxies only, no accounts or keys: the signed-order feed, the market index, the relayer list, swap quotes, and the private route (keeps the exchange API key on the server). |

## Flow

1. The user derives an ML-DSA-44 key from recovery words. The account id is `keccak256` of the 20,545-byte key blob.
2. Funds enter the vault by `deposit`, by transfer to a forwarder address, or through the private route.
3. The user signs an order (withdraw, swap, create market, add or remove liquidity, claim fees, cancel).
4. The order reaches a relayer through the feed, the ledger, or the user's own wallet.
5. The relayer calls the vault. The vault checks signature, nonce, deadline and fee cap, then moves balances.

## Fees

Pool swaps pay 1% of the gross output: 10% to the pool creator, 70% to liquidity providers, 20% to the treasury. The treasury address is immutable.

## Trust assumptions

- The vault code is immutable. *contract not audited yet, try with small amounts first*
- A third-party Solidity verifier checks ML-DSA signatures.
- Relayers can censor but cannot alter or redirect an order.
- Token issuers can freeze balances held by the vault.
- The private route relies on a third-party exchange.
- Deposits, withdrawals, balances and events are public on-chain.

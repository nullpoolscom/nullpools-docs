# Vault v2

Vault v1 on Robinhood Chain (`0x5Bb8dfbcEb4e883B9E9C11b515A10fFe122264c9`) has no owner, proxy or pause, so a change to its rules is a new vault at a new address. This branch holds everything that changes. It was deployed to Robinhood Chain on 2026-12-17 and merged into `main`.

## What changes in the contract

| | v1 | v2 |
|---|---|---|
| Token deposits | exact amount only | credits what arrives, refuses a loss above 5% |
| Pool fee | 1% of the gross output | 1% of the gross output (unchanged) |
| Market creator | 50% of the fee (0.5%) | 10% of the fee (0.1%) |
| Liquidity providers | 30% of the fee (0.3%) | 70% of the fee (0.7%) |
| Treasury | 20% of the fee (0.2%) | 20% of the fee (0.2%) |

Only two constants change in `evm/src/vault/NullpoolsVault.sol`: `CREATOR_FEE_PCT = 10` and `TREASURY_FEE_PCT = 20`. The LP share is what remains.

## To decide before the audit

Changing a contract is cheapest now, before the audit and before real liquidity sits in it. Candidates:

- **Tax and fee-on-transfer tokens (decided).** v2 credits what actually arrives on deposit and refuses a deposit that loses more than 5% (`MAX_DEPOSIT_LOSS_BPS = 500`, error `DepositLossTooHigh`). Still true for such tokens: a withdrawal sends the full ledger amount and the recipient receives it minus the token's own tax, and a swap through an aggregator can fail because the executor receives less than the signed amount. Rebasing tokens that shrink balances are still not supported.
- Anything else found while writing tests for v2.

## Status

- Deployed on Robinhood Chain (4663) on 2026-12-17, salt label `nullpools.vault.v2.525024`.
  - Vault `0xC33f5be802489609fFeeB08A7d983303e3700000`
  - ML-DSA verifier `0xf1C3036CBA2416Ee9F3C56757C7f4e61Dea261a9`
  - Keccak helper `0x16587b95220e5A25471884095260321a5fcA6C05`
  - Treasury `0x5069d3E8141FAaBb2A942Bd369FE6d3a0846B938`
  - First transaction in block 139967586.
- Also live on BNB Chain (56) as of 2026-12-18, with the same vault, verifier and helper addresses.
- Also live on Ethereum (1) as of 2026-12-20. The vault was created in block 26670259 (transaction `0xfd5c5a049aab2608b900e74ff4097bf6d20b78f19173d4ea763c493c7d60db75`), through the same CREATE2 proxy, at the same addresses.
- Other chains get the same addresses through the app's activation file (`public/activation.json`) or `deploy.mjs deploy` with the same salt label.
- Vault v1 (`0x5Bb8…64c9`) was never used: balance 0, no tokens and no events at the time of retirement. The app points at v2 only.
- Both vaults are unaudited.

## Retirement notice for v1

> **Vault v1 is retired.** The first vault on Robinhood Chain (`0x5Bb8…64c9`) is replaced by a new vault at `0xC33f…0000`. We changed how the 1% pool fee is split: 0.1% to the market creator, 0.7% to liquidity providers, 0.2% to the treasury. v2 also credits what a taxed token actually delivers and refuses a deposit that loses more than 5%. The contract has no owner and no upgrade path, so a rule change means a new vault at a new address.
>
> v1 held no funds and saw no activity, so nobody has to move anything. The Starknet ledger is unchanged and serves v2.
>
> The contract is not audited yet. Try it with small amounts first.

## Deploy runbook (run on your own machine; the key never leaves it)

1. Freeze the contract: decide the open items above, run `forge test`, finish the audit. Any later change to source, compiler settings or treasury changes every address.
2. Mine the vault address, with no key and no network:
   `cd evm/deploy && node mine.mjs --treasury 0x5069d3E8141FAaBb2A942Bd369FE6d3a0846B938 --suffix 00000`
   It prints a salt label, the salt and the vault address, and checks the result against `deploy.mjs plan`.
3. Check it: `node deploy.mjs plan --treasury 0x5069… --salt "<label>"`. The vault address must be the same one.
4. Robinhood Chain first: `DEPLOYER_PRIVATE_KEY=0x… node deploy.mjs deploy --rpc <url> --treasury 0x5069… --salt "<label>" --yes`.
5. Verify the three contracts on the explorer (v2 only; v1 is skipped).
6. Other chains with `node evm/deploy/check-chains.mjs` first, then the same deploy command with each RPC. The addresses must match everywhere.
7. Send the new vault, helper and verifier addresses. The switch in the app is then: `vault` and `creationBlock` for each deployed chain in `chains.json` (web, relayer and evm copies), `activation.json` via `deploy.mjs export`, the address in README, docs and the v1 retirement notice, and v1 kept as a withdraw-only legacy entry.

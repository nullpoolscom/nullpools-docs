# Go-live checklist

Work through this top to bottom before real money touches the vault. Items marked **you** cannot be done by the code or by an assistant: they need your keys, your accounts or your judgment.

## 1. Before deploying

- [ ] **Third-party audit (you).** The contracts have not been audited. Do not call the system safe before an independent review of `NullpoolsVault`, `DepositForwarder` and the vendored ML-DSA verifier.
- [ ] **Run the Foundry suite.** `cd evm && forge test -vv`. CI runs it on every push, but check the result yourself. The JS tests (`npm test` in `evm/test-js`) cover the vault, its security cases and the forwarder.
- [ ] **Confirm the treasury (you).** The treasury is an immutable constructor argument: `0x5069d3E8141FAaBb2A942Bd369FE6d3a0846B938`. It cannot be changed after deployment. Make sure you control it.
- [ ] **Check the chains.** `node evm/deploy/check-chains.mjs` tests Cancun (`MCOPY`) and the CREATE2 proxy on every listed chain through its public RPC.

## 2. Deploy

- [ ] **Vault per chain (you).** Use the app's "Deploy" button with your wallet, or your own script. The CREATE2 deployment gives the same address on every chain: `0xC33f5be802489609fFeeB08A7d983303e3700000`. After each deployment, verify the address has code and the source is verified on the explorer.
- [ ] **Starknet ledger (optional, you).** Declare and deploy the Cairo contract from `nullpools-starknet` with your own account. Skip it if you only use the relayer feed.

## 3. Configure

| Where | Variable | Value |
| --- | --- | --- |
| Web | `VITE_VAULT_ADDRESS` | `0xC33f5be802489609fFeeB08A7d983303e3700000` |
| Web | `VITE_REOWN_PROJECT_ID` | your Reown project id |
| Web | `VITE_VAULT_FROM_BLOCK_<chainId>` | deployment block per chain, so history loads fast (Robinhood Chain: `VITE_VAULT_FROM_BLOCK_4663=139967586`) |
| Web | `VITE_LEDGER_ADDRESS` | ledger address, if used |
| API | `VAULT_ADDRESS` | same vault address |
| API | `SIMPLESWAP_API_KEY` | a **new** key (see section 6) |

- [ ] Public RPC endpoints everywhere. No chain needs a keyed provider.

## 4. Run

- [ ] **Relayers (optional, you).** There is no default relayer: anyone can execute an order from the Feed with their own wallet, so the system works without a bot. If you run a relayer bot, give it its own funded key per live chain and keep that key separate from every other key you own. Watch balances: a bot that runs out of gas stops submitting.
- [ ] **Web and API.** Deploy from the private monorepo. Check the health endpoint and open the app on each chain.

## 5. Test with small amounts

Do these on mainnet with amounts you can afford to lose.

- [ ] Direct deposit, then withdraw to a fresh address.
- [ ] Deposit by transfer: send to the deposit address, run the sweep.
- [ ] Swap in a market you created, then add and remove liquidity, then claim fees.
- [ ] Cancel an order and confirm it can no longer execute.
- [ ] Private route deposit through to `finished`, and a private route withdrawal. Check the refund path once.
- [ ] Submit an order through a second relayer to confirm any relayer can execute it.

## 6. Secrets (you)

Rotate or revoke everything that was ever pasted into a chat, an issue or a log:

- [ ] GitHub tokens (classic and fine-grained).
- [ ] SimpleSwap API key and the ChangeNOW key. Create a new SimpleSwap key and set it only on the API server.
- [ ] Any private key used for a test deployment.

## 7. Know the limits

- Contracts are unaudited and immutable. There is no pause and no upgrade.
- Deposits, withdrawals, balances and events are public. The depositor address appears on direct deposits.
- Token issuers can freeze balances held by the vault.
- The private route v1 supports native assets on a fixed set of chains, and relies on a third-party exchange.
- Moving funds across chains can attract attention from exchanges or regulators in some places. This is not legal advice; ask a lawyer where you operate.

## 8. Housekeeping

- [ ] Archive or delete the duplicate `nullpools-ledger` repository. `nullpools-starknet` holds the Cairo ledger.
- [ ] Check the GitHub Actions results of every repo are green.

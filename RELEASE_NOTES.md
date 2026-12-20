# Release Notes

## Current state (2026-12-18)

Nullpools is post-quantum first. An account is an off-chain ML-DSA (FIPS 204) key derived from 24 recovery words and kept encrypted in the browser. It is a key, not a wallet.

### What is live

- One ownerless vault per EVM chain at the same address (`0xC33f5be802489609fFeeB08A7d983303e3700000`), live on Robinhood Chain (4663), BNB Chain (56) and Ethereum (1). See `VAULT_V2.md`.
- An on-chain ML-DSA verifier and a Keccak helper that the vault uses to check every signed order.
- A public Starknet order ledger: a mailbox for signed orders with no funds, no owner and no upgrade path. Source verified on Voyager.
- Permissionless relayers. Anyone can execute a posted order from the Feed with their own wallet. The relayer bot is optional.
- Two ways to fund an account: direct deposit, where the wallet calls the vault and the Deposited event links wallet and account, and the private route, where funds arrive from a one-time wallet so nothing on-chain links them.
- Pools with a 1% fee split 10% creator, 70% liquidity providers and 20% treasury. Swaps can also go through KyberSwap or 0x.
- A public API for orders, markets, relayers and quotes. It holds no accounts, sessions or keys.

### What changed from earlier releases

- The first public source release described programmable pool contracts, Starknet shielded (STRK20) notes and Solana liquidity. Those are no longer part of the product.
- Starknet is now used only as the order ledger. Nothing is bridged and no funds sit on Starknet.
- Solana is not live. It is planned for a later phase.
- Circuit sources in `nullpools-zk-research` are kept as pre-ML-DSA research.

### Not claimed

- Funds are not quantum-proof. The chains, the tokens and Uniswap stay classical. ML-DSA protects who may move funds.
- Balances in the vault are public. Accounts are pseudonymous, not untraceable.
- There is no third-party audit.

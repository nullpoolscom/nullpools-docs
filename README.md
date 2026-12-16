# Nullpools Documentation

Technical reference for the Nullpools market, routing, and shielded-settlement architecture.

## Start here

- [User, relayer and liquidity guide](./GUIDE.md)
- [Protocol architecture](./ARCHITECTURE.md) (describes an older design; see GUIDE.md and VAULT_PLAN.md for the current one)
- [Release notes](./RELEASE_NOTES.md)

## System overview

```mermaid
flowchart LR
    Client[Web client] --> Market[Market registry and programmable pools]
    Market --> Router[Route selection]
    Router --> EVM[EVM vault and execution]
    EVM --> Messaging[Authenticated LayerZero V2 messages]
    Messaging --> OApp[Starknet OApp]
    OApp --> NullToken[Backed NullToken representation]
    NullToken --> Shield[Wallet-authorized STRK20 credit]
```

Public token representations, message delivery, and private-note confirmation are distinct states. Only a confirmed STRK20 note represents shielded funds.

## Connected networks and components

- EVM connectivity: Robinhood Chain, Ethereum, Base, and BNB Chain.
- Solana liquidity through Meteora DLMM, Orca Whirlpools, and Raydium AMM/CLMM.
- Starknet Shadow Accounts, STRK20 private notes, proofs, and nullifiers.
- LayerZero V2 messaging and backed token representation.
- Uniswap v4 Hooks, programmable markets, community liquidity, and cross-source routing.
- Quantum-resistant cryptography as a long-term research direction.

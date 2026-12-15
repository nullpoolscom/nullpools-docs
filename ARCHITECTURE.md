# Nullpools Protocol Architecture

Privacy pools for any compatible token pair. Powered by Starknet shielded accounts, EVM and Solana connectivity, programmable execution, community liquidity, and cross-source routing.

## Network and account layers

| Layer | Networks and components |
|---|---|
| EVM | Robinhood Chain · Ethereum · Base · BNB Chain |
| Solana liquidity | [Meteora DLMM](https://docs.meteora.ag/) · [Orca Whirlpools](https://docs.orca.so/) · [Raydium AMM/CLMM](https://docs.raydium.io/) |
| Privacy accounts | Starknet Shadow Accounts · STRK20 |
| Programmable liquidity | Uniswap v4 Pools · Uniswap v4 Hooks · Meteora DLMM · Orca Whirlpools · Raydium AMM/CLMM |
| EVM routes | KyberSwap · Matcha |
| Cross-chain messaging | LayerZero V2 |

## System architecture

```mermaid
flowchart TB
    Wallets["EVM and Solana wallets"] --> Web["Nullpools web client"]
    Web --> Markets["Market registry and pool creation"]
    Markets --> V4["Uniswap v4 PoolManager"]
    V4 <--> Hook["Programmable Uniswap v4 Hook"]
    LPs["Independent liquidity positions"] --> V4
    Web --> Router["Cross-source route aggregator"]
    Router --> Pools["Nullpools Pools"]
    Router --> Kyber["KyberSwap"]
    Router --> Matcha["Matcha"]
    Router --> Meteora["Meteora DLMM"]
    Router --> Orca["Orca Whirlpools"]
    Router --> Raydium["Raydium AMM / CLMM"]
    Pools --> Execute["Route selection and execution"]
    Kyber --> Execute
    Matcha --> Execute
    Meteora --> Execute
    Orca --> Execute
    Raydium --> Execute
    Execute --> Vault["EVM vault"]
    Vault --> LZ["LayerZero V2"]
    LZ --> OApp["Starknet OApp"]
    OApp --> NullToken["Backed NullToken"]
    NullToken --> STRK20["STRK20"]
    STRK20 --> Shadow["Starknet Shadow Account"]
```

## Market creation and liquidity

```mermaid
sequenceDiagram
    actor Creator
    actor LP as Liquidity provider
    participant App as Nullpools app
    participant Factory as Pool factory
    participant Registry as Market registry
    participant V4 as Uniswap v4
    participant Hook as Programmable Hook

    Creator->>App: Choose compatible token pair
    App->>Factory: Create pool with parameters
    Factory->>Registry: Register pool identity and configuration
    Factory->>V4: Initialize pool
    V4->>Hook: Attach pool execution logic
    LP->>App: Select pool and liquidity position
    App->>V4: Add liquidity
    V4-->>Registry: Update pool liquidity state
    Registry-->>App: Return market and position data
```

## Route comparison and execution

```mermaid
flowchart LR
    Trade["Pair, amount, and execution preferences"] --> Quotes["Collect route quotes"]
    Quotes --> A["Nullpools Pools"]
    Quotes --> B["KyberSwap"]
    Quotes --> C["Matcha"]
    Quotes --> D["Meteora DLMM"]
    Quotes --> E["Orca Whirlpools"]
    Quotes --> F["Raydium AMM / CLMM"]
    A --> Compare["Compare expected output, fees, price impact, and requirements"]
    B --> Compare
    C --> Compare
    D --> Compare
    E --> Compare
    F --> Compare
    Compare --> Select["Select an executable route"]
    Select --> Approve["Wallet approval"]
    Approve --> Submit["Submit route transaction"]
    Submit --> Result["Transaction result"]
```

## Shielded settlement and account mapping

```mermaid
sequenceDiagram
    actor User
    participant EVM as EVM wallet and vault
    participant LZ as LayerZero V2
    participant OApp as Starknet OApp
    participant Token as Backed NullToken
    participant STRK20 as STRK20 privacy pool
    participant Shadow as Starknet Shadow Account

    User->>EVM: Map wallet to Shadow Account
    User->>EVM: Authorize a deposit or selected route
    EVM->>LZ: Send authenticated settlement message
    LZ->>OApp: Deliver message
    OApp->>OApp: Check peer, asset, recipient, and replay state
    OApp->>Token: Create backed token representation
    User->>STRK20: Authorize screened private-note credit
    Token->>STRK20: Deposit backed representation
    STRK20->>Shadow: Credit private note
    Shadow-->>User: Update shielded account view
```

## Privacy and security components

- **Shadow account mapping:** an EVM wallet maps to a distinct Starknet privacy account.
- **Private notes:** STRK20 tracks shielded value with commitments, proofs, and nullifiers.
- **Backed representations:** public NullTokens map to configured assets and redemption rules.
- **Authenticated messaging:** LayerZero V2 transports cross-chain operations between configured peers.
- **Public routing:** Uniswap v4, KyberSwap, and Matcha execute against public transaction and pool state.
- **Quantum-resistant research:** long-term work explores post-quantum signatures and identity design.

The `nullpools-zk-research` repository contains earlier Circom circuit research. STRK20 and Starknet Shadow Accounts define the shielded-account architecture documented here.

## Related repositories

- [Web application](https://github.com/nullpoolscom/nullpools-web)
- [API service](https://github.com/nullpoolscom/nullpools-api): RPC proxy (public RPCs; Solana uses Helius), swap quotes, asset registration, privacy accounts and the STRK20 credit worker
- [API client contracts](https://github.com/nullpoolscom/nullpools-api-client)
- [EVM contracts](https://github.com/nullpoolscom/nullpools-evm)
- [Starknet contracts](https://github.com/nullpoolscom/nullpools-starknet)
- [ZK research](https://github.com/nullpoolscom/nullpools-zk-research)

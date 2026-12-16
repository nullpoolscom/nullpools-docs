# Nullpools documentation

Nullpools is a set of shadow swap pools on EVM chains. Accounts are ML-DSA (FIPS 204) keys. One shared, ownerless vault per chain holds the funds. Permissionless relayers submit signed orders. A Starknet ledger is an optional public mailbox for those orders.

The user-facing documentation lives in the web app at `/docs`. This folder holds the technical notes.

| File | Contents |
| --- | --- |
| [GUIDE.md](GUIDE.md) | Using the app |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components and trust assumptions |
| [VAULT_PLAN.md](VAULT_PLAN.md) | Design notes for the vault |
| [STARKNET_LEDGER.md](STARKNET_LEDGER.md) | The Cairo ledger |
| [CHAINS.md](CHAINS.md) | Supported chains |
| [GO_LIVE.md](GO_LIVE.md) | Checklist before real funds |
| [SECURITY.md](SECURITY.md) | Reporting vulnerabilities |

The contracts are not audited by a third party and are not on mainnet yet.

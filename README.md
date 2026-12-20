# Nullpools documentation

Nullpools is a set of shadow swap pools on EVM chains, and it is post-quantum first. Accounts are ML-DSA (FIPS 204) keys made from 24 recovery words and kept encrypted in the browser, not wallets. An account is funded by a direct deposit (your wallet is linked to it on-chain) or by the private route (funds arrive from a one-time wallet, so nothing links the account to your wallet). One shared, ownerless vault per chain holds the funds. Permissionless relayers submit signed orders. A Starknet ledger is an optional public mailbox for those orders.

The user-facing documentation lives in the web app at `/docs`. This folder holds the technical notes. The API description (OpenAPI 3.1) is published at <https://nullpools.com/openapi.yaml>, and the typed clients are on npm as [`@nullpools/api-client-react`](https://www.npmjs.com/package/@nullpools/api-client-react) and [`@nullpools/api-zod`](https://www.npmjs.com/package/@nullpools/api-zod).

| File | Contents |
| --- | --- |
| [GUIDE.md](GUIDE.md) | Using the app |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components and trust assumptions |
| [VAULT_PLAN.md](VAULT_PLAN.md) | Design notes for the vault |
| [VAULT_V2.md](VAULT_V2.md) | Vault v2: changes, addresses and status |
| [STARKNET_LEDGER.md](STARKNET_LEDGER.md) | The Cairo ledger |
| [CHAINS.md](CHAINS.md) | Supported chains |
| [GO_LIVE.md](GO_LIVE.md) | Checklist before real funds |
| [SECURITY.md](SECURITY.md) | Reporting vulnerabilities |

*contract not audited yet, try with small amounts first*

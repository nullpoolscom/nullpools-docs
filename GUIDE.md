# Nullpools guide: accounts, ML-DSA, every feature, relayers and liquidity

Plain-language reference for people using the exchange, running a relayer, or reading the design.
Live on Robinhood Chain, BNB Chain and Ethereum (vault) and Starknet mainnet (ledger). *contract not audited yet, try with small amounts first*

## 1. The pieces

| Piece | What it is | Holds funds? |
| --- | --- | --- |
| **Shadow account** | A post-quantum ML-DSA key made from your 24 recovery words. Its ID is your address inside the vault. | No (it is a key) |
| **Vault** | One shared contract per EVM chain. No owner, no upgrade key, no pause. Keeps a balance per account and token. | Yes |
| **Relayer** | Anyone running the relayer program. Sends your signed order to the vault and pays gas, in return for the fee you signed. | No |
| **Starknet ledger** | A small Starknet contract where signed orders can be posted so any relayer can read them. | No |
| **Web app (`/app`)** | Makes your key, signs orders in the browser, shows balances. | No |

Money moves in only one place: the vault. Everything else carries instructions.

## 2. ML-DSA in plain words

ML-DSA (FIPS 204) is a signature scheme that is designed to stay safe against quantum computers. Nullpools uses the ML-DSA-44 size.

1. **24 words → seed.** Your recovery words are a standard BIP39 phrase. They encode a 32-byte seed.
2. **Seed → key pair.** The seed makes a private signing key and a public key (1,312 bytes). The private key never leaves your browser.
3. **Public key → account ID.** The vault does not store your public key up front. Your account ID is the hash of a prepared form of it (a 20,545-byte blob). Nobody can claim someone else's ID, because the ID is the blob's own hash.
4. **Signing.** To withdraw or swap, the browser signs a digest of the exact order with the private key. The signature is 2,420 bytes.
5. **Checking.** The vault re-computes the digest from the order it receives and verifies the signature on chain with an ML-DSA verifier contract. If anything in the order was changed, the check fails.

What is locked into each signature: chain, vault address, token, amount, destination (or swap route and minimum output), relayer fee, nonce and deadline. A relayer cannot redirect a withdrawal or raise its fee.

Cost: the first action on a chain also registers your key, about 5.8M gas. Later actions are about 1.3M gas. That is why the fee is chosen by you and signed, not a flat percentage.

Limits to be honest about:
- The chain, the tokens and Uniswap stay classical. Balances in the vault are public. This is "ML-DSA-authorized pseudonymous accounts", not "untraceable" and not "quantum-proof funds".
- The verifier is vendored research code from an open-source project.
- Token issuers with blacklists (such as USDC or USDT) can freeze the vault address.

## 3. Feature flows (user view)

### 3.1 Create your account
1. Open `/app`, press **Create account**.
2. Turn off Wi-Fi and mobile data. The page is already loaded, so it keeps working. The button unlocks when the device is offline (a "continue online" link exists but is less safe).
3. **Generate my words**, write all 24 on paper, then type the three random words the page asks for.
4. Choose a passphrase (8+ characters). It encrypts the key in this browser.
5. Turn the internet back on. You now have an account ID.

### 3.2 Unlock, lock, restore
- Unlock with the passphrase. The account locks itself after 15 idle minutes.
- New browser or lost data: **Restore from words**. The page shows the account ID the words produce before saving. Check it matches.
- Lost words means lost funds. Nobody can recover them.

### 3.3 Deposit
There are two ways to fund an account. Pick by what you want to hide.

**Direct deposit.** The simplest path, and the only step that needs an EVM wallet. The `Deposited` event records your wallet next to your account, so the two are linked on-chain.
1. Unlock your account. The destination is the unlocked account's ID.
2. Choose chain, token, amount. Connect a wallet, approve (ERC-20 only), deposit.
3. The vault credits the account. The wallet has no rights over the balance afterwards.

**Private route.** Funds go through an exchange route and arrive from a one-time wallet derived from your account seed, so nothing on-chain links your account to your wallet.
1. Open the private route in the app and choose the asset and amount. The app shows the quote first.
2. Send the asset to the exchange deposit address the app gives you.
3. The route pays out to the one-time wallet and the app sweeps it into the vault, crediting your account. You can leave and resume; if something fails, use Recover funds.

An exchange sees the amounts and addresses it handles, and it charges its own fees, so a private deposit costs more and takes minutes. Plain transfers to the vault address do not work: native ETH is rejected and ERC-20 tokens would be stuck without credit. Always use the app or call `deposit(account, token, amount)`.

### 3.4 Swap
1. Choose sell and buy tokens and an amount. **Get quote** (valid about 25 seconds).
2. Pick slippage (0.3%, 0.5%, 1%). The relayer fee is the network gas of the order with a 20% margin plus 0.2% of the sold amount (a flat 0.25% for a token with no market price), signed into your order; the vault never accepts more than 1%.
3. Pick how to send it: to the relayer feed or execute it yourself (EVM wallet, your gas).
4. The sidebar shows what you are signing. Press **Sign**.
5. The vault swaps through the route you signed, measures what it received, rejects it below your minimum, and credits the result to your vault balance.

### 3.5 Withdraw
1. Token, amount, destination (any address) and fee.
2. Review in the sidebar, **Sign**.
3. The vault pays the destination. The relayer's fee is taken from your balance on top of the amount.

### 3.6 Orders and cancel
Orders expire after one hour. **Cancel on chain** (EVM wallet) or **Cancel on ledger** (Starknet wallet) burns the nonce so the order can never run.

### 3.7 Self-relay
If no relayer picks your order up, execute it yourself from your own wallet. Nobody can stop you from doing this.

## 4. Running a relayer

Anyone can. You earn the fee that users sign into their orders, minus gas. Fees are paid in the same transaction.

There are two ways. **By hand:** open the Feed in the app, connect a wallet with gas on that chain and press Execute on an order that pays more than its gas. The page dry-runs it first and shows the real gas, and nothing is sent if another relayer got there first. No server and no setup file. **With the bot:** the program below, which does the same on its own, around the clock.

**You need for the bot**
- A machine that stays on 24/7 (Node 22, or Docker).
- A **fresh wallet** used only for this. Put only gas money in it.
- Native gas on every chain you serve.

**Setup**
```
git clone https://github.com/nullpoolscom/nullpools-relayer && cd nullpools-relayer
cp .env.example .env
# fill RELAYER_PRIVATE_KEY, CHAINS, VAULT_ADDRESS, API_URL
pnpm install
set -a; . ./.env; set +a
pnpm start
```
Or `docker build -t nullpools-relayer . && docker run -d --restart unless-stopped --env-file .env nullpools-relayer`.

**Settings**
| Variable | Meaning |
| --- | --- |
| `RELAYER_PRIVATE_KEY` | The wallet key. It stays on your server and is never entered on a website. |
| `CHAINS` | Comma list of chain ids from `docs/CHAINS.md`, for example `base,ethereum,arbitrum,optimism`. All RPCs are public endpoints. |
| `VAULT_ADDRESS` | The vault address (the same on every chain). |
| `API_URL` | The order feed API. |
| `POLL_SECONDS` | How often to look for orders (default 5). |
| `RPC_URL_<chainId>` | Use your own RPC for a chain (public RPCs are the default). |
| `TOKEN_MIN_FEE` | Optional. JSON of a fixed smallest fee per ERC-20, for example `{"0xToken":"50000"}`, instead of market pricing. |
| `ACCEPT_UNPRICED_TOKENS` | Optional. `1` also takes orders paid in a token with no market price. You carry the gas risk. |
| `LEDGER_ADDRESS`, `STARKNET_RPC_URL`, `LEDGER_LOOKBACK_BLOCKS` | Optional. Also read orders from the Starknet ledger (read only, no Starknet wallet needed). |

**What the relayer does with each order**
1. Skips orders that are expired, reserved for another relayer, already executed, or cancelled.
2. Verifies the ML-DSA signature itself when it reads from the ledger.
3. Simulates the transaction. Skips it if it would fail.
4. Sends it only if the fee covers the gas cost (estimate plus 20%). An ERC-20 fee is priced from DexScreener and GeckoTerminal; a token with no market price is skipped unless `ACCEPT_UNPRICED_TOKENS=1`, and a price service that does not answer only delays the order to the next poll.

**Rules of thumb**
- It never signs for users, never holds user funds, and cannot change an order.
- If your gas runs out on a chain, it stops serving that chain. Top it up.
- Read the logs. An order that keeps being skipped usually has a fee that is too small for current gas.
- Risks: other relayers can race you for the same order on chains with a public mempool, and your IP address is visible to the RPC and the feed.

## 5. Markets and liquidity

Any token pair can have one market per chain. A market is a constant-product pool (full range, like Uniswap v2) held inside the vault. There is no oracle: the price follows trades, and arbitrage keeps it near the real market where one exists.

- **Create market:** a signed order. You deposit both tokens from your vault balance and the ratio sets the starting price. The first creator earns 10% of that pool's swap fees. 1,000 shares are locked forever.
- **Add liquidity:** a signed order. It takes both tokens at the pool's current ratio (at most the caps you sign) and gives you shares, with a minimum share count you sign.
- **Remove liquidity:** a signed order that burns shares and credits both tokens back to your vault balance. The relayer fee is taken out of what you receive.
- **Swap through a pool:** a signed order. The fee is 1% of the gross output: 10% to the creator, 20% to the treasury address fixed at deployment, 70% stays in the pool for liquidity providers.
- **Claim fees:** the market creator moves unclaimed creator fees into their balance with a signed order. Anyone can send the treasury's fees to the treasury address.
- Same rules as every other action: signed with ML-DSA, run by any relayer, each with its own transaction hash.

Risks: a market you create starts at the price you set, so a wrong price loses you money to traders. Liquidity providers carry price risk, the vault does not set prices, and tokens with transfer fees or rebasing are not supported.

## 6. Troubleshooting

| Problem | Likely cause |
| --- | --- |
| "Create or unlock your account first" | The deposit goes to the unlocked account. Unlock it. |
| Order never executes | No relayer is running, or the fee is too small for the gas. Raise the fee or execute it yourself. |
| Quote expired | Quotes last about 25 seconds. Ask again. |
| Balances say offline | The device is offline. They load again after reconnecting. |
| Restore shows a different ID | A word was mistyped. Do not save it. Retype it. |

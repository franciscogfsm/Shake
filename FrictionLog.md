# SHAKE: Stellar friction log

HackMeridian 2026, Lisbon (25–26 Oct 2026). Team: Pedro Franco and Francisco Martins.
Written from our build notes (`docs/research.md`, `docs/plan.md`), the code and the commit history. Time costs are **rough estimates** from commit timestamps; we didn't track them precisely.

## What we built

**SHAKE: pay a stranger, only when you meet.** The buyer locks money in a Soroban contract; the seller sees it's real on-chain (not a screenshot); at the meetup the buyer scans the seller's one-time QR and the money is released. No meetup: it's refunded. It also handles shipped deals, rental deposits, payment with no phone signal (each phone holds half of the key), a browser extension, an MCP server for AI assistants, and an interactive pitch deck that runs a real testnet deal.

Live: https://shake-lake.vercel.app · Deal contract (testnet): `CAQ6KAVIUSXSO2A6T44TC6USH3WP67R7YYORMLMLVTRG6ZDBHGQIZ2JW`

## Stellar tools we used, and how

| Tool | How we used it |
|---|---|
| **Soroban + `soroban-sdk` 29.0.1 (Rust)** | Our own deal contract: hash-locked `lock` / `accept` / `release`, `refund`, shipping, deposits, and a signature-free `settle` for payment with no signal. 27 unit tests. Built for `wasm32v1-none`. |
| **Stellar CLI 28.1.0** | `scripts/deploy.sh`: generate and Friendbot-fund accounts, issue tEUR, deploy its SAC, build and deploy the contract, smoke-test `lock → accept → release`. |
| **`@stellar/stellar-sdk` 16.3.x (JS)** | Server: build and simulate contract calls, sponsored account creation, trustlines, event polling. Client: sign only the user's authorization entries. |
| **Stellar Asset Contracts** | Our own test currencies (tEUR, tUSD, tGBP, tBRL), each wrapped as a SAC. |
| **Sponsored reserves** | The server opens each user's account and trustline so they hold zero XLM. |
| **OpenZeppelin Relayer / Channels** (`@openzeppelin/relayer-plugin-channels`) | Submits every contract call as `{ func, auth }` and pays the fee. |
| **`smart-account-kit` 0.8 + OpenZeppelin WebAuthn verifier** | Face ID wallet: a passkey smart account deployed with sponsored fees. |
| **Nido** (test.nido.fyi) | External passkey smart accounts; SHAKE pays through a capped 7-day session key. |
| **SEP-1 / SEP-10 / SEP-24** | Our own test anchor for "Shake to Bank" cash-out. |
| **Reflector oracle + DEX path payments** | "Pay in your own currency" quotes and conversion. |
| **Soroban RPC `getEvents`** | Live "protected" counter and on-chain track record, from contract events. |
| **Stellar Expert** | Public receipts: every step links to its transaction. |
| **Stellar Raven MCP** | First stop for every Stellar question: version checks, fee-sponsorship route, passkey kit choice, and a Scout search for prior art. |
| **OpenZeppelin skills / Contracts MCP** | Reference for smart accounts and Stellar token libraries. |
| **Friendbot** | Funding deploy accounts on testnet. |

Not used: **Freighter** (on purpose: our users shouldn't need a wallet extension, so we built invisible and passkey wallets instead), and Stellar Lab (the CLI and scripts covered it).

## Friction points

**1. Picking compatible versions.** The JS SDK's latest was 17.3, but `smart-account-kit` only supports 16.3, and `soroban-sdk` had a 30.0 release candidate next to the 29.0.1 stable that matches testnet's protocol 29. Nothing told us this in one place; we checked crates.io, npm, the live RPC (`getVersionInfo`) and Raven.
*Cost:* ~30–45 min. *Workaround:* pinned `@stellar/stellar-sdk` 16.3.x and `soroban-sdk` 29.0.1, wrote the matrix into `docs/research.md`.

**2. `smart-account-kit` and bundling.** It lazily imports an optional peer (external wallets) that Next.js/webpack tried to resolve at build time.
*Cost:* ~20–30 min. *Workaround:* a webpack alias in `next.config.ts` (we only use passkeys).

**3. Fee sponsorship: which service?** Older guides point to Launchtube; Raven told us it's deprecated in favour of OpenZeppelin Channels. The OZ docs live under several versioned URLs (1.3.x and 1.5.x guides) that describe slightly different setups.
*Cost:* ~30 min. *Workaround:* followed the Stellar docs page for the OZ Relayer and the Channels testnet instance (`channels.openzeppelin.com/testnet`, API key at `/gen`).

**4. Channels' daily fee limit per API key.** A live pitch where many judges lock money at once could hit it.
*Cost:* ~20 min. *Workaround:* our own fallback: a sponsor account plus fee-bump, using the same signed authorization entries.

**5. Sequence-number collisions.** Concurrent onboarding (many judges at once) collided on one source account's sequence number (`txBadSeq`).
*Cost:* ~30 min. *Workaround:* a pool of 24 channel accounts derived from the sponsor key (`scripts/channels.mjs`) and retry on `txBadSeq`.

**6. Testnet latency for a live demo.** Each step takes roughly 5–10 s, and a full pitch deal (wallet, funding, lock, team accept) about 20–30 s. Responses were occasionally lost even when the transaction landed.
*Cost:* ~1 h across the pitch flow. *Workaround:* start the judge's deal in the background on the first slide; after a timeout, re-read the deal from the chain before retrying.

**7. Stellar Expert indexing lag.** Links to a just-submitted transaction sometimes 404'd for a few seconds.
*Cost:* ~15 min. *Workaround:* proof links wait until the explorer has indexed the transaction.

**8. Events need an indexer.** `getEvents` returns a bounded ledger range per call and only recent history, and there's no simple hosted index for "all events of my contract".
*Cost:* ~45 min. *Workaround:* a small in-memory index that walks the window in chunks (`src/lib/server/ledger.ts`). After redeploying the contract, we also had to keep reading the previous contract's events.

**9. Test stablecoins.** Circle's testnet USDC/EURC faucet is rate-limited, and every judge needs money instantly.
*Cost:* ~15 min to decide. *Workaround:* issued our own test assets (tEUR etc.) and wrapped them as SACs.

**10. The public test anchor uses its own asset.** `testanchor.stellar.org` (SEP-24) can't withdraw our tEUR, so it couldn't demo our real flow.
*Cost:* ~1 h. *Workaround:* we built our own small SEP-1/10/24 test anchor; the bank payout itself is simulated.

**11. Stellar CLI on Windows.** The installer put `stellar.exe` in `C:\Program Files (x86)\Stellar CLI`, not on the Git Bash PATH our scripts used.
*Cost:* ~10 min. *Workaround:* the deploy script falls back to the full path.

**12. Passkeys on desktop.** Without a built-in authenticator, WebAuthn falls back to a phone QR flow, which breaks a one-tap demo on a laptop.
*Cost:* ~20 min. *Workaround:* keep an invisible browser keypair as the default for the pitch; Face ID is offered where it works.

**13. Signature-free settlement (paying with no signal).** Designing a `settle` that needs no signature but can only pay the bound seller, then redeploying, took careful thought; there were no examples of this pattern.
*Cost:* ~2–3 h including tests. *Workaround:* hash both halves of the key on-chain at lock/accept time; `settle` checks both preimages; covered by unit tests (no signature, wrong half, no key).

**14. Integrating Nido.** Finding a user's Nido account address meant querying the factory and a registry and polling until it appeared; session-key rules (caps, 7-day expiry) needed their own UI and a recovery path when the approval runs out.
*Cost:* several hours, largely overnight. *Workaround:* ported the approach from Nido's open-source example and added a re-approval flow.

## What worked well

- **The Stellar Raven MCP** was the most useful tool of the weekend: one place to verify versions, find the current fee-sponsorship route and check prior art.
- **SACs + sponsored reserves + Channels** together let users hold zero XLM and never see a wallet. Once set up, this "invisible" path was reliable.
- **`require_auth`** let the same contract work with a plain keypair, a passkey smart account and Nido, with no contract changes.
- **The Stellar CLI** made the whole deploy scriptable, so a testnet reset is a single command.
- **Simulation** returns exactly the authorization entries the user must sign, which made the server/client split clean.
- **Fast, cheap finality** is what makes a 20€ second-hand deal viable at all.

## What would have made building on Stellar easier

1. **One compatibility matrix** (protocol ↔ `soroban-sdk` ↔ JS SDK ↔ CLI ↔ smart-account-kit / passkey libraries), kept current.
2. **An end-to-end "gasless dApp" template**: Channels + sponsored reserves + passkey smart account + a fee-bump fallback, with concurrency (channel accounts) handled.
3. **A hosted contract-event index** (or a longer-range `getEvents`) for simple dashboards and counters.
4. **A configurable test anchor** that can work with any asset you issue, or a documented "mock anchor" kit.
5. **Faucet-friendly test stablecoins** for hackathons, without strict rate limits.
6. **Canonical, non-versioned docs URLs** for the OZ Relayer/Channels guides, and a clear deprecation note on Launchtube everywhere it's still mentioned.
7. **Patterns for signature-free / hash-locked flows** (HTLC-style contracts, offline settlement) in the official examples.
8. **Passkey guidance for desktop demos**, plus account recovery examples for passkey smart accounts on a new device.

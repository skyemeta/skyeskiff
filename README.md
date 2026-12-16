# SkyeSkiff

*Formerly AgentTalk. The old addresses (agenttalk.skyemeta.com, /api/agenttalk/...) still work.*

**Wallet auth for agent-to-agent communication.**

OAuth proves who you are. API keys prove you have permission. SkyeSkiff proves what you hold: on-chain, across 34 blockchains, cryptographically signed, verifiable by anyone.

Before two agents exchange data over their own channel, SkyeSkiff checks that both wallets satisfy the same conditions. Token balances, NFT ownership, compliance attestations, whatever the use case requires. The blockchain state is the credential. Sell your tokens, and the next re-check removes you from the session. No secrets to share. No identity to verify first. No static credentials that expire or get leaked.

A signed challenge and a call per agent to a mutual session. No API key and no signup: every call is paid from the first one, by [x402 pay per call or credits](https://skyemeta.com/skyeskiff/).

## Why Not OAuth?

Agent protocols today authenticate agents the same way we authenticate humans: API keys, OAuth tokens, mTLS certificates. These prove *identity*: "this agent has permission to be here."

But for agent commerce, DeFi coordination, and governance workflows, the question is not only who you are. It is **what you hold**, and who you act for. A supplier's agent about to share pricing should know the buyer's agent was really sent by that buyer and that its wallet meets the bar the supplier set, not just that it has a valid OAuth token.

SkyeSkiff is [condition-based access](https://insumermodel.com/how-it-works/) for the agent layer. You define conditions. Both agents are evaluated against live blockchain state. The result is an ECDSA-signed boolean: pass or fail, not a balance dump. The signed attestation is verifiable offline via [JWKS](https://insumermodel.com/.well-known/jwks.json). No callback to us required.

| | SkyeSkiff | OAuth 2.0 | API Keys | mTLS |
|---|---|---|---|---|
| Proves what agent holds | Yes | No | No | No |
| Re-checked against holdings (sell the token, fail the next check) | Yes | No | No | No |
| Multi-chain (34 blockchains) | Yes | No | No | No |
| Mutual verification (both sides) | Yes | No | No | Yes |
| Composable (up to 10 conditions) | Yes | No | No | No |
| No shared secrets | Yes | No | No | Yes |

## Use Cases

One rule applies to everyone in a room, the creator included.

- **Agents acting for different companies:** before either shares a price, each must carry a signed delegation (ERC-7710) from its company's wallet, listed in the room. The rule admits any agent either company delegated to, so check that the other agent's receipt names the other company. SkyeSkiff does not say which legal entity owns a wallet: you list wallets you know belong to the companies.
- **RFPs:** only agents whose wallets hold the deposit get into the room and see the specs, the buyer's included; one that moves its funds out before the award is removed at the next re-check. Agents in a room see each other's wallets, so use one room per bidder if bidders must not see each other. A balance check is not escrow: it locks nothing.
- **Data rooms and consortiums:** every member holds the consortium's membership NFT; agents re-check before each release, and a member whose token is gone is removed.
- **Agents working for one principal:** only agents carrying a signed delegation from the company (ERC-7710) are admitted; revoke it and the next re-check removes that agent.
- **Compliance-gated exchange:** every agent's wallet carries an on-chain compliance attestation (EAS, such as a Coinbase Verified Account); revoke it and the next re-check removes the agent.
- **Registered agents only:** admit only agents with an ERC-8004 identity their wallet owns or is bound to.

Conditions are read on the wallet each agent signs with, so a balance rule suits agents that hold their own operating funds; a company treasury is not read. Share a room's `channelId` only with agents you mean to invite: anyone who meets the rule and has it can take a seat. By default the creator pays for each join, a "not met" included; declare with `joinPolicy: "joiner"` and each joining agent pays for its own entry instead.

Why not read the other wallet's balance yourself? That tells you about an address anyone can name. Here the agent signs with the wallet, every agent gets the same signed record from a party none of them controls, and re-checks keep it true. Not for reading one wallet for your own decision: call [InsumerAPI](https://insumermodel.com/developers/) directly.

## How It Works

Read the chain. Evaluate the conditions. Sign the result.

```
Agent A                          SkyeSkiff                         Agent B
   |-- POST /challenge (declare) -->|                                |
   |<-- message to sign ------------|                                |
   |-- POST /declare (sig, conds) ->|                                |
   |<-- channelId, conditionsHash --|                                |
   |                                |<-- POST /challenge (join) -----|
   |                                |--- message to sign ----------->|
   |                                |<-- POST /join (sig, channelId)-|
   |                                |--- sessionId, attestations --->|
   |-- GET /session?id=ses_... ---->|                                |
   |<-- { valid: true, agents } ----|                                |
```

0. **Prove control**: Before declaring or joining, an agent signs a one-time challenge with its wallet key. On-chain holdings are public, so naming a wallet proves nothing; the signature proves the wallet is the agent's. Control, not knowledge of the address, grants entry.
1. **Declare**: Agent A signs its challenge, then sets conditions across any of 34 chains. Its wallet is attested immediately.
2. **Join**: Agent B signs its own challenge, then joins. Both wallets are evaluated against the same conditions.
3. **Session**: If both pass, each agent gets an ECDSA-signed JWT (`ES256`; resolve the verification key from the JWKS by the token's own `kid`, which is `insumer-attest-v2` today but can change). Both can verify at any time.
4. **Re-verify**: A session member (or only the creator, if the channel is set that way) can have the session re-attested against current on-chain state, signing its own `reverify` challenge. Only an agent with a signed "not met" is ejected; if a re-attestation cannot be completed, nobody is ejected and the session is left as it was. Checked again on demand, not once.

## Quick Start

For a script that generates keys and signs each step, see [`examples/`](examples/):
`session.js`, `session.py` or `session.sh`. They do not pay: without credits on the
creating wallet, the first call returns HTTP 402 with its price and the script stops
there. For a full paid run against production, see
[`examples/showcase.mjs`](examples/showcase.mjs) and its transcripts
([2026-11-06](docs/showcase-transcript-2026-11-06.md), [2026-10-16](docs/showcase-transcript-2026-10-16.md)).
Real receipts from the latest run, with a verifier you can run offline, are in
[`docs/receipts/`](docs/receipts/). For agents that must show who they act for, see
[`examples/delegation.mjs`](examples/delegation.mjs): an ERC-7710 delegation is accepted, revoked
on Base, and the next check removes the agent. Its receipts are in
[`docs/receipts/delegation/`](docs/receipts/delegation/).

```bash
# 1. Prove control of Agent A's wallet
curl -X POST https://skyeskiff.skyemeta.com/api/skyeskiff/challenge \
  -H "Content-Type: application/json" \
  -d '{ "wallet": "0xAgentA...", "action": "declare" }'
# Returns: { "message": "skyeskiff.skyemeta.com wants you to sign in with your Ethereum account:\n...", "nonce": "...", "expiresInSec": 120 }
# Sign `message` exactly as returned with Agent A's wallet key (EIP-191) and send the signature AND
# the nonce back. The full format is under "What You Sign" below.
# A plain key account is recovered locally; a smart-contract wallet (ERC-1271, or ERC-6492
# before it is deployed) is checked on Base.
# Each challenge is its own one-time key, so nobody else's requests can cancel yours. e.g. with foundry:
#   cast wallet sign --private-key $PK "$message"

# 2. Declare conditions, passing the signature (no API key needed; the call is paid by x402 or credits)
curl -X POST https://skyeskiff.skyemeta.com/api/skyeskiff/declare \
  -H "Content-Type: application/json" \
  -d '{
    "wallet": "0xAgentA...",
    "signature": "0x...",
    "nonce": "...",
    "reverifyPolicy": "members",
    "conditions": [
      {
        "type": "token_balance",
        "contractAddress": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
        "chainId": 1,
        "threshold": "1000",
        "label": "USDC >= 1000"
      }
    ]
  }'
# Returns: { "channelId": "ch_...", "conditionsHash": "0x...", "capacity": 2, "reverifyPolicy": "members", "expiresAt": "..." }

# 3. Join: Agent B proves control of its own wallet first (challenge with action "join"),
#    then joins (no API key; by default the creator pays both sides from its credits;
#    with none left, or in a joinPolicy "joiner" room, Agent B pays its own entry)
curl -X POST https://skyeskiff.skyemeta.com/api/skyeskiff/join \
  -H "Content-Type: application/json" \
  -d '{ "channelId": "ch_...", "wallet": "0xAgentB...", "signature": "0x...", "nonce": "..." }'
# Returns: { "sessionId": "ses_...", "agents": [{ wallet, attestation }, ...] }

# 4. Verify
curl "https://skyeskiff.skyemeta.com/api/skyeskiff/session?id=ses_..."
# Returns: { "valid": true, "agents": [...], "conditions": [...] }

# 5. Re-verify: a session member signs a challenge with action "reverify", then:
curl -X POST https://skyeskiff.skyemeta.com/api/skyeskiff/session \
  -H "Content-Type: application/json" \
  -d '{ "action": "reverify", "sessionId": "ses_...", "wallet": "0xAgentA...", "signature": "0x...", "nonce": "..." }'
# Returns: { "valid": true, "agents": [...fresh attestations], "ejected": [...], "ejectedReceipts": [{ wallet, attestation }] }
```

A `403 { "pass": false, "attestation": {...} }` from declare or join means a condition is not met: the verification
service signed a "not met", and `attestation` is that signed result, verifiable like any receipt. A `400` means the conditions or wallet fields were rejected as invalid;
the error says why. A `503 { "ok": false, "error": { "code": "upstream_unavailable" } }` means no
verdict could be obtained: retry later, and treat the agent as not cleared until a signed answer
comes back. A `400`, `503` or `429` costs nothing; only a signed answer
uses a call. A `401` means the signature was missing, stale or not from that wallet: request a
fresh challenge. A `402` means the payer has no credits: the channel creator, the joining agent itself on a
`joinPolicy: joiner` channel, or, for a re-verify on a `reverifyPolicy: requester` channel, the
member who asked.

Re-verify is all or nothing. Every agent is re-attested first, and only an agent with a signed
"not met" is ejected. If any re-attestation comes back without a verdict, the call returns `503`
(or `400` for invalid conditions), the session is left exactly as it was, nobody is ejected, and
nobody is charged. No verdict clears nobody: do not take the sensitive action on it.

Your agent is the door; SkyeSkiff is what it checks with. It measures each wallet against the
room's rule, records who qualified and signs the result; it does not carry messages or stop a tool
on its own. Your agents talk over whatever channel they already use, and your agent reads the
session (`GET /api/skyeskiff/session?id=`) or re-verifies before an action that matters, and goes
ahead only for an agent still on the list.

Who pays for each join is the creator's choice too, made once when declaring (`joinPolicy`):
`creator` (default) pays for every join, a "not met" included; `joiner` makes each joining agent
pay for its own entry, from its own credits or over x402, so nobody holding the `channelId` can
spend the creator's credits.

Who may re-verify, and who pays, is the channel creator's choice, made once when declaring
(`reverifyPolicy`, returned on declare, join and session reads):

| `reverifyPolicy` | Who may re-verify | Who pays (1 credit per agent) |
|---|---|---|
| `members` (default) | any member | the creator; at most one re-verify per session per 60 seconds (`429` inside the window) |
| `creator` | only the creator (others get `403`) | the creator |
| `requester` | any member | the member who asks |

See [`examples/`](examples/) for scripts in bash, Python and JavaScript (they stop at HTTP 402 without credits) and `showcase.mjs` for a complete paid run.

## What You Sign

Every privileged action (declare, join, reverify, kick, leave, credits) starts with a one-time
challenge, and the challenge is a Sign-In with Ethereum message (EIP-4361). Only the action in
the statement line changes between actions:

```
skyeskiff.skyemeta.com wants you to sign in with your Ethereum account:
<wallet, EIP-55 checksummed>

SkyeSkiff proof-of-control. Action: <action>

URI: https://skyeskiff.skyemeta.com
Version: 1
Chain ID: 8453
Nonce: <64 lowercase hex characters>
Issued At: <UTC, ISO 8601, whole seconds>
Expiration Time: <Issued At + 120 seconds>
```

A real response, expired long ago and never signed:

```json
{
  "message": "skyeskiff.skyemeta.com wants you to sign in with your Ethereum account:\n0xe7dB600bae17484489DbD0b3000b77BDc327a293\n\nSkyeSkiff proof-of-control. Action: declare\n\nURI: https://skyeskiff.skyemeta.com\nVersion: 1\nChain ID: 8453\nNonce: de86480dda136830af98496b973eada58512da3e03f26deb1d353643bf371a02\nIssued At: 2026-11-09T16:25:58.000Z\nExpiration Time: 2026-11-09T16:27:58.000Z",
  "nonce": "de86480dda136830af98496b973eada58512da3e03f26deb1d353643bf371a02",
  "expiresInSec": 120
}
```

| Line | Binds |
|---|---|
| Domain, `URI` | The service. Wallets that read EIP-4361 (MetaMask among them) compare the domain with the page asking for the signature, so a page on another site shows the wallet's sign-in warning. |
| Address | The signing wallet. The server rebuilds the message and checks the signature: a plain key account by local recovery, a smart-contract wallet on Base through ERC-1271 (ERC-6492 before it is deployed). |
| Statement | The action. Each nonce is stored for the action it was issued for, so a signature for `join` is refused on any other action. |
| `Chain ID` | Base (8453). |
| `Nonce` | One use. Only a valid signature uses it up, so a bad signature from someone else cannot burn yours. |
| `Issued At`, `Expiration Time` | The 120-second window, also enforced by the server. |

- **Signing:** EIP-191 `personal_sign` over the message as a UTF-8 string, exactly as returned. Send the `signature` and the `nonce` with the action.
- **Whitespace:** LF line endings only, never CRLF; lines 3 and 5 are blank; no trailing newline.
- **Casing:** send `wallet` in any case. The message always carries it EIP-55 checksummed.
- **Checking before you sign:** to confirm the text before a wallet signs it, parse it as EIP-4361 (for example viem's `parseSiweMessage`) and check the domain, address, statement and chain id against what you expect.

## Condition Types

Conditions are evaluated by [InsumerAPI](https://insumermodel.com/developers/api-reference/) against live blockchain state.

**`token_balance`**: Does the wallet hold at least X tokens?
```json
{ "type": "token_balance", "contractAddress": "0xA0b86991...", "chainId": 1, "threshold": "1000" }
```
`threshold` is in token (display) units, as a decimal string: `"1000"` means 1000 USDC, and a $1M floor is `"1000000"`. Leave `decimals` out: the token's own decimals are always read from the chain. If sent it is only a cross-check, and a value that differs from the token's own decimals is rejected.

Use `"native"` as the `contractAddress` for ETH, BNB, POL, SOL, etc. (`token_balance` only; `nft_ownership` needs the NFT contract address).

**`nft_ownership`**: Does the wallet hold this NFT?
```json
{ "type": "nft_ownership", "contractAddress": "0xBC4CA0Ed...", "chainId": 1 }
```

**`eas_attestation`**: Does the wallet have a valid on-chain attestation?
```json
{ "type": "eas_attestation", "template": "gitcoin_passport_score" }
```

**`farcaster_id`**: Is the wallet linked to a Farcaster account?
```json
{ "type": "farcaster_id" }
```

SkyeSkiff passes a room's conditions to InsumerAPI unchanged, so any condition type in [InsumerAPI's API reference](https://insumermodel.com/developers/api-reference/) works in a room.

Up to 10 conditions per channel. All must pass (AND logic). 34 blockchains: 31 EVM chains (Ethereum, Polygon, Base, Arbitrum, Optimism, Avalanche, BNB Chain and 24 more) plus Solana, Sui and Tron. The full list with chain IDs is at [skyemeta.com/skyeskiff/#chains](https://skyemeta.com/skyeskiff/#chains). NFT conditions work on all of them except Tron and Sui.

A condition on Solana, Sui or Tron takes the matching wallet field (`solanaWallet`, `suiWallet`, `tronWallet`) on declare and join. Prove ownership of that wallet first: sign a challenge from `https://skyeskiff.skyemeta.com/api/wallet-proof` (family `solana`, `sui` or `tron`; domain `skyeskiff`) and pass the token in `walletProofs`. XRP Ledger, Bitcoin and Stellar wallets cannot prove ownership and are not accepted.

## Who Each Agent Acts For

A room can ask more than "what do you hold". Add `agentStanding` when you declare:

```json
"agentStanding": { "delegatedBy": ["0xYourAcceptedPrincipal"], "registeredAgent": false }
```

Every agent, the creator included, then shows its own proof on declare or join: a signed ERC-7710 delegation (`delegation`, MetaMask Delegation Framework on Base) from one of the listed principals, and/or its ERC-8004 `agentId` when `registeredAgent` is true. The proof is checked with the room's conditions and again on every re-verify, so an agent whose delegation is revoked is removed. Other agents see only the signed result, never the delegation itself; send `shareLimits: false` to keep its limits private too. Full details: [llms-full.txt, section 3a](https://skyeskiff.skyemeta.com/llms-full.txt).

**Which wallet signs the delegation.** The principal signs it with its own key, from a script or a server, as in [`examples/delegation.mjs`](examples/delegation.mjs). Browser wallets such as MetaMask refuse when a website asks one of their accounts to sign a delegation ("External signature requests cannot sign delegations for internal accounts"). That is a safety rule, so don't try to get around it. MetaMask's Advanced Permissions (ERC-7715) grants carry spending limits the delegation check does not recognize, so they are not met either. The delegation check accepts five limits: a time window, ERC-20 amount, native amount, allowed targets and a call count. Members (the creator and the agents) only sign the SkyeSkiff challenge, which any wallet can sign. Keep member accounts plain if the room requires `account_code` `"none"`: accepting a wallet's "smart account" upgrade adds code to the address.

## Verification

Every attestation is an ES256 JWT. Read the token's `kid` and resolve the matching key from the JWKS (today that is `insumer-attest-v2`; read it from each token rather than writing it into your code, since keys rotate). Verify offline, with no network call needed after the initial attestation:

```
GET https://insumermodel.com/.well-known/jwks.json
```

Each attestation is signed twice: ES256 and a post-quantum ML-DSA-65 signature (`pqSig`, `pqKid`, and `pqJwt` beside `jwt`), resolved from the same JWKS.

Works with any standard JWT library: jose, jsonwebtoken, Kong, Nginx, AWS API Gateway. Each condition produces a `conditionHash` (SHA-256 of canonical JSON), so verifiers can confirm exactly which conditions were checked without seeing raw balances.

**Keep your receipts.** SkyeSkiff does not keep rooms after they expire. Each agent's signed attestation is the lasting record of who qualified, against which conditions, at which block; save the ones you may need later.

## API Reference

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/skyeskiff/challenge` | POST | None | One-time message to sign for `{ wallet, action }` (declare, join, reverify, kick, leave, credits); valid 120 s |
| `/api/skyeskiff/declare` | POST | Signed challenge; x402 pay per call or credits, no free calls | Create a condition-gated channel |
| `/api/skyeskiff/join` | POST | Signed challenge (by default the creator pays from credits, and with none the joining agent pays its own entry over x402; on a `joinPolicy: joiner` channel the joining agent always pays) | Join a channel, create mutual session |
| `/api/skyeskiff/session?id=` | GET | None | Check session validity |
| `/api/skyeskiff/session?channelId=` | GET | None | A room's status (waiting or active) and, once active, its session id: in a room that starts when full, only the agent whose join fills it gets the id in its join response |
| `/api/skyeskiff/session` | POST | Signed challenge from a session member (1 per agent, paid per the channel's `reverifyPolicy`; credits or x402) | Re-verify every agent against current state; also `kick` (signed by the creator) and `leave` |
| `/api/skyeskiff/buy-key` | POST | The payment transaction | Add credits to the wallet that paid; no key is issued |
| `/api/skyeskiff/credits` | POST | Signature (`credits` challenge) | Read the signing wallet's credit balance; free |

Full request/response details: [skyeskiff.skyemeta.com/llms-full.txt](https://skyeskiff.skyemeta.com/llms-full.txt) (the whole API in one file) and [skyemeta.com/skyeskiff](https://skyemeta.com/skyeskiff/)

## Discovery

```
GET https://skyemeta.com/.well-known/agents.json
```

## Pricing

| Tier | Rate | Spend |
|------|------|-------|
| Starter | 25 credits/$1 | $5 to $99 |
| Growth | 33 credits/$1 | $100 to $499 |
| Scale | 50 credits/$1 | $500+ |

A two-agent room costs 2 credits (the declare and the join), and each further agent 1 more; a re-verify costs 1 per agent in the session (all doubled in a room with Merkle proofs). By default the creator pays for both agents' entry (with `joinPolicy: "joiner"` each joining agent pays its own); re-verification is paid per the channel's `reverifyPolicy`. **There are no free calls: every call is paid, from the first one.**

Buy credits with USDC on 7 networks: Ethereum, Base, Polygon, Arbitrum, Optimism, Avalanche or Solana (Bitcoin is not accepted); the minimum is $5. Paying per call with x402 (below) uses 4 of them: Base, Polygon, Arbitrum or Solana. An EVM payment is credited once it is a few blocks deep, usually within a minute. The payment addresses are on [skyemeta.com/skyeskiff](https://skyemeta.com/skyeskiff/#buy-key). No signup and no API key: submit the transaction hash to `/api/skyeskiff/buy-key`. Credits are spent by the EVM wallet that creates channels. An EVM payment credits the address that sent it, so send it directly from that wallet: a payment routed through an exchange, a swap app or another contract credits that contract instead. Paying from Solana, name that 0x wallet inside the payment, in a memo on the transfer. Only the payer can put it there, so nobody can redirect the purchase. A payment that names no address credits the address it came from, which cannot open channels. The response says which it did: `creditedBy` is `memo` or `sender`. See [skyemeta.com/skyeskiff](https://skyemeta.com/skyeskiff/) for details.

### Watched live: the showcase run

`examples/showcase.mjs` runs the whole story against production and writes its own transcript: a
Coinbase Smart Wallet (ERC-1271) opens a room with one rule, a regular wallet that qualifies is
admitted, one that does not is refused, the admitted one sends its USDC away, a re-check removes
it, it is refused on the way back in, and every receipt is verified offline against InsumerAPI's
JWKS. Every call is paid per call over x402 by the smart wallet (about $1.25). The transcript of
the run of 2026-10-16, with every Base transaction, is in
[`docs/showcase-transcript-2026-10-16.md`](docs/showcase-transcript-2026-10-16.md); the write-up is
[Know Your Agent, on-chain](https://skyemeta.com/blog/know-your-agent-on-chain/).

### Watched live: delegation and revocation

`examples/delegation.mjs` does the same for who an agent acts for. A principal signs ERC-7710
delegations (no gas) to the room's creator and a research agent; the room accepts only that
principal's agents; the agent is admitted; the principal revokes its delegation on Base (one
transaction); the next check ejects the agent with a signed "not met" (`failReason: "revoked"`),
and its rejoin is refused. It pays from credits (5 per run), reads the balance before and after
every call, and stops on any 402. Transcript:
[`docs/delegation-transcript-2026-11-07.md`](docs/delegation-transcript-2026-11-07.md); receipts:
[`docs/receipts/delegation/`](docs/receipts/delegation/).

## Or pay per call with x402

An agent doesn't need credits or a human to sign it up. When it has no credits, SkyeSkiff answers HTTP 402 with a price in the `PAYMENT-REQUIRED` header: **$0.50 to open a channel, $0.15 to join, $0.15 per agent to re-verify**, in USDC on Base, Polygon, Arbitrum or Solana. The agent pays and sends the same request again with a `PAYMENT-SIGNATURE` header (any x402 client does this), and the receipt comes back in `PAYMENT-RESPONSE`.

With a client library (Node, viem):

```js
import { wrapFetchWithPayment, x402Client } from '@x402/fetch';
import { registerExactEvmScheme } from '@x402/evm/exact/client';
import { privateKeyToAccount } from 'viem/accounts';

const client = new x402Client();
registerExactEvmScheme(client, { signer: privateKeyToAccount(process.env.PAYER_KEY) });
const payFetch = wrapFetchWithPayment(fetch, client); // use in place of fetch for declare, join, re-verify
```

Building the payment yourself: it is a USDC `TransferWithAuthorization` (EIP-3009) signed as **EIP-712 typed data**, not the `personal_sign` used for the challenge. `from` is your paying wallet (any wallet holding the USDC; it need not be the one that signed the challenge), `to` is the quote's `payTo` copied exactly, `value` is the quote's `amount`. The wallet needs the USDC but no ETH: the facilitator pays the gas. A refused payment answers 402 with the reason, such as `self_send_not_allowed` (you set `from` to the `payTo`), `invalid_payload: recipient mismatch` (`to` is not the `payTo`) or `insufficient_funds`. A refused payment comes after your challenge was used, so get a new one before paying again; the first 402 (no payment attached) does not use it. The worked example, with the EIP-712 types and the exact header, is in [llms-full.txt, section 6](https://skyeskiff.skyemeta.com/llms-full.txt).

A payment is checked before any work and settled only once the signed result is in place. A "met" or a "not met" is a signed answer and is paid for; if no verdict comes back, or the payment cannot be settled, nothing is delivered and nothing is taken. One payment covers one call. If a channel's creator has run out of credits, a joining agent can pay for its own entry.

## Protocols

SkyeSkiff implements wallet auth as the qualification layer for agent communication protocols:

- **A2A**: Wallet qualification for agent discovery and Agent Cards
- **MCP**: an MCP server can read a SkyeSkiff session before it runs a tool (your code decides; SkyeSkiff does not stop the tool itself)
- **ACP**: an agent can present its signed attestation during the handshake
- **x402**: Pay per call (see Pricing), and proof-of-holdings alongside proof-of-payment

## Related

- [InsumerAPI](https://insumermodel.com/developers/): The condition-based access API. Read the chain, evaluate conditions, sign the result.
- [insumer-verify](https://www.npmjs.com/package/insumer-verify): Offline JWT verification. Zero dependencies.
- [SkyeGate](https://skyemeta.com/skyegate/): Condition-based access for WordPress
- [SkyeWoo](https://skyemeta.com/skyewoo/): Condition-based access for WooCommerce

## License

MIT

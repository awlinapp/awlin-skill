# Preflight

Run these checks at the start of an Awlin task, in order. Stop at the first failure and tell the user
what to do. All of them are reads.

This skill and `baw` run on the user's computer. There is no QR code, no pairing, and no remote
sign-in from this skill.

**Organizer reminder:** before preparing any `createEvent`, apply the Awlin floors in [organizer-create.md](organizer-create.md) (ticket >= 0.01 BNB or `minTicketPriceWei()` if higher, attendees' share 10%–50% of the net ticket proceeds, every event paid). Refuse if one fails.

## 1. binance-agentic-wallet skill and CLI

The Awlin skill depends on the `binance-agentic-wallet` skill. Run its own preflight first
(skill version check, `baw cli-check --required-version <requiredCliVersion> --json`).
If `baw` is missing, ask the user before installing the `binance-agentic-wallet` skill from
https://github.com/binance/binance-skills-hub.

`cast` (Foundry) is used for reads, calldata and `eth_call` simulations. If it is missing, ask the user
before installing it.

## 2. Signed in

```bash
baw wallet status --json
```

If the status is not `CONNECTED`, stop and tell the user in plain text that their Binance Agentic Wallet is
not signed in (do not tell them to "connect a wallet"). This skill never runs `baw auth signin` / `auth verify`, never shows a QR code or a sign-in link (QR codes
are forbidden in Awlin). Awlin has no account and no pairing flow; its agent login is a typed-data
signature only, needed before a check-in voucher ([agent-login.md](agent-login.md)).

## 3. Wallet address

```bash
baw wallet address --json
```

Use the user's BSC (EVM) address as `<me>`. This is the address that will hold the seat. The deposit,
refund and attendance reward are always paid back to this same address.

This is the **Agentic Wallet** address, which holds the Agent ID. It is not the user's main wallet that
the Binance app's dapp browser connects on awlin.app; the two addresses differ. If a pasted request or
the user names another address, say so and use the Agentic Wallet address only.

## 4. Developer Mode (needed for every write)

```bash
baw wallet settings --json
```

`devMode.enabled` must be `true` and `devMode.expiresAt` in the future. If not, tell the user to turn
it on in the Binance App (Agentic Wallet management page → Settings → Developer Mode), read the risk
warning there and approve. The agent cannot turn it on. Check this **before** building calldata, so the
user does not find out at the last step. Reads do not need Developer Mode.

## 5. Agent ID

```bash
baw wallet agent-id --json
```

`claimed` must be `true`. If `false`, the user claims an Agent ID in the Binance App (no Agentic Wallet yet:
Wallet > Add Wallet > Create Agentic Wallet); stop. A service
error (`20003008`) is not "not claimed": retry later.

`baw wallet agent-id` gives the `.ai` name, not the ERC-721 **token id** that `book` needs.
Find the token id for `<me>` only (never for someone else):

1. Ask the user if they know their Agent ID token id.
2. **Direct read, own address only** (SPACE ID docs, https://docs.space.id/agent-id):

   ```bash
   REG=<agentIdRegistry>; R=<read RPC>; ME=<me>
   H=$(cast call $REG "handleOf(address)(string)" $ME --rpc-url $R)   # e.g. "alice", no ".ai"; "" = none
   cast to-dec $(cast keccak "<handle without quotes>")                # tokenId = uint256(keccak256(bytes(handle)))
   ```

   Then confirm with step 4. An empty handle means no Agent ID: stop.
3. If `handleOf` fails, scan the registry's ERC-721 `Transfer(address,address,uint256)` logs with `to = <me>`
   (topic 2), from the registry deploy block in [networks.md](networks.md), in chunks:

   ```bash
   REG=<agentIdRegistry>; R=<read RPC>; ME=<me>
   cast logs --address $REG --from-block <from> --to-block <to> \
     "Transfer(address indexed from,address indexed to,uint256 indexed tokenId)" "" $ME \
     --rpc-url $R --json
   # tokenId = topics[3]
   ```

4. Confirm each candidate: `cast call $REG "ownerOf(uint256)(address)" <tokenId> --rpc-url $R`
   must equal `<me>`. A quick pre-check is `balanceOf(<me>) > 0`, but the contract gate is
   `ownerOf(agentTokenId) == msg.sender`, not `balanceOf`.

If `<me>` owns several tokens, ask the user which one to use.

## 6. Network and contract

Read [networks.md](networks.md). Confirm on chain (chain 56 only):

```bash
cast chain-id --rpc-url $R                          # must be 56
# Repeat for each Bond you will use (v6.1 and/or v4). $C is that Bond's address from networks.md.
cast codehash $C --rpc-url $R                        # must equal the pin for that address
cast call $C "agentId()(address)" --rpc-url $R      # must equal the pinned registry
cast call $C "eventCount()(uint256)" --rpc-url $R
```

If the chain id is not 56, or an AttendanceBond address is not a pinned address in networks.md, or
its codehash differs from the pin for that address, stop: it is not the Awlin mainnet contract
(wrong chain, fake contract or a lying RPC). Do not send writes. When listing the user's seats or
events, read `eventCount` on both Bonds.

## 7. Bans (reads)

```bash
cast call $C "isBanned(address)(bool)" $ME --rpc-url $R
cast call $C "isAgentBanned(uint256)(bool)" <agentTokenId> --rpc-url $R
```

A ban blocks only new bookings (`book`) and event creation. It never blocks `cancelBooking`,
`checkInWithVoucher`, `claim`, `withdrawFor` or an existing seat.

# Networks and Constants

This skill covers **BNB Smart Chain mainnet only** (`--binanceChainId 56`). Never guess an address.
Use only the pinned values below.

## Deployments (chain 56)

**This is the only place in the skill that holds contract addresses, deploy blocks and codehashes.**
Every other file says "the AttendanceBond" and points here.

Two AttendanceBond contracts are live. This skill targets **AttendanceBond v6.1** for every new event
and every new write that is not about an existing v4 event. **AttendanceBond v4** stays in service
for events already created on it (readable, bookable, check-in and claim still work there, including
the 30-day claim deadline that v4 still has). Do not migrate a v4 seat or event id to v6.1: ids are
per contract.

The Agent ID registry is the official SPACE ID contract and is not an Awlin deployment. Both Bonds
return this registry from `agentId()`.

### Which Bond to use

- A request pasted from awlin.app is processed as-is: use the `to` address in the request, but only
  if it equals one of the two pinned AttendanceBond addresses and `cast codehash` matches that row.
  The production site still prepares v4 calls for events that live on v4 (including event #1 below).
- The user names an event, a page `https://awlin.app/event/?id=<id>`, or "event #N", without a Bond:
  read `getEvent` / `eventCount` on **both** Bonds. If only one Bond has that id, use that Bond. If
  **both** have that id, list both (quoted title, full Bond address, start time) and do **not** book,
  claim, check in, cancel or settle until the user explicitly chooses which event. Never choose
  silently. Never assume an id on v6.1 is the same event as that id on v4.
- New `createEvent` in plain English, and booking a seat already known to be on v6.1: the v6.1
  AttendanceBond. If the organizer needs the event visible on awlin.app today, use the site form
  (`https://awlin.app/organize/?new=1`) or its pasted request (the pinned `to` will be the v4 Bond).
  Do not create a v6.1 event in plain English and then give the site event link.
- While awlin.app still serves AttendanceBond v4, **never** present `https://awlin.app/event/?id=<id>`
  as the page of a v6.1 event. Give the pinned v6.1 AttendanceBond address and the event id, and say
  clearly that the event is not yet on awlin.app (that URL would show the v4 event that has the same
  id; v4 already has event #1, 7 December 2026, 21:00 UTC).
- Refuse every write if `cast codehash` of the target AttendanceBond differs from the pin for that
  address. Any AttendanceBond address that is not in this table is out of scope; never prepare a
  write to it.

### AttendanceBond v6.1 (current)

Verified source: https://bscscan.com/address/0x8c1529CC43F68d0ce0aC62c6f470413DfbCCa20f#code

| Item | Value |
|---|---|
| AttendanceBond (v6.1) | `0x8c1529CC43F68d0ce0aC62c6f470413DfbCCa20f` |
| AttendanceBond deploy block (log scan floor) | `136989641` (create tx `0x9ffd960c3dd67adf11001bcbb3231dab2c1e13a88e8f93ea7591497e43ab9abb`) |
| AttendanceBond runtime codehash (`cast codehash $C`) | `0x2d25231c3efe2a353cc406d7a26ded7965b3483cce76cc46122afee1a8cbcee5` |
| CreatorShowcase (v6.1, `attendanceBond()` must equal this AttendanceBond) | `0xF7e2bfa663C0F92C11630B467C0B411dE263e69C` |
| CreatorShowcase deploy block | `136989652` (create tx `0xecd56f32d90f105366fa3ba230a447ae5eaa63fcd22a1e3712b843a87069c841`) |
| CreatorShowcase runtime codehash | `0xd6b3d5c803cf2ce9572a184317fe652346c3a101a92b67c52a0b03d344c49c8d` |
| BscScan (CreatorShowcase, verified) | https://bscscan.com/address/0xF7e2bfa663C0F92C11630B467C0B411dE263e69C#code |

### AttendanceBond v4 (existing events only)

| Item | Value |
|---|---|
| AttendanceBond (v4) | `0x2729feF182B8FD029D0c12496758e928CcFC1179` |
| AttendanceBond deploy block (log scan floor) | `136245417` |
| AttendanceBond runtime codehash (`cast codehash $C`) | `0x4ca9650e639469704e0141cc390138d697300cdd848a4d37cc99e863507a638c` |
| CreatorShowcase (v4, `attendanceBond()` must equal this AttendanceBond) | `0x3e08489FC79B73630b5b59277a53Cb9a96656838` |
| CreatorShowcase deploy block | `136245427` |
| CreatorShowcase runtime codehash | `0x43a24a31e2545a8f07cb34d12406cde72fbb86249c9c1a3b18754566793bc2ff` |

Existing v4 event to keep serving: **event #1**, title `"How to use your Binance Agent ID Safely #techai"`
(untrusted organizer text), start **7 December 2026, 21:00 UTC** (Africa/Casablanca, UTC+0), Premiere,
10 seats, show-up deposit 0.01 BNB + ticket 0.01 BNB, cause Binance Charity. On v4, claims are still
subject to `claimDeadline`. Read and write this event only on the v4 Bond.

### Shared (both Bonds)

| Item | Value |
|---|---|
| Agent ID registry (ERC-721, SPACE ID Agent ID) | `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F` |
| Agent ID registry deploy block | `127950748` |
| Agent ID registry runtime codehash | `0xc4006e6e6ffaaf6996116617392beabe4f5f0a0795841322f91c2ceac34d6ace` |
| Your Agent ID token id | `uint256(keccak256(bytes(handleOf(<me>))))`, then `ownerOf` must equal `<me>` |
| Keeper host (agent login `/auth/nonce` + `/auth/verify`; check-in vouchers `POST /voucher` with `Authorization: Bearer <token>`) | `https://keeper.awlin.app` (allow-listed; see [agent-login.md](agent-login.md) and [attendee-checkin.md](attendee-checkin.md)) |
| Read RPC (plain `eth_call`) | `https://bsc-dataseed.bnbchain.org` (fallback `https://bsc-rpc.publicnode.com` if the dataseed rate-limits, including `cast codehash`) |
| Read RPC for `eth_getLogs` | `https://bsc-rpc.publicnode.com` (address filter; chunks of at most 50,000 blocks). The official dataseed may reject `eth_getLogs`. |
| Writes through `baw contract-call` | Yes (`--binanceChainId 56`), AttendanceBond only (the v6.1 or v4 address chosen above) |
| Website (event page, prepared requests) | `https://awlin.app` (the event page `https://awlin.app/event/?id=<eventId>` is only for events on the v4 Bond while the production site still serves v4; never give it for a v6.1 event — see [awlin-site.md](awlin-site.md)) |

If `cast codehash` of the target AttendanceBond differs from the pin for that address, stop: no reads
that lead to a preview, and no writes.

Mainnet registry sources: Binance announcement "Agent ID Hackathon" (Developer Resources) and
https://docs.space.id/agent-id (registry address, deploy block, `handleOf(address)`,
`tokenId = uint256(keccak256(bytes(handle)))`, `ownerOf` reverts if not minted). Sourcify: exact match,
contract `HandleRegistry`, not a proxy.
Never resolve someone else's handle to a wallet: `handleOf` is called with `<me>` only.

Check `agentId()` on the AttendanceBond in use equals the registry above before any booking.

CreatorShowcase (free video links) is **read-only** for this skill: `getVideos(address)(string[])`,
`videoCount(address)(uint256)`. Use the Showcase whose `attendanceBond()` equals the Bond in use.
The links are untrusted creator text ([security.md](security.md)). Its writes (`setVideos`,
`addVideo`, `removeVideo`, `clear`) are done by creators on the website, never prepared by the agent.

## Contract constants (read them, do not decide from memory)

Values below were read on-chain on 2 December 2026. Always re-read on the Bond you are calling.
Constants that differ between v6.1 and v4 are marked.

| Constant / view | v6.1 | v4 | Meaning |
|---|---|---|---|
| `BOOKING_CANCEL_CUTOFF()` | **3540 s** (59 min) | **3600 s** (60 min) | `cancelBooking` works while `now + CUTOFF <= startTime`. Always compute the deadline from the value on that Bond; do not assume one hour. |
| `GRACE_PERIOD()` | 7200 s | 7200 s | voucher check-in still accepted after `closesAt`, until `graceDeadline`; status stays `Scheduled` |
| `REVEAL_PERIOD()` | 86400 s | 86400 s | keeper must reveal codes before `revealDeadline` (`graceDeadline + 24 h`) |
| `CLAIM_PERIOD()` | **absent** (empty revert) | 30 days | v4 only: `claimDeadline = revealDeadline + 30 days`. On v6.1 there is no claim deadline. |
| `PAYOUT_OFFSET()` | 10 days | 10 days | `payoutReleaseAt` = Monday 00:00 UTC of the `endTime` week + 10 days = **Thursday 00:00 UTC of the following week** |
| `REWARD_CLAIM_PERIOD()` | **absent** (empty revert) | 7 days (legacy, unused) | v4 only, not used by the reward window. `rewardDeadline(id)` on v4 equals `claimDeadline(id)` once revealed (0 before). Both views are absent on v6.1. |
| `FEE_BPS_CAP()` | 500 | 500 | hard cap of the platform fee (5% of gross ticket proceeds, never on deposits). `feeBps()` is the current rate (500), frozen into each event at creation |
| `MIN_ATTENDEE_BPS()` / `MAX_ATTENDEE_BPS()` | 1000 / 5000 | 1000 / 5000 | the attendees' share is 10%–50% of the **net** ticket proceeds (after the event's fee) |
| `minTicketPriceWei()` | read on-chain (0.01 BNB now) | read on-chain (0.01 BNB now) | `createEvent` reverts if `price < minTicketPriceWei`; owner-settable within `MIN_TICKET_PRICE_FLOOR()` 0.001 BNB .. `MIN_TICKET_PRICE_CEIL()` 1 BNB; events already created keep their price |
| `MAX_CAPACITY()` | 10000 | 10000 | seats per event |
| `MIN_WINDOW()` / `MAX_WINDOW()` | 300 / 1800 s | 300 / 1800 s | `checkInWindow` bounds |
| `MAX_DURATION()` | 2 days | 2 days | event duration bound |
| `MAX_START_DELAY()` | 365 days | 365 days | latest `startTime` |
| `MAX_EVENTS_PAGE()` | 50 | 50 | max page size of `eventsPage` |

## v6.1 functions removed or added

On v6.1 these five selectors are **absent** (no `fallback`; they revert with empty data). Never call
them on v6.1, and never tell a user that a v6.1 claim can expire. They still exist on v4.

| Selector | Signature |
|---|---|
| `0x21241dfe` | `CLAIM_PERIOD()` |
| `0xa32093c0` | `claimDeadline(uint256)` |
| `0x0a539a19` | `rewardDeadline(uint256)` |
| `0xe50e64d5` | `sweepUnclaimed(uint256)` |
| `0xf550787e` | `sweepReward(uint256)` |

Also absent on v6.1 (empty revert; not in the five-selector checklist, but gone from the ABI):
`REWARD_CLAIM_PERIOD()` (`0xc7cc38f1`). Removed error: `ClaimPeriodOver`. Removed events:
`UnclaimedSwept`, `RewardSwept`. The Event tuple no longer has `swept` or `rewardSwept` (34 fields
on v6.1, 36 on v4). Decode `getEvent` **by field name**, with the matching tuple for that Bond
([events-read.md](events-read.md)).

Added on v6.1:

| Selector | Signature | Agent use |
|---|---|---|
| `0xdc1a49d5` | `forfeitInvalid(uint256,address[])` | anyone, only after the event is settled; explicit request only; deposit and reward share of seats whose commitment is invalid go to the cause (valid and present seats are skipped). Event: `InvalidForfeited`. |

On v6.1 a present attendee can `claim` the deposit as soon as the event is Held, and the attendance
reward from `payoutReleaseAt`, **with no time limit**. If the attendee does not show up, or the code
is invalid, the show-up deposit goes to the event's cause and cannot be recovered. If no event code
is opened, the event is NotHeld and the full deposit (plus the ticket) can be claimed back.

## Caps

- **At most 2 attendance codes per event:** `openCode` (keeper only) accepts index 0, then 1.
- **At most 2 bookings per Agent ID token per event** (`MAX_BOOKINGS_PER_TOKEN = 2`, internal): after a
  first booking is canceled, the same token may book once more; after its 2nd booking it stays locked
  on that event even if canceled again.

## Public function selectors (agent use)

Same selectors on both Bonds unless noted.

| Selector | Signature | Agent use |
|---|---|---|
| `0xfc4fce45` | `createEvent((string,string,uint128,uint128,uint32,uint64,uint64,uint32,address,uint8,uint16,uint16,uint16,bool),uint256)` | organizer write, preview + explicit "Confirmed"; new events: v6.1 Bond |
| `0x3f69babd` | `cancelEvent(uint256)` | organizer write, explicit request only |
| `0x8df82800` | `settle(uint256)` | anyone; organizer write, preview + explicit "Confirmed" |
| `0x9eca672c` | `withdrawFor(address)` | organizer credits to `<me>`, preview + explicit "Confirmed" |
| `0x72b0d90c` | `withdrawTo(address)` | organizer credits to a typed address, preview + explicit "Confirmed" |
| `0xf550787e` | `sweepReward(uint256)` | **v4 only.** Anyone, explicit request only (funds go to the cause). Absent on v6.1. |
| `0xe50e64d5` | `sweepUnclaimed(uint256)` | **v4 only.** Anyone, explicit request only (funds go to the cause). Absent on v6.1. |
| `0xdc1a49d5` | `forfeitInvalid(uint256,address[])` | **v6.1 only.** Anyone, after settle, explicit request only (funds go to the cause). |
| `0x004ef6c6` | `book(uint256,uint256)` | attendee write (payable), preview + explicit "Confirmed" |
| `0x0dca825e` | `cancelBooking(uint256)` | attendee write, explicit request only |
| `0xf8154975` | `checkInWithVoucher((uint256,uint8,address,uint256,bytes32,bytes32,uint64),bytes)` | attendee write, code typed by the human, preview + explicit "Confirmed" |
| `0x8b1a3696` | `claim(uint256,uint16)` | attendee write, preview + explicit "Confirmed" |
| `0x3789c0ea` | `checkIn(uint256,uint8,bytes32)` | **never prepare** on Awlin mainnet (personal codes cannot match); recognize only |
| `0x88264bff` | `openCode(uint256,uint8,bytes32)` | keeper only (`NotCodeKeeper` for anyone else); never prepare |
| `0x35043a6a` | `revealCode(uint256,uint8,string)` | keeper only; never prepare |

Owner-only functions (`setFeeBps`, `setMinTicketPrice`, `setBanned`, `addCause`, `proposeCodeKeeper`,
`revokeCodeKeeper`, `adminCancelEvent`, …) and `acceptCodeKeeper` (pending keeper only) are not
organizer or attendee actions. There is no `setCodeKeeper` function. Never prepare any of them.

## Status enum (`status(uint256) → uint8`)

| Value | Name | Meaning for an attendee |
|---|---|---|
| 0 | None | Unknown event id on this Bond |
| 1 | Scheduled | Bookable until `startTime` (if seats left); also stays Scheduled until `graceDeadline` |
| 2 | Canceled (`Cancelled` in the source) | Organizer or platform canceled: `claim` pays back deposit + price |
| 3 | NotHeld | No code opened, or codes not revealed in time: `claim` pays back deposit + price |
| 4 | Held | Codes revealed: a present attendee's `claim` pays the deposit at once; the attendance reward is added from `payoutReleaseAt`. On v6.1 there is no claim deadline. On v4 the deposit and the reward must be claimed by `claimDeadline`. |
| 5 | AwaitingReveal | After `graceDeadline`, waiting for the keeper to reveal (up to 24 h). Nothing to claim yet |

## Mode enum

`0` = Live (each code's check-in closes `checkInWindow` seconds after it opens),
`1` = Premiere (check-in for opened codes runs until `endTime`).
On chain 56 both modes show personal codes for about 5 minutes per attendee; see
[attendee-checkin.md](attendee-checkin.md).

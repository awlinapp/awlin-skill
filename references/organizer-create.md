# Organizer: create an event

## `createEvent(CreateParams p, uint256 agentTokenId)` — `--value 0`

Not payable: the organizer pays only gas. The call gives back the new `eventId`. `agentTokenId` is the
**creator's** Agent ID token (`ownerOf(agentTokenId) == <me>`). That token is then locked on the event
(the organizer cannot book it).

`CreateParams` tuple, in this order:

```
(string title, string liveUrl, uint128 deposit, uint128 price, uint32 capacity, uint64 startTime,
 uint64 duration, uint32 checkInWindow, address cause, uint8 mode, uint16 organizerBps,
 uint16 attendeesBps, uint16 causeBps, bool inviteDonations)
```

## Local validation BEFORE any simulation or preview (mirror of `_validate`)

Reject and explain if any rule fails (the contract would revert `BadParams` / `CauseNotAllowed`).
Read `minTicketPriceWei()` and `feeBps()` first.

| Field | Rule (contract) |
|---|---|
| title | 1..120 bytes (UTF-8) |
| liveUrl | ≤ 200 bytes (the site may add a 48-character `#awt=…` thumbnail tag, so keep the link short). Vimeo, Wistia or an Awlin-hosted video only (see "Awlin floors") |
| deposit | > 0 (wei) in the contract; **at least 0.001 BNB** on awlin.app. Counts for reputation only if `>= minReputationDeposit()` (0.01 BNB now) |
| price | `>= minTicketPriceWei()` (read on-chain; 0.01 BNB now; owner-settable within 0.001–1 BNB). Every event is paid |
| capacity | 1..10,000 (`MAX_CAPACITY`) |
| startTime | contract: `> now` and `<= now + 365 days` (`MAX_START_DELAY`). Awlin floor: **at least 10 minutes from now** (the transaction must be mined before the start) |
| duration | contract: 600 s (`DurationTooShort` below) .. 2 days (`MAX_DURATION`); `endTime = startTime + duration`. Awlin floor: **10 minutes to 48 hours**, equal to the real length of the video (presence codes need at least 10 minutes; 40 minutes for two codes) |
| checkInWindow | 300..1800 s (`MIN_WINDOW`..`MAX_WINDOW`), required in both modes; awlin.app always sends **300 s**: use 300 |
| cause | `isActiveCause(cause) == true` and `cause != <me>`; pick it from `causesPage(1, 50)` (active only) |
| mode | contract: 0 Live, 1 Premiere. Awlin today: **1 Premiere only** (Live events are coming soon on awlin.app) |
| organizerBps + attendeesBps + causeBps | **== 10000** |
| attendeesBps | **1000..5000** (`MIN_ATTENDEE_BPS`..`MAX_ATTENDEE_BPS`): 10–50% of the **net** ticket proceeds after the fee |
| inviteDonations | free choice (the attendance reward always exists) |
| caller | not the keeper (`KeeperNotAllowed`), not banned (`AccountBanned`), token not banned (`AgentTokenBanned`), owns the token (`NotAgentOwner`) |

## Awlin floors (REFUSE before preparing `createEvent`)

Check these before the simulation and before any preview; if one fails, **refuse, explain, and do not
build the tuple**. Never offer a workaround.

| Floor | Value | Refuse when |
|---|---|---|
| Minimum ticket price | **0.01 BNB** (`10000000000000000` wei), or `minTicketPriceWei()` if it is higher | price is empty, 0, or below that value (even if the on-chain minimum is ever lowered toward 0.001 BNB) |
| Attendees' share | **10%–50% of the net ticket proceeds** (`attendeesBps` 1000..5000) | below 1000 (including a 10000/0/0 split) or above 5000 |
| Every event is paid | deposit > 0 and ticket price at or above the floor | any request for a free or deposit-only event; free videos go in the creator's free showcase on awlin.app, never through `createEvent` |
| Minimum deposit | **0.001 BNB** (`1000000000000000` wei) | deposit below it (the contract would accept it; the site does not) |
| Video | a **Vimeo** link, a **Wistia** link, or a video hosted by Awlin (empty link or the exact `https://awlin.app/media/p/<eventId>/<hex>.mp4` link of that event), **at least 10 minutes long (600 s of real video)** | YouTube, TikTok, Twitch, Drive, Dropbox or other `.mp4` / `.webm` hosts, Live mode, or a video under 10 minutes: the keeper cannot measure it or it is too short, so it opens no code and the event ends NotHeld with a full refund. Refuse, and suggest a Vimeo or Wistia link or the Awlin player |
| Duration | **10 minutes** (600 s) to 48 hours, equal to the video length rounded up to a whole second | `duration < 600` or `> 172800` |
| Start | at least **10 minutes** from now | `startTime < now + 600` (ask for a later start; never shift the time yourself) |
| Premiere only | `mode = 1` | the user asks for a Live (`mode = 0`): say Live events are coming soon on awlin.app and offer a Premiere |

Default split when the user has no preference: **9000 / 1000 / 0** (organizer / attendees / cause).
Say to the user: "Minimum ticket price: 0.01 BNB. The attendees present always share at least 10% of
the net ticket proceeds (after the 5% platform fee); default split 90/10/0. There is no minimum number
of tickets sold."

## The ticket split (frozen at creation)

- Platform fee: `feeBps()` read at creation and snapshotted into the event (currently 500 = 5%;
  hard cap `FEE_BPS_CAP` = 500; the owner may only change it for future events). It applies to
  **gross ticket proceeds only, never to deposits**.
- The NET (gross − fee) is split `organizerBps / attendeesBps / causeBps` (bps, 10000 = 100%).
- The attendees part is the **attendance reward** pot: fixed once Held and `payoutReleaseAt` is
  reached, divided equally among the N seats that committed every opened code
  (`rewardPerSeat = pot / N`). If N = 0 the whole pot goes to the cause. Shares of invalid
  commitments go to the cause with `forfeitInvalid` after settle; valid unclaimed shares stay
  claimable with no time limit. Not guaranteed to any attendee.
- Rounding remainders go to the cause.
- Computed at settlement on `price × booked` (seats booked at the end), not per sale.
- **The split cannot be changed after creation.** The contract has no setter for `organizerBps`,
  `attendeesBps`, `causeBps`, `inviteDonations`, `price`, `deposit`, `cause` or dates. The owner's
  `setFeeBps` and `setMinTicketPrice` only affect future events. The only way out is `cancelEvent` (see
  [organizer-manage.md](organizer-manage.md)) and a new event.

### Donations

`inviteDonations` is the organizer's switch. The donation itself is chosen **by each attendee at claim
time**: `claim(eventId, donateBps)` with `donateBps` 0..10000 (0–100%) of that attendee's attendance
reward, sent to the cause. Nothing is chosen at booking time. The deposit is never donated.

## Worked example

Inputs: price 0.01 BNB, deposit 0.005 BNB, capacity 100, feeBps 500, split 7000 / 2000 / 1000,
inviteDonations true.

Checks: 7000 + 2000 + 1000 = 10000 ✓; attendeesBps 2000 is in 1000..5000 ✓; price 0.01 BNB ≥ the 0.01 BNB floor ✓.

| Per ticket (0.01 BNB) | bps | BNB |
|---|---|---|
| Platform fee (of gross) | 500 | 0.0005 |
| Net | | 0.0095 |
| Organizer | 7000 of net | 0.00665 |
| Attendance reward pot | 2000 of net | 0.00190 |
| Cause | 1000 of net | 0.00095 |

Full house (100 seats): gross 1 BNB → fee 0.05, organizer 0.665, attendance reward pot 0.190, cause
0.095. If 80 seats check in, `rewardPerSeat` = 0.190 / 80 = 0.002375 BNB, and the 20 no-show deposits
(20 × 0.005 = 0.1 BNB) go to the cause. Each attendee pays 0.015 BNB per seat; a present attendee gets the
0.005 show-up deposit back as soon as the event is Held, plus the reward share if claimed from payout
Thursday, with no time limit.

Compute with integers in wei, floor division, exactly like `_netSplit`:

```bash
python3 - <<'PY'
price, cap, fee, o, a, c = 10**16, 100, 500, 7000, 2000, 1000
gross = price*cap; f = gross*fee//10000; net = gross-f
org = net*o//10000; att = net*a//10000; cause = net-org-att
print(gross, f, org, att, cause)
PY
```

## Flow

1. Preflight ([preflight.md](preflight.md)), creator's `<agentTokenId>`, bans.
2. Collect: title, link, start (convert the user's local time to unix seconds and read it back),
   duration, check-in window, capacity, deposit, price, cause (from `causesPage`, active only),
   split, inviteDonations. Mode is Premiere (`1`). Defaults when the user has no preference: split
   9000/1000/0, window 600 s, inviteDonations false. The title and link the user gives become public
   on-chain text: tell them not to put personal data in them. The user can also fill the form at
   `https://awlin.app/organize/?new=1` and paste its **Use with my Binance agent** request
   ([awlin-site.md](awlin-site.md)). The video must be Vimeo, Wistia or hosted by Awlin; for a hosted
   video the upload happens on the site **after** the event is created and must finish before the
   start (the agent cannot upload).
3. Validate locally (table above) **and the Awlin floors**; refuse on any floor failure.
4. Show a full summary: title, start/end in the user's time zone and UTC, mode, window, capacity,
   deposit and price in BNB, cause name + address, split in bps and in BNB per ticket and at full
   capacity, fee, and: "The split, price, deposit, cause and dates cannot be changed after creation.
   Present attendees claim the show-up deposit once Held; the attendance reward is paid by the same
   `claim` from payout Thursday, with no time limit."
5. Simulate: `cast call --from $ME $C "createEvent((string,string,uint128,uint128,uint32,uint64,uint64,uint32,address,uint8,uint16,uint16,uint16,bool),uint256)(uint256)" "<tuple>" <token> --rpc-url $R`
   (gives the next event id if it would succeed).
6. Preview: `--value 0 --inputData $(cast calldata "createEvent((...),uint256)" "<tuple>" <token>)`. Show,
   ask `Create event "<title>" on <start> (deposit X BNB, ticket Y BNB, split o/a/c, cause <name>)? The
   split cannot be changed later. Reply "Confirmed" to proceed, or "no" to stop.`, execute only after an explicit "Confirmed".
7. After mining, read `eventCount()` / the `EventCreated` log and give the event id and the event page
   `https://awlin.app/event/?id=<id>`. Tell the organizer that the keeper records the event about 1
   minute later (up to about 2), that booking opens after that, and that an event whose video is under
   10 minutes or cannot be measured ends NotHeld with a full refund.

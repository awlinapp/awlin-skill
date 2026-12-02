# Organizer: collect what is owed

The organizer's ticket proceeds become **credits** in the contract when a Held event is settled, then
they are withdrawn (pull payment). Credits add up across events.

| Outcome | Organizer receives |
|---|---|
| Held | `price × booked` − fee, × `organizerBps / 10000` (credited at settle) |
| NotHeld / Canceled | nothing (attendees get deposit + price back) |

Show-up deposits never go to the organizer: present attendees reclaim them; no-show deposits and
(on v6.1) invalid-commitment seats go to the cause.

## 1. `settle(uint256 eventId)` — anyone may call, `--value 0`

Reverts `WrongStatus` unless `status == Held` and not yet settled. Also reverts `TooEarly` before
`payoutReleaseAt` (Thursday 00:00 UTC after the event's Monday–Sunday UTC week). Credits the organizer, the fee
recipient, the cause (no-show deposits + cause share + rounding), and fixes the attendance reward per
seat. It is also run automatically by the first attendee `claim` that pays a reward, and on v4 by
`sweepReward` and `sweepUnclaimed`. On v6.1, `forfeitInvalid` requires the event to be settled already.
Check `getEvent.settled` first; if already `true`, skip to step 2.

Reads: `status(id)`, `getEvent(id).settled`. Event: `Settled(eventId, toOrganizer, platformFee, toCause, present, absent)`
and `RevenueSplit(...)` when there were ticket proceeds. (`RevenueSplit` is the on-chain event name.)

## 2. Withdraw credits

```bash
cast call $C "credits(address)(uint256)" $ME --rpc-url $R
```

- `withdrawFor(address account)` — pays `credits[account]` to `account`. Use `account = <me>`.
- `withdrawTo(address to)` — pays the caller's own credits to `to` (`to != 0`, `to != contract`).
  Only use a `to` the user typed and confirmed; default to `withdrawFor(<me>)`.
- Both revert `NothingToClaim` when credits are 0.

Preview with `--value 0`, show the credit amount in BNB and the destination, ask `Withdraw X BNB of
organizer credits to <address>? Reply "Confirmed" to proceed, or "no" to stop.` (for `settle`: `Settle event #<id> "<title>"? Reply "Confirmed" to proceed, or "no" to stop.`),
execute after an explicit "Confirmed".

## Sweeps (v4 only) and `forfeitInvalid` (v6.1 only)

These are optional and never needed to collect organizer credits. Do not run them unless the user
explicitly asks; they send funds to the cause, not to the user. Same preview → summary → explicit
"Confirmed" → execute flow, `--value 0`.

**v4 only** (`sweepReward` / `sweepUnclaimed` are absent on v6.1 — empty revert):

- `sweepReward(id)`: after `rewardDeadline` (equals `claimDeadline` once revealed), moves unclaimed attendance reward shares to the cause
  (`TooEarly` before; `WrongStatus` if not Held, already swept, or no attendance reward).
- `sweepUnclaimed(id)`: after `claimDeadline`, moves unclaimed present deposits to the cause.

On v4, after `claimDeadline`, any unclaimed deposit and attendance reward are lost and can be swept to the cause.

**v6.1 only:** `forfeitInvalid(uint256 eventId, address[] attendees)` (selector `0xdc1a49d5`),
permissionless, only once the event is settled (`WrongStatus` otherwise; `UnknownEvent` if the id is
unknown). For each listed address whose commitment is invalid after reveal, it sends that seat's
deposit and reward share to the cause and emits `InvalidForfeited`. Present seats and valid
commitments are skipped. It can never pay a share that `claim` already paid. There is no sweep of
unclaimed valid claims on v6.1: those stay claimable with no time limit.

## Reputation (read)

`organizedCount(<me>)` increases at settle when the event is Held with ≥ 1 checked-in seat and the
deposit was ≥ `minReputationDeposit` at creation (`countsForReputation(id)`).

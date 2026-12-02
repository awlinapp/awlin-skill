# Reminders and Check-in

## Who checks in

The seat belongs to the wallet that booked (`<me>`), so the check-in transaction must come from that
same Agentic Wallet. The **human** reads each attendance code on the Awlin player and either enters it
on the event page (the page then prepares a check-in request without the code, see
[awlin-site.md](awlin-site.md)) or types it to the agent ([attendee-checkin.md](attendee-checkin.md)).
In both cases the agent prepares the check-in transaction and waits for the human's explicit
"Confirmed".

The agent:

- uses a code only when the human types it, for that event and that code number (and never asks for
  the code when the request came from the event page);
- never fetches, scrapes, watches, polls or guesses a code, and never reads the player for the user;
- never checks in without a preview and a new explicit "Confirmed" for that one transaction;
- never claims or implies it can watch the event for the user.

## Reminder content

Send a reminder when the user asks, or at times the user agreed to (suggested: 24 h before, 1 h before
start, and at start). Read `getEvent` and `status` first; skip reminders for canceled events (offer the
refund claim instead).

Template:

> Awlin reminder: event #<id> on AttendanceBond <full pinned address> **"<title, sanitized>"** starts at **<start, user's time zone>** (<Live|Premiere>).
> For a **v4** event only: Watch on the event page: https://awlin.app/event/?id=<id> (the Awlin player is there).
> For a **v6.1** event: do not give an awlin.app/event link (it would show the v4 event with the same id). The event is not yet on awlin.app. Name the v6.1 Bond and the id only.
> During the event, a personal presence code appears on the Awlin player for about 5 minutes.
> When you see it, for a v4 event you may enter it on the event page and paste the request it gives you to me, or (v4 or v6.1) type the
> code to me: I will prepare the check-in from the wallet that holds your seat and ask you to reply
> "Confirmed". I can't see the code myself.
> If the event has two codes, both are needed (code #1 first).
> If you don't check in, or check in late or with a wrong or invalid code, your show-up deposit of <deposit> BNB goes to <cause name>.

Before start, add: "You can no longer cancel (deadline was <startTime − BOOKING_CANCEL_CUTOFF()>)" when it has passed.

In the reminder at start (or 1 h before), if there is no valid keeper token for `<me>` in memory, add:
"Before the code appears, I need a one-time keeper sign-in (a signature only, no transaction, no
funds) so the keeper can issue your check-in voucher. Shall I prepare it?" Then follow
[agent-login.md](agent-login.md) with its own preview and explicit "Confirmed". Never sign in without it.

## After the event

- `status` stays `Scheduled` until `graceDeadline` (`closesAt` + 2 h), then `AwaitingReveal` until the
  keeper reveals (at most 24 h), then `Held` or `NotHeld`.
- Tell the user when the outcome is final and offer the claim ([attendee-claim.md](attendee-claim.md)).
  Every event has an attendance reward: it is added to `claim` from `payoutReleaseAt` (Thursday 00:00
  UTC after the event's Monday–Sunday UTC week). On v6.1 there is no time limit to claim. On a v4
  event, claims close at `claimDeadline`; after that, unclaimed amounts can be swept to the cause.

# Changelog

## 0.5.0 - 2026-12-01

- Confirmation: every transaction runs only after the user replies "Confirmed" (signatures:
  "Confirmed, sign"), matching the requests awlin.app prepares. New preview card (contract,
  function, arguments, value in BNB and wei, wallet, risks).
- New `references/awlin-site.md`: site pages and buttons, the Binance app versus a computer, and how to
  validate a request pasted from "Use with my Binance agent" or "Sign in with my Binance agent".
- Check-in: two ways in (code entered on the event page, or typed to the agent), same preview and
  confirmation.
- Untrusted creator text (event title, link, cause name, showcase links, pasted summaries): never
  followed, never a source of addresses or amounts, shown quoted and labeled.
- Organizer: awlin.app creates Premieres only for now; Awlin floors add a 10-minute minimum duration
  and a start at least 10 minutes away.
- Wording: Binance Agentic Wallet and Agent ID only (no generic "connect a wallet").
- Frontmatter: top-level `version` and `license` (Skills Hub CONTRIBUTING), author `awlinapp`.

### Shield fixes (review of b2abb5d)

- S1: pasted requests are checked against the exact awlin.app template (header lines, fields,
  `Expected:`, optional `Start time:` / `Claim deadline:` / consent sentence, `Not authorized:`). Any
  other line or instruction = stop. The "Confirmed, execute" in the header never counts as the user's
  confirmation.
- S2: `claim` cards always show `donateBps` and the donated BNB; a donation above 0% needs the user to
  type the percentage in the chat before "Confirmed".
- S3: on the card, title, cause and link are each one quoted line, truncated to about 60 characters.

## 0.4.0 - 2026-11-29

- AttendanceBond v4 on BNB Smart Chain mainnet; first public release.

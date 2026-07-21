# Trust Tiers & Account Linking

Full frozen contract: [PROTOCOL.md §6](https://github.com/aquariusnetwork9/Aquarius-Road-Department/blob/main/PROTOCOL.md#6-trust-tiers-overview).
This page is a plain-language, user-facing summary — the repo doc is the source of truth if they
ever disagree, and it's deliberately the more detailed of the two.

## Why this exists

A highway-conditions feed doesn't just carry information, it influences where people physically
walk on a PvP anarchy server — a wrong report has real consequences for whoever acts on it. Trust
is earned by the *account*, not assumed from the software — a proxy bot isn't inherently more
trustworthy than a player just because it has to be logged into a real Microsoft account to
connect at all; a player who links their own account gets that exact same guarantee.

## The tiers, from a player's perspective

Lowest to highest trust: **C → B → A → M**.

- **Tier M — maintainer/inspector (highest).** Highway crews who do the physical repair work.
  Everything they report goes live directly: a new hazard, a fix of someone else's report, and —
  the whole point of the role — their own find-it → fix-it → clear-it cycle. An inspector who
  spots a clog, digs it out, and marks it cleared is trusted end to end.
- **Tier A — vouched reporter.** Trusted producers (the project's own fleet bots, or anyone a
  maintainer chooses to vouch for). New hazard reports go live immediately. Marking a hazard
  *resolved* takes additional confirmation, though — spotting a problem while passing through is
  easy to trust; "it's fine now" is a stronger claim that others still weigh in on.
- **Tier B — verified.** Log into the site with Discord and link at least one Minecraft account
  you own (see below). Needs a handful of other verified people to agree before a report goes
  live.
- **Tier C — anonymous.** No linked identity, just your IP. Needs more people to agree than Tier
  B, and is the slowest tier to publish. This is the fallback for someone who doesn't want to
  link an identity, not the default path.

Both `plugin-aquarius`/`plugin-zenith` and `client-fabric` go through the exact same tiers —
trust never depends on which one you're running.

## Linking an account (device-code style, like `gh auth login`)

1. Run the link command in the proxy plugin or the Fabric mod (`/ard link` for the Fabric mod).
   It asks the server for a short code and shows it to you.
2. Open [map.aquariusconnect.org/link.html](https://map.aquariusconnect.org/link.html), enter the
   code, and continue with Discord.
3. You're now linked — Tier B — and get a token back to use for future reports (paste it back in
   with `/ard token <value>` for the Fabric mod).

One Discord identity can link multiple Minecraft accounts (covers legitimate multiboxers),
capped at a small number, and all of them count toward corroboration as a single verified
identity rather than multiple.

## Clearing a hazard

Marking an existing hazard as resolved needs more agreement than reporting a new one —
clearing and raising a hazard are deliberately treated differently, so a single account can't
both create a false alarm and immediately "resolve" it. Tier M is the exception: the repair
crews' fix claims go live directly, since "it's clear now" from the people who physically do the
clearing is fast and cheap for the whole community to fact-check just by traveling the road.

## Moderators

A `moderator` role exists for the day-to-day work of running the review queue and handling
misbehaving Tier B (Discord) identities, so that doesn't all fall on the project owner. Tier C
has no persistent identity to act on — that's the point of it being anonymous. Moderators can't
issue or revoke trust grants themselves, or touch a Tier A/M holder's access — that stays an
**Owner**-only action.

## Status

Live at **https://map.aquariusconnect.org**: Tier A/M/B/C, account linking via Discord, the
moderator role, a Discord-login admin dashboard (no bearer token ever touches the browser), and
support for more than one anarchy server sharing one deployment (2b2t.org and 6b6t.org today) —
trust on one server carries no authority on another.

`website/link.html` is the linking page; `website/admin/` is the moderator/admin dashboard.

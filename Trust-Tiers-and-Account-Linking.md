# Trust Tiers & Account Linking

Full frozen spec: [PROTOCOL.md §6](https://github.com/aquariusnetwork9/Aquarius-Road-Department/blob/main/PROTOCOL.md#6-trust-tiers-identity--aggregation).
This page is a plain-language summary — the repo doc is the source of truth if they ever
disagree.

## Why this exists

A highway-conditions feed doesn't just carry information, it influences where people physically
walk on a PvP anarchy server — a wrong report has real consequences for whoever acts on it.
Trust has to be earned by the *account*, not assumed from the software — a proxy bot isn't
inherently more trustworthy than a player just because it has to be logged into a real Microsoft
account to connect at all; a player who links their own account gets that exact same guarantee.

## The tiers

- **Tier A — vouched.** Holds a live token from an admin-issued, per-holder, instantly-revocable
  registry. Publishes immediately, no corroboration needed. This is how the project's own fleet
  bots work, and how any trusted person or group works — same mechanism either way.
- **Tier M — maintainer.** A narrower grant on that *same* registry, for highway-clearing groups
  who do the physical repair work. Can mark **any** obstruction cleared, not just ones they
  reported — but unlike Tier A, their *new* hazard reports don't auto-publish; those still need
  normal Tier B/C corroboration. Why the split holds up: "I fixed it, it's clear now" is a claim
  the whole community fact-checks within minutes just by traveling the road, so it's safe to
  extend broadly; "there's a new hazard here" is much harder to verify quickly, so unilateral
  publish rights for it stay gated at the normal tier.
- **Tier B — verified.** Logged into the site with Discord, with at least one ownership-verified
  Minecraft UID linked (see below). Needs a handful of distinct *identities* (not accounts/UIDs)
  to corroborate before a report publishes.
- **Tier C — anonymous.** No linked identity. IP-rate-limited, needs more corroboration than
  Tier B, and is the slowest tier to publish. This is the fallback for someone who doesn't want
  to link an identity, not the default path.

Both `plugin-aquarius` and `client-fabric` go through the exact same tiers — trust never depends
on which one you're running.

A group can hold a Tier M token and a separate Tier A token at the same time if warranted —
they're independent grants on the registry, not a ladder you climb.

## Linking an account (device-code style, like `gh auth login`)

1. Run the link command in the proxy plugin or the Fabric mod. It asks the server for a code
   (the server generates it, not the client — same pattern `gh auth login`/Xbox/GitHub device
   flows use, and it avoids the client needing its own collision-safe random source) and shows
   it to you.
2. Open [map.aquariusconnect.org/link.html](https://map.aquariusconnect.org/link.html), enter the
   code, and continue with Discord. The page builds its own Discord login URL from the public
   `GET /link/config` (client id + redirect URI + scope — never the client secret) and carries
   your pending code through the Discord redirect via OAuth's `state` parameter, so there's no
   server-side session for this page at all.
3. Enter the code. Your Minecraft UID is now linked to your Discord identity → Tier B, and you
   get a token back to use for future reports.

One Discord identity can link multiple Minecraft UIDs (covers legitimate multiboxers), capped at
a small number. Critically, **all UIDs under one identity count as a single corroborating
source** — this isn't a special case bolted on, it falls out naturally because the thing counted
per report is the resolved Discord identity itself, not the token or the UID.

## The asymmetric rule for CLEAR reports

Marking an existing hazard as resolved needs a stricter, non-overlapping-source threshold than
reporting a *new* one — clearing and raising a hazard are deliberately asymmetric, not
mirror-image operations. A source that raised a hazard can't also be the one that resolves it
(Tier A/M are the deliberate exception — they can clear unilaterally, same as they publish
unilaterally).

**Reopen accountability:** if a Tier A/M clear gets reopened (re-reported as still present)
within an hour, it's flagged for moderator review instead of just silently going back out as a
fresh report. Doesn't block anything — just makes sure a bad or premature clear leaves a trail.

## Moderator role — sharing the review burden

A third kind of grant on that same registry: `moderator`. It's deliberately **not** a report-
publishing power — it's for the day-to-day work of running the `/moderation` queue (off-y120
anomalies, reopen-accountability flags above) and suspending/reinstating misbehaving Tier B
(Discord) identities, so that doesn't all fall on the project owner alone. Tier C has no
persistent identity to suspend — that's the point of it being anonymous — so a moderator's lever
there is the existing per-IP rate limiting instead.

What moderators can't do: issue or revoke *any* registry token — including new moderator grants
— or pull a Tier A/M token someone was personally vouched for. Those stay an **Owner**-only
action. A moderator who spots a problem with a vouched Tier A/M holder flags it for the owner
rather than acting on it themselves. (If the moderator team grows past a couple of people, worth
revisiting whether a suspension should need more than one moderator to agree — not needed yet.)

## Status

**Live in code (v0.1.5):** the Owner-issued registry — Tier A (`full`), Tier M (`maintainer`),
and `moderator` scopes, all revocable by a public `token_id` rather than the secret itself (the
whole point of revoking is often that you no longer have or trust the holder's copy). `/report`
and `/moderation` both enforce these scopes, and a revocation takes effect on the very next
request — no restart, no cache to clear.

**CLEAR ↔ hazard reconciliation is also live now.** A published CLEAR actually resolves the
hazard it's clearing: query-time reconciliation, nothing deleted — a hazard row is just hidden
while a newer published CLEAR exists at the same spot, and a hazard reported *after* the clear
reappears on its own since it's newer (no separate "reopened" flag needed for visibility). The
asymmetric threshold (`K_CLEAR_FACTOR`) and the non-overlap rule (a source can't both raise and
resolve the same hazard) are enforced too — the non-overlap check took a second attempt to get
right: the obvious approach (exclude stored hazard source-hashes from the clear's count) turned
out to be a silent no-op, because the source hash is deliberately scoped per condition type for
privacy, so a stored HOLE hash for an IP never equals a stored CLEAR hash for that same IP by
design. Fixed by checking live, per-request, whether *this* request's source would have matched
an existing hazard source under the hazard's own cond — same privacy posture, correct result.
Reopening within the 1-hour window now genuinely routes to `/moderation` (a new `reopen` kind,
alongside the existing off-y120 anomaly kind) instead of silently republishing.

**Also tripled the condition decay window** (1h → 3h default) — highway traffic density varies a
lot across the network, and a sparsely-traveled road shouldn't expire before someone else happens
to pass through and refresh it.

**Tier B is live too now (v0.1.6) — the whole trust model in this doc is fully implemented.** The
device-code linking flow above (`/link/init` + `/link/complete`) is real: the server does its own
Discord OAuth token exchange (plain `urllib`, no new dependency) rather than needing a separate
website service, so this works today even though Phase 3's dedicated map site doesn't exist yet.
Moderator suspend/reinstate (`/identity/<discord_id>/suspend`) now has something real to act on —
a suspended identity's tokens simply stop resolving, so reports through them quietly fall back to
Tier C rather than being rejected outright. Tier B gets its own, lower corroboration threshold
than Tier C, since a verified identity is harder to fake at scale than a bare IP.

86 tests green (`python -m unittest discover -s tests -t .`), including a live
issue-a-token → write with it → revoke it → confirm the very next write drops back to anonymous
test, a full clear → suppress → reopen → reappear cycle, and a full link → write as Tier B →
dedup-by-identity-across-two-UIDs → moderator-suspend cycle.

**Linking has a real page now (v0.1.9), and Discord OAuth is actually wired up live (v0.2.0).**
`website/link.html` + `link.js` (part of the Phase 3 public map) replaced the old placeholder-page
language above with the actual flow: code entry → Discord redirect → land back on the same URL →
`POST /link/complete` → Tier B token shown once, copyable. **Live and fully working at
https://map.aquariusconnect.org/link.html** as of 2026-07-19 — the whole account-linking story on
this page works end to end on the real deployment now, not just in tests.

A real bug turned up wiring the live Discord app in: the registry's `--seed-token` bootstrap
re-runs on every process restart, and once the registry DB is persistent (as it is on the real
deployment, unlike every test run) a restart after the first boot hit a UNIQUE-constraint crash.
Fixed in `trust.py` — re-seeding an already-known token now updates it in place instead of
re-inserting, and a token the Owner has explicitly revoked stays revoked even across a restart.
103 tests green.

## Multi-server: every tier is now per-server (v0.2.1)

**One deployment can serve more than one anarchy server** — `map.aquariusconnect.org` now covers
both `2b2t.org` and `6b6t.org` (same highway-network layout, just less of it actually built on
6b6t — no new mechanism needed, the existing `UNBUILT` condition already covers "planned but not
paved"). Adding a server is just a new `geometry/<server>.nether_highways.json` file — the ingest
side already auto-discovered every geometry file per-server since Phase 0.

**Every tier above is scoped to exactly one server.** A Tier A/M/moderator token or a Tier B link
established on 2b2t.org carries zero authority on 6b6t.org, even sharing the same deployment and
registry database — someone trusted on both just holds two separate grants. This was the user's
own call ("we'll do server specific tokens and tiers, keep it simpler that way") — per-server is
the simpler mental model, not an added layer. The **Owner** secret is the one exception and stays
deployment-wide, since it's one operator's bootstrap credential rather than a per-community grant.

Practical effect on the routes above: `/link/init` now takes a `server` alongside `mcUid` (the
producer already knows which server it's connected to); `/registry` issuance requires `server`
too; moderator actions (`/moderation` list, `/identity/.../suspend`) gained a `<server>` path
segment matching the acting token's own scope. `/link/complete` itself didn't need to change at
all — the server rides through automatically from the `/link/init` record, so the browser-side
completion page never needs to know or choose it.

This was deployed to the already-running production instance, not a fresh install, so both
`trust.py` and `identity.py` needed a real migration path (existing tokens/links back-filled to
`2b2t.org`, the only server that could have created them) rather than a wipe. Verified live: the
same Owner-issued token survived the upgrade with its `tokenId` unchanged, now correctly scoped.
118 tests green, including dedicated cross-server-isolation and migration-path tests.

## Admin dashboard: Discord login, no bearer token in the browser (v0.2.2)

Everything above this section was reachable only via raw `curl` with a bearer token in an
`Authorization` header — fine for bots, awkward for a human moderator or the Owner doing
day-to-day queue work. `website/admin/` is a browser dashboard covering the moderation queue,
registry tokens, dashboard-access grants, and identity suspend/reinstate, authenticated by
**logging into Discord**, not by pasting a token.

**A new registry table, `discord_grants`, sits alongside the bearer-token table this whole page
describes.** It grants `moderator` or `admin` scope directly to a `discord_id`, on exactly one
server — no token involved at all. `moderator` means the *identical* thing it always has here:
the two grant paths (a bearer token with `scope: moderator`, or a Discord identity with a
`moderator` dashboard grant) converge on the same authorization check, so a moderator is a
moderator regardless of which credential they showed up with. `admin` is new and dashboard-only —
it can issue/revoke registry tokens (§6.3-equivalent) and grant/revoke `moderator` dashboard
access, both scoped to its own server(s).

**Login reuses the exact same Discord OAuth redirect URI account-linking already uses** —
`website/link.html` — rather than registering a second one. The dashboard sends the browser to
Discord with `state=admin:<nonce>` (the nonce stashed in `sessionStorage` first, as a login-CSRF
guard); Discord's callback lands on `link.html` as always, and its script recognizes the
`admin:` prefix and completes an admin login (`POST /admin/login`) instead of an account link. A
successful login sets a session: a random token, hashed before storage like every other secret in
this project, as an `HttpOnly; Secure; SameSite=Strict` cookie — `SameSite=Strict` alone closes
the CSRF gap on every state-changing dashboard route, since the browser simply won't attach the
cookie to a cross-site request. Sessions are short-lived (12h default) and revocable individually
or per-identity.

**The one thing that stays gated behind the raw Owner secret, even for an existing logged-in
admin: minting or revoking `admin` scope itself.** An admin session can act within its own
server's scope, but can never mint itself (or anyone else) *more* admins — new `admin` grants
always require the raw Owner token. The very first admin grant a deployment ever has is created
the same way the very first registry token is (`--discord-admin DISCORD_ID:SERVER` /
`ARD_DISCORD_ADMINS` at deploy time) — after that, new admins are minted through the dashboard
itself by pasting the Owner token into a dedicated one-off field (kept in page memory only, never
stored, never sent anywhere except that one request).

**Possible future step, not built yet:** a WebAuthn/FIDO2 passkey (a phone or laptop's secure
enclave, gated by a live biometric unlock) bound to the admin's identity, as a second factor
alongside Discord login. Correctly implementing WebAuthn's COSE/CBOR parsing and P-256 ECDSA
signature verification from scratch in pure Python (to keep this project's no-pip constraint) is
real cryptographic surface area that deserves its own dedicated pass rather than being folded
into this change.

160 tests green, including dedicated coverage for cross-server scoping of dashboard grants, the
owner-only admin-mint/revoke boundary, and session creation/expiry/revocation.

## Discord login was actually broken in production for a while (v0.2.4)

The dashboard above shipped, then both `/link` and `/admin` Discord login immediately started
failing live with `token exchange failed: 403 ... error code: 1010`. Discord's API sits behind
Cloudflare, and [Discord's own docs](https://discord.com/developers/docs/reference#user-agent)
say outright that a default HTTP-tool request signature — exactly what Python's `urllib` sends
with no headers set — gets blocked, not just discouraged. `identity.py`'s `discord_exchange()`
had never set a `User-Agent` on either outbound Discord request (token exchange or `/users/@me`),
since nothing in the test suite exercised the real network-calling code path (`fake_discord_verify`
is an injected stand-in). Fixed by sending a real `User-Agent` on both requests, and verified as an
actual fix — not just a code diff — by curling `discord.com/api/oauth2/token` directly from the
production box: a real Discord JSON validation error came back instead of Cloudflare's 1010 HTML
block page. A regression test now mocks `urlopen` to assert the header is always present. A
smaller UX fix rode along: a successful admin login now redirects straight to `/admin/` instead of
pausing on `link.html`'s intentionally plainer OAuth-callback page.

166 tests green as of this fix.

## Bot-authenticated account linking (2026-07-20)

The linking flow above (`/link/init` + `/link/complete`) assumes a *human* completing a Discord
OAuth redirect in a browser. A Discord bot doesn't need that: when someone runs a slash command,
Discord's own gateway/interaction payload already hands the bot a cryptographically-verified
`discord_id` for the caller — a redundant OAuth round-trip through the bot would add zero extra
assurance. `POST /link/bot-complete` is a second, bot-credential-authenticated completion path
(PROTOCOL.md §6.2.1): the bot authenticates *itself* with a first-party `ARD_BOT_SECRET` (same
hashed-flat-set trust class as the Owner secret, narrower scope), supplies the `linkCode` and the
`discord_id` it already has, and gets back a Tier B token plus which `server` the code was for —
so the bot knows exactly which "verified" role to grant, no guessing.

This is what powers **Highway Bot**, a new Discord community server bot (`discord-bot/`, TypeScript
+ discord.js) that provisions and maintains the 2b2t/6b6t community server itself — themed
roles/channels/permissions, onboarding, moderation guardrails — and handles `/link <code>` for
members, granting a per-community role the moment a link completes.

Verified end-to-end against a live local server instance, not just unit tests: wrong bot secret
correctly 401s, a real code completes and returns the right `server`, the same code replayed
correctly fails as "unknown or expired", and — the important check — the issued token was proven
to actually work by using it to submit a real report, which the server correctly attributed to
Tier B (`"tiers": ["B"]`), not anonymous.

## Pragmatic reputation layer (2026-07-20)

The tiers above already ask "how many *independent* sources agree", but nothing previously
questioned *how plausible* an individual claim was on its own — a held Tier B/C credential could
report a location it never actually visited, since nothing proved physical presence. This is a
first, deliberately lighter step toward the reputation layer this page has referenced as
unbuilt-but-planned since the tiers were first designed (PROTOCOL.md §6.1.1) — not the full
cryptographic "blind-token" vision (unlinkable credentials), which remains open for later.

**Travel-plausibility.** The server already re-derives a report's real `(x, z)` for the wire
format's own narrow-waist guarantee, so it now also compares that against the *same pseudonymous
identity's* last claimed position: an implied travel speed beyond a generous threshold (100
blocks/sec — well past even elytra e-bounce peaks) means the newer report doesn't count toward
corroborating anything, plus a small trust penalty. This needed one new capability the design
had deliberately never had before: recognizing "this is the same identity" across *different*
locations over time. That's a real, narrow, explicitly-accepted weakening of the existing "a
source can't be correlated across different condition keys" guarantee — done via a second,
separately-salted hash (never a raw discord_id/IP, same discipline as everywhere else in this
project), used only to remember one thing: an identity's last claimed point.

**Trust-weighted corroboration.** Every identity starts at full weight — a first-time contributor
is affected in no way by any of this. Weight only ever *discounts* from there, down to a floor
(so no identity can be fully silenced), and recovers when a penalized identity's report genuinely
helps corroborate something that reaches publication. `k`-corroboration now sums weight instead
of counting sources flatly.

**Deliberately Tier B/C only.** Tier A/M (the project's own fleet bots) are excluded on purpose —
several distinct bots commonly run behind one shared VPS IP, and travel-plausibility-checking
Tier A would immediately misfire against completely normal fleet operation.

**What this intentionally doesn't do:** reward every past contributor retroactively when a
condition crosses the publish threshold (only the specific report that tipped it over earns
anything — full retroactive credit would need persisting identity-to-specific-report links, a
materially bigger privacy cost than the one "last known point" this version accepts), or
implement true cryptographic unlinkability. Both stay open for a future, bigger pass.

186 tests green (up from 179), including a dedicated suite covering travel-plausibility exclusion,
penalty/recovery, the trust floor, and confirming Tier A's exemption holds.

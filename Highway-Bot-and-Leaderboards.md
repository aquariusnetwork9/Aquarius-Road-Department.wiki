# Highway Bot: Dispatch Center, Radar, and Leaderboards

Highway Bot is the Discord companion to the map — it provisions and runs the 2b2t/6b6t
community server, handles account linking, and now surfaces both a live hazard feed and
recognition for contributors.

## Account linking

`/link <code>` — the code comes from your producer (proxy plugin or client mod) while you're
logged into Minecraft, which is what proves the account is yours. Linking grants Highway Worker
on that server and unlocks its channels.

Linked but missing the role? A background sync re-checks every few minutes and backfills it —
covers linking through [the website](https://map.aquariusconnect.org/link.html) instead of
`/link` (the website mints your Tier B token but doesn't touch Discord itself), or any other case
where the grant didn't take at the time. No need to re-link; it catches up on its own.

**🌐 Interstate Trucker** — a cosmetic grand-prize role for anyone verified (linked, not
suspended) on *every* server ARD covers at once — right now, both 2b2t and 6b6t Highway Worker
together. Same self-healing background sync as above grants it automatically; no command needed.

## 🛰️ Dispatch Center

Four channel groups, all under one category:

- **`#open`** — active dispatch targets (hazards that need a second look, flagged by the trust
  system itself) with a **Claim** button. Claiming assigns it to you; **Mark complete** resolves
  it once you have. Visible to Highway Supervisor, Highway Inspector, and Dispatcher (a
  staff-granted rank for trusted Highway Workers who want to help without needing a full
  Supervisor vouch).
- **`#dispatch-barracks`** — coordination chat for whoever's actively out on a claim.
- **`#closed`** / **`#records`** — resolution history and a full audit log of every claim,
  completion, and expiry.
- **`#<server>-radar`** (new) — a live, rolling summary of *every* report worth knowing about on
  that server, not just the promoted dispatch queue: confirmed blockages, still-unconfirmed
  reports, and player-presence activity. Open to Highway Worker and up, not just
  Dispatch-access roles — this one's for everyone traveling the road, not just the response team.

## Survey & Road Crew: contribution recognition

Two independent, purely cosmetic rank ladders, siloed per server (a 2b2t rank has no bearing on
6b6t and vice versa) — they carry **no extra channel access or dispatch privilege**, just
recognition:

- **Survey** — tracks confirmed hazard reports. `Survey Tech → Surveyor → Senior Surveyor →
  Chief Surveyor` as your confirmed-report count climbs.
- **Road Crew** — tracks completed dispatch repairs. `Crew Member → Crew Leader → Foreman →
  Superintendent`.

Ranks **stack** — every tier you earn, you keep, even after reaching the next one.

On top of the lifetime ranks, each track also runs a **weekly and a monthly race**: whoever's
most active in that window earns a rotating "Top Scout"/"Top Crew" badge, handed off to the new
leader when the period rolls over.

Check standings any time with **`/leaderboard`**.

## Survey credit is opt-in

Road Crew never needs an opt-in — completing a dispatch claim already identifies you (it's how
claiming works at all). Survey credit is different: crediting a *report* means permanently
recording that it was yours, which is a real, deliberate step up from how reports normally work
(anonymous-by-default for casual reporters, no persistent link to your identity otherwise).

Because of that, Survey credit is **off by default**. Run **`/credit on <server>`** to opt in —
from that point on, every confirmed report you make there is credited toward your Survey rank and
the leaderboard. That record is **permanent**, even if you later run `/credit off` — opting out
only stops *future* reports from being credited, it doesn't erase what's already there. Worth
knowing before you turn it on.

## Server administration

`/setup [confirm]` (Admin) — provisions or re-checks the whole server structure (roles,
categories, channels, moderation settings) in one pass; dry-run by default. `/cleanup [confirm]`
(Admin) — finds and removes duplicate roles/channels left behind by drift, also dry-run by
default.

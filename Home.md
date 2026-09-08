# Aquarius Road Department (ARD)

Crowdsourced, real-time **nether-highway conditions** — holes, lava, obsidian roadblocks,
cobwebs, unbuilt gaps, campers — for 2b2t and other anarchy servers.

Reports are produced by AquariusProxy/ZenithProxy plugins and a standalone Fabric client mod,
gated behind a [tiered trust model](Trust-Tiers-and-Account-Linking) (maintainer / vouched /
verified / anonymous), and consumed through a **public map** — no login, no token to view. See
the [repo README](https://github.com/aquariusnetwork9/Aquarius-Road-Department#readme) for the
full pitch and current status.

**🚀 Live at https://map.aquariusconnect.org** — public map, account linking, and (for
moderators/admins) a Discord-login dashboard.

## The one guarantee that matters

**It is impossible to use this network to harvest a player's off-highway coordinates.**

Not "we filter them out" — *unrepresentable*. The wire protocol carries no `(x, z)` field, only
a 1-D on-highway coordinate `(road, seg, along)`; real `(x, z)` is re-derived consumer-side. The
perpendicular offset — the only thing that could triangulate a base — is destroyed on the client
before a report object exists. Full details live in
[PROTOCOL.md](https://github.com/aquariusnetwork9/Aquarius-Road-Department/blob/main/PROTOCOL.md).

Contribution is trust-gated (see the tiers page linked above) to keep the feed honest against
false or spammed reports; the exact mechanics of that gate aren't published.

## Downloads

Each producer publishes its own independently-versioned jar (no single "project version") as a
[GitHub Release](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases) — never
hand-uploaded, GitHub Actions is the only allowed builder of a released jar. **All current
releases are marked Pre-release**: they build and pass CI, but haven't yet been run against a
real server/client — treat them as early builds for testing/feedback, not proven-stable.

| Component | Latest release | Runs against |
|---|---|---|
| `plugin-aquarius` | [plugin-aquarius-v0.1.1](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/plugin-aquarius-v0.1.1) | AquariusProxy |
| `plugin-zenith` | [plugin-zenith-v0.1.1](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/plugin-zenith-v0.1.1) | stock ZenithProxy |
| `client-fabric` | 5 parallel releases, one per MC version (1.21.4, 1.21.5, 1.21.8, 1.21.10, 1.21.11) | Minecraft, version-locked |

`client-fabric` publishes one release per MC version rather than a single "latest" — it's a real
Fabric mod, version-locked unlike the two MC-agnostic proxy plugins.

## The public map

Reads are fully public — `/geometry` and `/conditions` (and its `/stream`) carry no auth check at
all, just per-IP rate limiting. This was the goal from the start ("Google-Maps-style
consumption"), not a compromise. *Writes* stay trust-gated. The map itself (`website/`) is plain
static files with no build step, rendered with a vendored copy of Leaflet (`CRS.Simple`, no
basemap tiles — this is an abstract highway-network plane, not a real map), including live
cursor coordinates, road labels, and zoom out to the world border.

A Discord-login admin/moderator dashboard (`website/admin/`) covers the moderation queue and
identity management for anyone holding that role on a given server — no bearer token ever
touches the browser.

Privacy policy + terms of service are published at `website/privacy.html` / `website/terms.html`.

## The collector plugin + Fabric client mod

`plugin-aquarius/` (AquariusProxy) and `plugin-zenith/` (the same plugin, generated for stock
ZenithProxy from one shared source tree) report highway conditions from a headless proxy bot —
LAVA/COBWEB/HOLE sampling and behavioral obstruction detection (a sustained-stall watchdog, no
block-type blacklist needed). Both are GitHub-Actions built and CI-verified; **not yet
runtime-tested on a live server** — goldfarm verification is the standing next step before either
gets a real tagged release.

`client-fabric/` is a standalone Fabric mod (own `ClientModInitializer`, no coupling to any
utility client's internal addon API) that both submits reports (a Fabric-native port of
`plugin-aquarius`'s reporter) and adds the one feature nothing else in this project provides: a
**hazard-ahead HUD** showing the nearest upcoming hazard on your current road, in-game, no
alt-tabbing to the map. Shipped at MC 1.21.4 and ported forward through 1.21.5 → 1.21.8 → 1.21.10
→ 1.21.11 as Mojang's own versions moved. Builds clean locally and via CI; **not yet
runtime-tested on a live server**.

**🆕 Live local hazard alert + addon API.** Detection of your *own* obstruction now fires
instantly, on-screen, with zero network round-trip — and is exposed as a plain Fabric event any
other mod (a Meteor addon, an optional Baritone auto-avoid) can hook into directly. See
[Local Hazard Alert & the Addon API](Local-Hazard-Alert-and-Addon-API) for the full rundown.

`discord-bot/` ("Highway Bot") provisions and maintains a themed Discord community server for
2b2t/6b6t, handles `/link <code>` account linking, and runs a live Dispatch Center — a hazard
queue with claim/complete buttons, a per-server radar feed of every report, and Survey/Road Crew
contribution leaderboards. See [Highway Bot & Leaderboards](Highway-Bot-and-Leaderboards) for the
full rundown.

## Repo layout

The wire protocol, schema, geometry data, the reference client math, the three producer plugins,
and the public map website are public — see the
[repo README](https://github.com/aquariusnetwork9/Aquarius-Road-Department#readme) for the
current breakdown. The ingest/moderation/trust service that actually enforces the protocol runs
as deployed infrastructure and isn't published in a public repo.

`client-fabric/` is a standalone Fabric mod rather than separate Meteor/RusherHack/LambdaClient
addons — those clients are themselves Fabric mods, so a mod built only against stable
Fabric/Fabric API hooks loads alongside any of them (or none) without coupling to any one
client's unstable internal addon API.

## Wiki pages

- [Trust Tiers & Account Linking](Trust-Tiers-and-Account-Linking) — Tier A/M/B/C and Discord +
  MC-UID linking, from a user's perspective
- [Highway Bot & Leaderboards](Highway-Bot-and-Leaderboards) — Dispatch Center, the radar feed,
  and the Survey/Road Crew contribution ladders
- [Local Hazard Alert & the Addon API](Local-Hazard-Alert-and-Addon-API) — the live, zero-latency
  local HUD alert, the public event API for other mods, and the optional Baritone auto-avoid

For anything not covered here, the source of truth is the repo itself, particularly `README.md`
and `PROTOCOL.md`.

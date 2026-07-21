# Aquarius Road Department (ARD)

Crowdsourced, real-time **nether-highway conditions** — holes, lava, obsidian roadblocks,
cobwebs, unbuilt gaps, campers — for 2b2t and other anarchy servers.

Reports are produced by AquariusProxy/ZenithProxy plugins and (eventually) a standalone Fabric
client mod, gated behind a [tiered trust model](Trust-Tiers-and-Account-Linking) (vouched /
maintainer / verified / anonymous), and consumed through a **public map** — no login, no token to
view. See the
[repo README](https://github.com/aquariusnetwork9/Aquarius-Road-Department#readme) for the
full pitch and current status.

## The one guarantee that matters

**It is impossible to use this network to harvest a player's off-highway coordinates.**

Not "we filter them out" — *unrepresentable*. The wire protocol carries no `(x, z)` field, only
a 1-D on-highway coordinate `(road, seg, along)`; real `(x, z)` is re-derived consumer-side. The
perpendicular offset — the only thing that could triangulate a base — is destroyed on the client
before a report object exists. Full details live in
[PROTOCOL.md](https://github.com/aquariusnetwork9/Aquarius-Road-Department/blob/main/PROTOCOL.md).

## Client IP resolution behind a reverse proxy (2026-07-20)

`server/highway_conditions.py` now distinguishes a request's real origin address from the
address of a local reverse proxy sitting in front of it. When a connection arrives from a
trusted peer (loopback by default — matches the production Cloudflare tunnel), `CF-Connecting-IP`
(falling back to `X-Forwarded-For`) is used instead of the raw socket address; otherwise the raw
socket address is used and those headers are ignored. IPv6 addresses are bucketed at `/64`.
Configurable via `--trusted-proxy` / `ARD_TRUSTED_PROXIES` (see README.md) for deployments where
the reverse proxy runs on a separate host. 203 tests green.

## Moderator quash + suspend-retract (2026-07-21)

Two new moderator-scoped actions, both server-scoped like everything else `moderator`/`admin`
already covers:

- **`POST /moderation/quash`** — removes one specific published condition (`road`, `seg`,
  `along`, `cond`) outright, logged to the moderation queue (`kind: "quash"`) for the same audit
  trail a reopen flag already gets.
- **Suspending a Tier B identity now also retracts its past corroborations** — every currently
  active condition it contributed a source to on that server is re-evaluated immediately (the
  source is removed) rather than lingering until `TTL`. `POST /identity/<server>/<id>/suspend`'s
  response gained a `retracted` count.

217 tests green (up from 203).

## Downloads (2026-07-20)

Each producer publishes its own independently-versioned jar (no single "project version") as a
[GitHub Release](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases) — never
hand-uploaded, GitHub Actions is the only allowed builder of a released jar. **All current
releases are marked Pre-release**: they build and pass CI, but haven't yet been run against a
real server/client (goldfarm for the two proxy plugins, an actual Minecraft session for the
Fabric mod) — treat them as early builds for testing/feedback, not proven-stable.

| Component | Latest release | Runs against |
|---|---|---|
| `plugin-aquarius` | [plugin-aquarius-v0.1.1](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/plugin-aquarius-v0.1.1) | AquariusProxy |
| `plugin-zenith` | [plugin-zenith-v0.1.1](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/plugin-zenith-v0.1.1) | stock ZenithProxy |
| `client-fabric` | 5 parallel releases, one per MC version — see below | Minecraft, version-locked |

**`client-fabric` publishes one release per MC version, not a single "latest"** — it's a real
Fabric mod (version-locked, unlike the two MC-agnostic proxy plugins), and this mod has actually
been ported through and rebuilt for 5 versions so far (2026-07-20). Every one of those 5 is
published in parallel so a player picks whichever matches their own game version:

| MC version | Release |
|---|---|
| 1.21.4 | [client-fabric-v0.1.0+1.21.4](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/client-fabric-v0.1.0+1.21.4) |
| 1.21.5 | [client-fabric-v0.1.0+1.21.5](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/client-fabric-v0.1.0+1.21.5) |
| 1.21.8 | [client-fabric-v0.1.0+1.21.8](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/client-fabric-v0.1.0+1.21.8) |
| 1.21.10 | [client-fabric-v0.1.0+1.21.10](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/client-fabric-v0.1.0+1.21.10) |
| 1.21.11 | [client-fabric-v0.1.0+1.21.11](https://github.com/aquariusnetwork9/Aquarius-Road-Department/releases/tag/client-fabric-v0.1.0+1.21.11) |

Each was built by dispatching the publish workflow against the real historical commit where
the mod actually targeted that version (a short-lived branch, deleted right after — never a
hand-built jar). The tag embeds the MC version (`v<mod version>+<mc version>`, matching Fabric
API's own convention) since this mod's own version hasn't changed between ports — a bare
`v0.1.0` alone wouldn't tell two different MC builds apart.

`server/`, `website/`, and `discord-bot/` aren't distributed as downloadable artifacts — they're
deployed services, not something installed into a client.

## The public map (Phase 3)

**Reads are public — locked in 2026-07-19, no fallback tier planned.** `/geometry`,
`/conditions` (and its `/stream`) carry no auth check at all, just per-IP rate limiting. This was
the goal from the start ("Google-Maps-style consumption"), not a compromise. *Writes* stay exactly
as tiered as they always were — only the read side opened up.

The map itself (`website/`) is plain static files served by the same ingest process, with no
build step and no new wire concepts: it's just another consumer of `/geometry` and `/conditions`,
the same routes any producer or bot would use, rendered with a vendored copy of Leaflet
(`CRS.Simple`, no basemap tiles — this is an abstract highway-network plane, not a real map) and
refreshed via SSE as a "something changed, go refetch" nudge rather than an incremental patch feed
— the authoritative, already CLEAR-reconciled list always comes straight from `/conditions`.

One knock-on fix worth knowing about: `/moderation` submission used to piggyback its auth
requirement on the read gate (any read token could submit). Now that reads need no token at all,
it has its own explicit rate limit instead — otherwise opening reads would have quietly opened the
moderation queue to unlimited spam too.

**Known gap, called out rather than hidden:** report severity (`sev`) is validated on the wire but
`Store` doesn't persist or aggregate it anywhere yet — there's no real per-hazard severity signal
for the map to size or color markers by until that's added server-side.

**Production secret handling hardened (v0.1.8)** ahead of the first real public deployment: the
Owner token, seed tokens, and Discord client secret can now be supplied as environment variables
(`ARD_OWNER_TOKEN` / `ARD_SEED_TOKENS` / `ARD_DISCORD_CLIENT_SECRET`) instead of CLI flags, so a
systemd `ExecStart=` line carries no secrets visible to `ps aux` on a shared box — additive with
CLI flags, never overriding them, so local/dev usage is unaffected.

**🚀 LIVE at https://map.aquariusconnect.org (2026-07-19).** Public map + read API, hosted on a
box in the existing Aquarius fleet, exposed via a Cloudflare named tunnel (no open inbound port
on the box itself, TLS terminated at Cloudflare's edge). Backend + `cloudflared` both run as
systemd services and come back up automatically on reboot. Discord OAuth (Tier B linking) is now
wired up and working live too.

**Now serving two servers: 2b2t.org AND 6b6t.org (v0.2.1).** One deployment, one shared registry
DB — adding a server was just a new `geometry/6b6t.org.nether_highways.json` file (same road
layout as 2b2t, just less of it actually paved on 6b6t; the existing `UNBUILT` condition already
covers that, no new mechanism needed). Every trust grant (Tier A/M/moderator, Tier B links) is
scoped to exactly one server now — trust doesn't cross servers even within one deployment, only
the Owner secret stays deployment-wide. See [Trust Tiers & Account
Linking](Trust-Tiers-and-Account-Linking) for the full scoping model.

**A browser admin dashboard, gated by Discord login (v0.2.2).** `website/admin/` covers the
moderation queue, registry tokens, dashboard-access grants, and identity suspend/reinstate — the
whole surface that used to mean raw `curl` with a bearer token. Sign in with Discord instead;
access comes from a new `discord_grants` registry entry (`moderator` or `admin`, per server,
[see the tier doc for the full boundary](Trust-Tiers-and-Account-Linking)) rather than a token
ever touching the browser. Minting a *new* admin always still requires the raw Owner secret, even
for an existing logged-in admin — a dashboard session can act within its own scope but can never
mint itself more power. **🚀 LIVE at https://map.aquariusconnect.org/admin/** —
the Owner's own Discord identity is bootstrapped as `admin` on both 2b2t.org and 6b6t.org.

**Restyled to match ABM's Mission Control (v0.2.3).** Same dark palette, Space Mono/Sora type,
glowing accent dots, and hover-lift card rows as Aquarius Bot Manager's own dashboard — scoped
entirely to `website/admin/admin.css` (loaded only on this page), so the public map and account-
linking pages keep their existing look.

**A real production outage, found and fixed live (v0.2.4).** Both `/link` and `/admin` Discord
login broke with `token exchange failed: 403 ... error code: 1010` right after the dashboard
shipped. Root cause: Discord's API sits behind Cloudflare, and
[Discord's own docs](https://discord.com/developers/docs/reference#user-agent) say a default
HTTP-tool request signature (`Python-urllib/...`, no `User-Agent` at all) gets blocked outright —
`identity.py`'s `discord_exchange()` had never set one on either outbound request. Fixed by
sending a real `User-Agent`, verified by curling Discord's token endpoint directly from the
production box (a real Discord JSON validation error came back instead of Cloudflare's 1010 HTML
page), and regression-tested with a mocked `urlopen` so this can't silently come back. A
successful admin login now also redirects straight to `/admin/` instead of pausing on
`link.html`'s plainer OAuth-callback page, which read as landing somewhere stale mid-flow.

**Privacy policy + terms of service, published and linked everywhere (v0.2.5).**
`website/privacy.html` / `website/terms.html` — required for the Discord app's own settings, but
written to actually hold up to reading: what's collected (the Discord `identify` scope → only a
numeric user ID, never email; a linked Minecraft UID; IP/Discord ID used transiently and
in-memory to compute salted corroboration hashes that are never stored raw), and, more to the
point, what's *structurally impossible* to collect at all — real coordinates, per [the one
guarantee that matters](#the-one-guarantee-that-matters) above. No analytics, no third-party
trackers, nothing sold or shared, and no plan to change that. Terms cover the obvious:
free/as-is, reports are best-effort community data not verified fact, no warranty, acceptable-use
and revocable-access basics. Linked from the map footer, the link page, and the admin
sign-in gate.

## The public map, part two: reading the terrain (v0.2.6–v0.3.0)

A run of small map-usability passes, each shipped and verified live before the next:

- **Cursor coordinates + ring-road labels (v0.2.6).** The topbar showed the world `(x, z)` under
  the cursor, and every ring road got a label ("5k RR", "farlands RR", ...) at its topmost point —
  derived from the ring's own already-curated name in the geometry data (stripping the trailing
  dig-dimension note, normalizing "ring road" → "RR") rather than reformatted from its raw radius,
  since the non-round rings (the farlands loop is ~1,568,852 blocks out) would otherwise get an
  ugly derived number instead of their real name.
- **Reworked into a Google-Maps-style live label system (v0.2.7),** after the user asked for
  something closer to how Google Maps actually behaves. The coordinate readout became a tooltip
  that follows the cursor directly instead of a fixed topbar field, and every road's label is now
  recomputed on every pan/zoom (rAF-throttled) via Liang-Barsky segment/viewport clipping — so a
  label sits wherever that road actually is on screen right now, including deep out along a long
  ray highway where it wasn't visible at all before. One label per road (the first segment with a
  non-empty visible clip), so a 4-edge ring or the near-spawn grid doesn't turn into a pile of
  duplicate labels.
- **Axis rays get a compass label, not their raw dig-width name (v0.2.9).** The `axis` category
  combines all 8 cardinal/diagonal rays into just 2 road entries, so its `name` field
  ("Cardinals (6x4) + Diagonals (7x4) dug") is dig-width metadata, not a road name worth showing.
  Axis roads now render a bare compass direction (N/S/E/W/NE/SE/SW/NW), computed from which side
  of spawn the currently-visible clipped point is actually on.
- **Zoom range opened up (v0.3.0).** `minZoom` went from -4 to -14 — the network reaches all the
  way to the world-border ring (~3.75M blocks) and now has labels the whole way out, so there's a
  real reason to let someone scroll all the way there manually. The *default* view still lands one
  step further out than a tight fit of everything, floored so it doesn't chase those far
  world-border points down into shrinking the near-spawn cluster everyone actually cares about to
  a speck.

Every step here was verified against the real production geometry JSON with a disposable Node.js
harness re-implementing the same clipping/labeling logic before shipping — there's no browser
automation available in this environment, so this substitutes for a manual click-through.

## The collector plugin: hardened, ported to stock ZenithProxy, GitHub-built (2026-07-20)

`plugin-aquarius/` went from "compiles, never runtime-tested" to hardened and CI-verified in one
pass:

- **LAVA/COBWEB condition sampling implemented** (was a `TODO(goldfarm)` stub) — identity-checked
  against `BlockRegistry.LAVA`/`COBWEB`, the same pattern `World.isWater()` already uses
  elsewhere in the fork, not a name-string match, so it stays correct across MC block-ID
  renumbering.
- **A real bug fixed**: the resend-throttle used to commit *before* a report was actually sent.
  A transient network blip silently burned that observation's resend window — and since a
  highway bot typically passes a given segment only once per direction, a real hazard could go
  entirely unreported. The throttle is now read-only at enqueue time; it only commits once a
  flush is confirmed delivered (HTTP 200).
- **Live config-reload gap fixed**: editing `ingestUrl`/`token` through a live config edit (this
  project's whole control-plane is built around exactly that) used to silently keep talking to
  the stale endpoint/credential until a full plugin off/on toggle. Now it diffs and rebuilds
  automatically, and the old HTTP client is released instead of left for GC.
- **Self-DoS guard**: `flushIntervalTicks`/`resendSeconds` are floored (1s/10s) so a
  misconfigured value can't turn a well-behaved network contributor into a flood against its own
  ingest service.

**`plugin-zenith/` (new): the same plugin, recompiled against stock ZenithProxy.** It has no
source of its own — `plugin-aquarius/src` is the single source of truth, and a Gradle task
(`generateZenithSources`) copies it at build time, rewriting the AquariusProxy-fork package
prefix and the one branded plugin-entrypoint type (`AquariusProxyPlugin` → `ZenithProxyPlugin` —
the fork renamed the type itself, not just its package) back to stock names. A fix to the
reporting/obstruction logic only ever needs to happen once. Verified with a real local build
against a real `ZenithProxy.jar`.

**Both are now GitHub-Actions built and CI-verified**, matching the project's standing "GitHub
is the only thing that builds a released jar" rule. Each workflow pins to its declared MC
version's `+java.<mc>` release channel (not "latest") when downloading the AquariusProxy/
ZenithProxy API jar to compile against; publishing is `workflow_dispatch`-only with
per-component release tags (`plugin-aquarius-v...` / `plugin-zenith-v...`) so releases don't
collide in this monorepo's shared tag space. Both build workflows have run green on real
GitHub-hosted runners, downloading and compiling against the actual currently-published
releases — not just a local jar someone happened to have on disk.

Still open: **neither plugin has been live-tested on a real server yet** — per the project's
goldfarm-first standing order, that's the next step before either gets an actual tagged release.

## Highway Bot + a pragmatic reputation layer (2026-07-20)

**`discord-bot/` (new): "Highway Bot"** provisions and maintains a themed Discord community
server for 2b2t/6b6t (roles, channels, permissions, onboarding, moderation guardrails) and
handles `/link <code>` — completing an account link via a new bot-authenticated path
(`POST /link/bot-complete`) that trusts the bot's own credential plus Discord's
gateway-verified caller identity, skipping a redundant OAuth round-trip. Verified end-to-end
against a live server: wrong secret rejected, valid code completes and returns the right
`server`, replay correctly fails, and the issued token was proven to actually authenticate a
real report as Tier B.

**A first, pragmatic step toward the long-planned reputation layer** also shipped: travel-
plausibility checking (an identity claiming two positions further apart than physically
possible in the elapsed time doesn't corroborate anything) and trust-weighted corroboration
(repeat bad patterns get discounted, first-time contributors are unaffected). Not the full
cryptographic "blind-token" vision — a deliberately smaller, reviewable step; see
[Trust Tiers & Account Linking](Trust-Tiers-and-Account-Linking) for the full writeup and what
this intentionally does *not* do yet. 186 tests green.

## Road-set radius widened to 100k (2026-07-20)

`NEAR_SPAWN_RADIUS` moved from `50000` to `100000` — the spatially-tiered road-set policy
(PROTOCOL.md §3) now allows automatic reporting on `ring`/`diamond`/`grid` roads out to and
including the 100k ring road, not just the 50k one. Cardinals/diagonals (`axis`) were already
unrestricted out to the world border and stay that way; beyond 100k, `axis` is still the only
reportable category. In practice this newly opens the 55k, 62.5k, and 100k ring roads to
automatic reporting — they previously fell in the axis-only zone.

Since `nearSpawnRadius` is served live by `GET /geometry/<server>` rather than hardcoded in the
Java/JS clients (see `Geo.java`'s `regionAllows`), every client picks up the new radius
automatically with no client-side release needed. 187 tests green.

## Phase 4: the Fabric client mod ships its first pass (2026-07-20)

**`client-fabric/` (new)**: a standalone Fabric mod — own `ClientModInitializer`, only stable
Fabric/Fabric API hooks, no coupling to Meteor/RusherHack/LambdaClient's internal addon APIs, so
it loads for any player regardless of which (if any) of those they also run. Two things ship in
this first pass:

- **The hazard-ahead HUD** — the one feature nothing else in this project provides. The proxy
  plugins are bots with no human watching a screen, and the public map website needs alt-tabbing
  out of the game; this polls the fully-public `GET /conditions/<server>` (no token, per the
  2026-07-19 read-policy lock-in) every few seconds and shows the nearest upcoming hazard on the
  road you're currently traveling, filtered to your direction of travel. Reuses the server's own
  already-re-derived `x`/`z` on each condition (the same data the map website plots) rather than
  reimplementing segment interpolation client-side. On by default, independent of report
  submission — a pure read with zero privacy cost.
- **Report submission**, a Fabric-native port of `plugin-aquarius`'s reporter module — identical
  gate order and LAVA/COBWEB/HOLE/obstruction-detection logic, only the AquariusProxy bot-state
  accessors changed to Fabric's `MinecraftClient`/tick-event/world APIs. `Geo.java`/`Report.java`
  are the literal same files as `plugin-aquarius`'s. Off by default (opt-in); `/ard link` +
  `/ard token` close the account-linking loop (no server-side callback hands a finished Tier B
  token back to the originating client, so the human copies it from the website once).

**Shipped at MC 1.21.4, ported forward to 1.21.11 the same day** — its own upgrade cadence,
deliberately independent of `plugin-aquarius`/`plugin-zenith`'s separate `mc=1.21.4` property
(a different concern: which AquariusProxy/ZenithProxy protocol-compatibility release channel to
compile against, not a real Minecraft client version a player installs Fabric Loader into). The
port carried two real API migrations, both confirmed via an actual rebuild rather than assumed:

- **HUD render hook**: the classic `HudRenderCallback` (the only working option at 1.21.4 — its
  replacement wasn't introduced until MC 1.21.6) → `HudElementRegistry`/`VanillaHudElements`.
- **`ClickEvent`**: became a sealed interface with nested record types as of ~1.21.5 — the old
  `new ClickEvent(Action, String)` constructor no longer compiles; now `new
  ClickEvent.OpenUrl(URI.create(url))` (a `URI`, not a `String` — caught by an actual compile
  failure on the first pass, not assumed from documentation alone).

1.21.11 is the last MC version before Mojang's date-based (`26.x`) numbering (and the last
"obfuscated" one — Loom still builds it via the `fabric-loom-remap` plugin variant for exactly
that reason). **Roadmap**: keep bringing this forward as Mojang ships new versions, eventually
onto `26.x`. Not a hand-rolled multi-source-set project — a proper multi-version tool (e.g.
Stonecutter) is the intended path once there's a real need to support two versions at once.

Verified via a full local `./gradlew build` (clean, no warnings), then **GitHub-Actions built
too** — `client-fabric-build.yml`/`client-fabric-publish.yml` mirror the two proxy plugins' CI
pattern (path-scoped triggers, dependency-graph submission, a namespaced `client-fabric-v...`
release tag), simpler than theirs since Loom pulls Minecraft/Yarn/Loader/Fabric API straight from
public Maven repos instead of a proprietary API jar. Verified green on a real GitHub-hosted
runner. **Not yet runtime-tested on a live server** — that's the necessary next step, the
human-run equivalent of the proxy plugins' goldfarm-first standing order.

## client-fabric: ported to 1.21.5 + a hardening pass (2026-07-20)

Continuing the version roadmap: **1.21.4 → 1.21.11 → 1.21.5 (here) → 1.21.8 next → 1.21.10
after that** — walking the range deliberately one hop at a time rather than jumping straight to
newest, so each hop's real API drift gets caught and fixed instead of skipped over.

**The HUD registration API turns out to be genuinely different at every hop found so far**,
each confirmed against the actual javadoc for that exact version rather than assumed:

| MC version | HUD API |
|---|---|
| 1.21.4 | `HudRenderCallback` (the only option) |
| 1.21.5 | `HudLayerRegistrationCallback` + `LayeredDrawerWrapper.attachLayerBefore(IdentifiedLayer.CHAT, id, layer)` — `HudRenderCallback` still exists but is already deprecated in favor of this |
| 1.21.11 | `HudElementRegistry.attachElementBefore(VanillaHudElements.CHAT, id, element)` (introduced at 1.21.6) |

`(DrawContext, RenderTickCounter)` is the one render-method signature that's stayed constant
across all three, so `HazardHudElement.render` itself never needed to change — only the
entrypoint's registration call, each time.

**A hardening pass** alongside this port fixed several real gaps found by re-reading every file
critically rather than trusting the first pass:

- **No logging existed anywhere** — geometry-fetch, report-POST, and HUD-poll failures were all
  silently swallowed (`catch (Exception ignored)`). Added SLF4J logging at each point.
- **Geometry never refreshed after first load** — a server-side geometry/policy change (this
  project made exactly one this same session, widening `NEAR_SPAWN_RADIUS`) needed a client
  restart to reach an already-running player. `GeoCache` now re-fetches every 10 minutes even
  once loaded, keeping the last-known-good geometry if a refresh attempt fails.
- **The HUD fetched the whole network's conditions on every poll** instead of using the
  `GET /conditions/<server>?road=` filter PROTOCOL.md §7 already documents — simply never wired
  up. Now filtered server-side to the player's current road.
- **A corrupt `ard.json` was silently discarded and overwritten with defaults** — including
  whatever token was in it, with no indication anything went wrong. Now backed up to
  `ard.json.bad` with a logged warning before being replaced.
- **`/ard token` didn't trim** a pasted value — a stray leading/trailing space from a browser
  copy-paste would silently break auth with no diagnosable symptom.
- The shared network executor went from 2 to 3 threads (geometry poll, report flush, HUD poll,
  and an on-demand `/ard link` call can all legitimately want one at once), the `IngestClient`
  is now explicitly closed on `CLIENT_STOPPING` rather than just the executor being shut down,
  and a missing `ObstructionWatcher.reset()` on one early-return was filled in for consistency.

Verified via a full local `./gradlew build` and green on GitHub Actions. **Still not yet
runtime-tested on a live server.**

## client-fabric: ported to 1.21.8 (2026-07-20)

Continuing the roadmap: 1.21.4 → 1.21.11 → 1.21.5 → **1.21.8** → 1.21.10 next. HUD registration
reverts to `HudElementRegistry`/`VanillaHudElements` (introduced at 1.21.6, replacing the
1.21.5-era `HudLayerRegistrationCallback`/`LayeredDrawerWrapper`) — confirmed identical to the
1.21.11 shape via the real fabric-api javadoc for `0.136.1+1.21.8`, not just assumed from the
1.21.11 precedent. `ClickEvent`'s sealed-interface shape (settled as of ~1.21.5) is unchanged.
Verified via a full local `./gradlew build` and green on GitHub Actions. Still not yet
runtime-tested on a live server.

## client-fabric: ported to 1.21.10 (2026-07-20)

Completing the roadmap: 1.21.4 → 1.21.11 → 1.21.5 → 1.21.8 → **1.21.10**, the last stop before
returning to the already-shipped 1.21.11. No Java changes needed this hop — 1.21.10 sits
bracketed between two already-confirmed versions (1.21.8 and 1.21.11), and the real fabric-api
javadoc for `0.138.4+1.21.10` confirms `HudElementRegistry`/`VanillaHudElements` is unchanged
there too. `ClickEvent`'s sealed-interface shape is likewise unchanged. Verified via a full
local `./gradlew build` and green on GitHub Actions. Still not yet runtime-tested on a live
server — the mod now builds clean across the entire 1.21.4–1.21.11 range it set out to cover.

## Repo layout

One repo, one frozen protocol, several independent producers/consumers — each with its own
build tooling, none trusting another's code, all honoring the same wire contract:

| Path | What it is | Status |
|---|---|---|
| `PROTOCOL.md`, `schema/` | the frozen wire contract | done |
| `server/` | ingest/aggregation service (pure Python stdlib) | Phase 0–1 done incl. the full trust model (Tier A/M/B/C) |
| `website/` | the public map (Phase 3) | done — served by `server/`, no login to view |
| `plugin-aquarius/` | AquariusProxy collector plugin (Java) | hardened + CI-built, awaiting goldfarm verification |
| `plugin-zenith/` | same plugin, generated for stock ZenithProxy | hardened + CI-built, awaiting goldfarm verification |
| `client-fabric/` | standalone Fabric client mod | Phase 4, report producer + hazard-ahead HUD shipped, CI-built, awaiting live-server verification |
| `discord-bot/` | "Highway Bot" — community server provisioning + `/link` | live-verified linking flow, server provisioning in use |

`client-fabric/` is a standalone Fabric mod rather than separate Meteor/RusherHack/LambdaClient
addons — those clients are themselves Fabric mods, so a mod built only against stable
Fabric/Fabric API hooks loads alongside any of them (or none) without coupling to any one
client's unstable internal addon API. One codebase, and room for a real custom UI.

## Wiki pages

- [Trust Tiers & Account Linking](Trust-Tiers-and-Account-Linking) — Tier A/M/B/C and Discord +
  MC-UID linking

This wiki is just getting started — expect it to fill in alongside the phases above. Planned
pages: **Server Deployment**, **Plugin/Addon Dev Guide**, **Roadmap**.

For anything not yet written here, the source of truth is the repo itself, particularly
`README.md` and `PROTOCOL.md`.

# Local Hazard Alert & the Addon API

The Fabric client mod (`client-fabric/`) already had the [hazard-ahead HUD](Home#the-collector-plugin--fabric-client-mod)
— the nearest *crowdsourced, published* hazard on your road. This page covers a different,
newer thing: **your own client noticing something is wrong right now, in front of you,
independent of the network entirely** — plus opening that detection up so other mods can act on
it too.

## Why this exists

The crowdsourced HUD line is a network round-trip: your client detects a stall, submits a
report, and only shows anything once that report clears [trust-tier corroboration](Trust-Tiers-and-Account-Linking)
and gets published. For a solo Tier C player, that can take a while — or never happen at all. And
detection itself only ran when report submission (`/ard reporting on`, off by default) was
turned on, so out of the box, nobody got any of this.

None of that latency or gating is actually necessary for *your own* obstruction — your client
already knows, the instant it happens, that you've been stalled dead in your tracks for a few
seconds on a road it can see is otherwise clear. So that detection now runs unconditionally, and
feeds two things directly.

## The local alert (on by default)

A second HUD line — `⚠ LOCAL: full blockage right here -- sev 2` (or `partial blockage (lanes
-1..3)`) — appears the moment a stall is confirmed, sitting above the crowdsourced line. Same
underlying stall-watchdog and lane-collision scan the network reporter uses (so it agrees with
whatever eventually gets reported), just delivered with zero network dependency. Toggle it with
`ard.json`'s `hud.localAlertEnabled` if you'd rather not see it — it's independent of both the
crowdsourced HUD toggle and `/ard reporting`.

## The addon API

The detection is also fired as a plain [Fabric API](https://fabricmc.net/) event, so any other
Fabric mod — a Meteor addon, a minimap, a sound/TTS alert mod, someone else's Baritone
integration — can react to it without waiting on ARD to build that feature itself, and without
any special access ARD doesn't hand out to everyone equally:

```java
LocalHazardEvents.DETECTED.register(hazard -> {
    // hazard.fullyBlocked(), hazard.laneMin()/laneMax(), hazard.severity()
    // hazard.x()/y()/z(), hazard.headingX()/headingZ(), hazard.perpX()/perpZ()
});
LocalHazardEvents.CLEARED.register(() -> {
    // the hazard from the last DETECTED is no longer active
});
```

`com.aquariusnetwork.highwayconditions.api` is the one package this project intends third parties
to depend on directly — everything else in `client-fabric` is internal and can change without
notice. Unlike the wire protocol (which never carries real coordinates — see
[PROTOCOL.md](https://github.com/aquariusnetwork9/Aquarius-Road-Department/blob/main/PROTOCOL.md)),
this event freely includes your own live `x`/`y`/`z` and the road's direction vectors: it never
leaves the JVM, so there's nothing to protect by hiding it, and a consumer that wants to actually
navigate around the hazard needs that information to do anything useful with it.

## Optional Baritone auto-avoid

If you'd rather have your obstruction handled than just announced: `/ard baritone on` (default
**off**) arms a first-party auto-detour that listens to the exact same public API above — it has
no special hooks ARD wouldn't give any other addon. On a detected hazard, it works out a point
past the blocked lanes and hands Baritone a goal to walk there; once the hazard clears (or after a
10-second timeout), it lets go again.

This has **no dependency on Baritone at all** at build time — matches this mod's standing rule of
never coupling to another client's internal, unstable API (the same reason `client-fabric` is a
standalone mod rather than a Meteor addon in the first place). Baritone's presence is detected via
reflection the first time it's needed; if it's missing, or its API doesn't match what's expected,
auto-avoid just logs once and stays off for the session — never a crash.

**Checked against Baritone's own releases, not assumed:** Baritone's newest build targets
Minecraft 1.21.11 and, at the time this feature shipped, had no 1.21.10 build — so `client-fabric`
hopped its own target from 1.21.10 to 1.21.11 specifically so this feature would have something to
talk to. If you're running a 1.21.10 build of `client-fabric` (or Baritone moves again), the
feature is still there and still harmless — it just stays inert until an actual Baritone install
is detected.

## Status

Shipped across every currently-published `client-fabric` release (1.21.4/1.21.5/1.21.8/1.21.10/
1.21.11 — see [Home](Home#downloads)), built and CI-verified the same way every other feature in
this mod is, **not yet run against a live 2b2t/6b6t session** — same standing caveat as everything
else here until that happens.

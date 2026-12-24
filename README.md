# Autopilot Jump Zero

EveJS **261223.2** mod for native Windows and Docker. Autopilot warps land **on** the target: stargate jumps fire as the warp ends and station destinations dock on arrival. The landing point is sized to the hull, so carriers and titans no longer materialise inside a stargate's collision volume.

**Version:** `261223.2.0` (aligned with EveJS `261223.2`, the only supported server version). Server-side only: two seams are transformed in memory; no vendor file is edited on disk and no client change is needed.

## Install / update

```powershell
node installer/install.js --server "<EveJS root>"
node installer/install.js --server "<EveJS root>" --docker-only
```

Native Windows: `installer\install.bat --server "<EveJS root>"`. Docker: after the installer, run `docker compose build init` and `docker compose up -d --no-deps server`.

Uninstall with `node installer/uninstall.js --server "<EveJS root>"` (or `installer\uninstall.bat`) and rebuild the image if Docker is used.

## Configure

No config file. On the `server` service in Compose, or in the native server environment:

| Variable | Default | Meaning |
|---|---|---|
| `EVEJS_AUTOPILOT_JUMP_ZERO` | enabled | `0` disables the mod |
| `EVEJS_AUTOPILOT_JUMP_ZERO_SURFACE_CLEARANCE_METERS` | `500` | extra stargate clearance, 0-2000 m |

Invalid values make the mod fail closed (vanilla autopilot, with a log line) rather than guess.

## What it does

- Autopilot warps use `minimumRange: 0`; gates and stations trigger their jump/dock as the warp ends.
- The stargate exit is pushed out by the ship radius plus the capped clearance.
- Manual warps, fleet warps, scan-result warps and agent warps keep their own range and are untouched.
- Startup log shows `[autopilotJumpZero] v261223.2.0 active` and the two in-memory transform lines. A missing or duplicated seam stops the mod with a reason instead of half-applying it.

## Docs

- [HOW-IT-WORKS.md](HOW-IT-WORKS.md) - mechanics, seams and invariants for agents/maintainers
- [CHANGELOG.md](CHANGELOG.md) - current release only
- Releases: <https://github.com/HalCyonNJ/EveJS-AutoPilotJumpZero/releases>

## Discord release post

```text
🚀 Autopilot Jump Zero 261223.2.0 — for EveJS 261223.2
Autopilot now lands on its target: stargate jumps fire as the warp ends and stations dock on arrival, with hull-sized gate clearance.
• native Windows + Docker, server-side only, no client change
• update through Launcher → Mods or the GitHub Release
https://github.com/HalCyonNJ/EveJS-AutoPilotJumpZero/releases/tag/v261223.2.0
```

# AGENTS.md — mc-space-server

> Living repository memory. Maintained by the agent. Read this before working in the repo.

## Purpose
Docker Compose setup for a modded Minecraft Java server: NeoForge 1.21.1 + Ad Astra (space mod) + Create + Mekanism + perf/QoL mods. Single container, `itzg/minecraft-server:java21` image.

## Architecture
One service (`mc-space`), one bind-mounted volume `./data:/data`. All configuration is via environment variables in `docker-compose.yml` — there are no config files checked in; server.properties etc. are generated inside `data/` on first run.

## Mod list and why
- **ad-astra** — the point of the server: rockets, space suits, Moon/Mars/Venus/Mercury/Glacio.
- **resourceful-lib, resourceful-config, common-storage-lib** — Ad Astra's hard dependencies on NeoForge 1.21.1 (verified via Modrinth API; `hammerlib` no longer exists as a Modrinth project on this version).
- **create** — mechanical automation. Create 6.0.10 **bundles** Flywheel 1.0.6, Ponder and Registrate as jar-in-jar, so they must NOT be listed separately (`flywheel` on Modrinth is the legacy 1.18 mod; `ponder` isn't a project — it's `ponder-lib` and it's bundled anyway).
- **mekanism** — mid/late-game energy and processing.
- **jei + mezzconfig:beta** — recipe lookup; JEI ≥19.71 requires standalone MezzConfig, which is beta-only on Modrinth for 1.21.1, hence the `:beta` suffix.
- **ferrite-core, embeddium, modernfix** — RAM/render/perf; a modded server needs these.

Mods are NOT pinned to exact versions — the `itzg` image resolves each `MODRINTH_PROJECTS` slug to the newest release matching NeoForge 1.21.1 at container start. To pin, use `slug:version-id` syntax in the list.

## Runtime lifecycle
1. `docker compose up -d` → container downloads NeoForge installer, mods, generates world. First boot takes several minutes; look for `Done (Xs)!` in `docker logs -f mc-space`.
2. Players connect to `<host>:25565` (TCP). Port `24454/udp` is reserved for optional voice chat.
3. `docker compose down` stops cleanly; world persists in `./data`.

## Key workflows
- Change mods/settings → edit env vars in `docker-compose.yml`, then `docker compose up -d` (container recreates; `data/` survives).
- Console: `docker attach mc-space` (detach with Ctrl-P Ctrl-Q). RCON enabled on 25575 (password in compose env — change it).
- Backup: `docker exec mc-space rcon-cli save-all`, then `tar -czf world-$(date +%F).tar.gz -C data world`.
- Client side: players use the Modrinth App with NeoForge 1.21.1 + the same mod slugs, then join by IP.

## Architectural constraints
- Keep `VERSION: "1.21.1"` and `TYPE: NEOFORGE` in sync with the mod list — all listed mods were verified against NeoForge 1.21.1 on Modrinth.
- Do not commit `data/` (gitignored).
- `MEMORY: 10G` assumes the qty.se host (31 GB total); lower it if the server moves to a smaller machine.

## Common pitfalls
- `flywheel` and `ponder` are NOT valid Modrinth slugs for Create 6.x on 1.21.1 — Create 6.0.10 bundles Flywheel/Ponder/Registrate jar-in-jar. Listing `flywheel` pulls "Flywheel (Legacy)" which has no 1.21.1 NeoForge files and aborts startup.
- `common-storage-lib` only ships alpha versions for 1.21.1 — needs the `:alpha` suffix or resolution fails.
- JEI ≥ 19.71 requires `mezzconfig` (beta-only for 1.21.1) or the server crashes in pre-loading with "Mod jei requires mezz_config".
- itzg image bug (issue #4357, fixed upstream Oct 2026): with `TYPE=NEOFORGE`, `MODRINTH_PROJECTS` entries could resolve to Forge builds. Pinned to `itzg/minecraft-server:java21` tag which includes the fix — if you change the image tag, re-verify mod files in `data/mods/` end in `-neoforge-`.
- First launch is slow and spams "Can't keep up!" — normal during chunk gen, not a failure.
- `ALLOW_FLIGHT: "true"` is required for modded (jetpacks/rockets); without it players get kicked.
- Ad Astra planets need `MAX_TICK_TIME: 180000` or higher during worldgen of new dimensions.

## External integrations
- Modrinth API (mod downloads at container start, no API key needed for public projects).
- Mojang auth (`ONLINE_MODE: "true"`) — players need legit accounts.

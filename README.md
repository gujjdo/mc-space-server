# mc-space-server

Modded Minecraft Java server: **NeoForge 1.21.1** with **Ad Astra** (rockets → Moon, Mars, Venus, Mercury, Glacio), **Create** and **Mekanism** for the tech progression, plus performance/QoL mods.

## Run

```bash
docker compose up -d
```

First start takes several minutes (NeoForge install + world gen). Watch it:

```bash
docker logs -f mc-space | grep -E "Done|ERROR|Preparing"
```

"Done (Xs)!" in the log = ready. Connect in-game: Multiplayer → Add Server → `<host>:25565`.

## Mods (all resolved via Modrinth API at container start)

| Mod | Slug | Purpose |
|---|---|---|
| Ad Astra | `ad-astra` | Space travel, rockets, planets, oxygen |
| Resourceful Lib / Config / Common Storage Lib | libs | Ad Astra's required dependencies |
| Create | `create` | Mechanical automation (with Flywheel, Ponder) |
| Mekanism | `mekanism` | High-tier tech/energy |
| jei | `jei` | Recipe viewer (needs MezzConfig since JEI 19.71+) |
| MezzConfig | `mezzconfig:beta` | JEI's standalone config lib (beta-only on Modrinth for 1.21.1) |
| FerriteCore, Embeddium, ModernFix | perf | RAM, rendering, general perf |

## Client setup

**Ready-made pack:** `dist/mc-space-1.21.1.mrpack` (committed in this repo) — a standard Modrinth-format pack that the **CurseForge App also imports** (File → Import Profile → select the `.mrpack`). It pins all 13 mods (server-required ones marked required on both sides; Jade + Fullbright client-only) plus the **Glowing Emissive Ores** resource pack in `resourcepacks/` — enable it in-game under Options → Resource Packs. NeoForge 21.1.268 / MC 1.21.1 are declared as dependencies, so the app installs the loader for you.

Manual alternative: Modrinth App, NeoForge 1.21.1 instance with slugs `ad-astra resourceful-lib resourceful-config common-storage-lib:alpha create mekanism jei mezzconfig:beta ferrite-core embeddium modernfix jade full-brightness-toggle` + resource pack `glowing-emissive-ores`. Then join `193.11.114.13:25565`.

Glowing ores note: on NeoForge 1.21.1, emissive textures need Continuity-family support; vanilla-emissive packs (e.g. "Glow Ores - Emissive Glowing Ores (Vanilla, No Mods)") work without any mod, GEO needs NeoContinuity. If GEO ores don't glow, swap to a vanilla-emissive pack.

## Config

All in `docker-compose.yml` env vars (itzg/minecraft-server). World and configs live in `./data/` — back that up. Server properties can be overridden via `OVERRIDE_SERVER_PROPERTIES: "true"` plus individual env vars if needed.

## Ops

- Console/RCON: `docker attach mc-space` (Ctrl-P Ctrl-Q to detach), or RCON on port 25575.
- Backups: `docker exec mc-space rcon-cli save-all` then tar `data/world`.
- Stop: `docker compose down` (add `-v` only if you want to wipe the world).

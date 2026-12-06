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

**Ready-made packs in `dist/`:**
- `mc-space-curseforge-1.21.1.zip` — **CurseForge-format pack** (~58 MB): `manifest.json` (minecraft.version 1.21.1, neoforge-21.1.268, 15 projectID/fileID entries), 15 mod jars in `overrides/mods/` (sha512-verified; includes **Iris 1.8.12** shader loader + Collective 8.88), a **Complementary Reimagined r5.10.1 shader pack** in `overrides/shaderpacks/`, and resource packs in `overrides/resourcepacks/` (Faithful 32x + Glowing Emissive Ores). CurseForge App → Import Profile → this file.

Graphics stack: **Sodium** (client pack only — Iris hard-requires Sodium ≥0.6 and is incompatible with Embeddium; server keeps Embeddium since it has no Iris) + **Iris 1.8.12** (the shader loader; OptiFine doesn't exist for NeoForge 1.21.1, Iris is the modern replacement and runs OptiFine-style packs). In-game: Video Settings → Shader Packs → enable **Complementary Reimagined**. Resource packs: GEO above Faithful. Fullbright: G key. If shaders tank your FPS, Complementary has Potato→Ultra profiles in its settings.
- `mc-space-1.21.1.mrpack` / `.zip` — Modrinth-format equivalent for the Modrinth App or Prism Launcher.

Both pin the exact same mod files (Ad Astra 1.16.26, Create 6.0.10, Mekanism 10.7.19.85, JEI 19.76.1, etc. — NeoForge 1.21.1 builds, verified against CurseForge/Modrinth). After import, join `193.11.114.13:25565`.

Glowing ores: add the **Glowing Emissive Ores** resource pack in-game (Options → Resource Packs). On NeoForge 1.21.1 it needs NeoContinuity to actually emit light; a "vanilla emissive, no mods" pack works without it. Fullbright: press **G** (Full Brightness Toggle, in the pack).

## Config

All in `docker-compose.yml` env vars (itzg/minecraft-server). World and configs live in `./data/` — back that up. Server properties can be overridden via `OVERRIDE_SERVER_PROPERTIES: "true"` plus individual env vars if needed.

## Ops

- Console/RCON: `docker attach mc-space` (Ctrl-P Ctrl-Q to detach), or RCON on port 25575.
- Backups: `docker exec mc-space rcon-cli save-all` then tar `data/world`.
- Stop: `docker compose down` (add `-v` only if you want to wipe the world).

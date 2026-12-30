# AkitosLobby

Lobby teleportation and treasure head addon for the Akitos network. Provides a `/lobby` command, a config-driven WorldCentral destination system with a pinned physical compass, and clickable treasure heads with per-head cooldowns and admin-manageable rarities.

## Requirements

- Paper 1.21.11
- Java 21+
- AkitosCore [21.2.0, 21.3.0)
- Multiverse-Core, Multiverse-Inventories (soft depend, for other per-world inventory separation; not required by any mechanic in this plugin)

## Installation

1. Install AkitosCore first.
2. Drop `AkitosLobby.jar` into your `plugins/` folder.
3. Restart the server.
4. Configure `plugins/AkitosPlugins/AkitosLobby/config.yml` for your lobby world, WorldCentral entries, and treasure head rarities.

AkitosLobby checks on startup that its version and AkitosCore's version share the same major.minor (21.2.X); on a mismatch it disables itself.

## Features

- `/lobby` teleports to a configured world's spawn point via Paper's async teleport API
- WorldCentral: a config-driven physical compass that is automatically pinned to hotbar slot 0 whenever a player enters a configured trigger world. It cannot be dropped, clicked out of slot 0, number-key-swapped out of slot 0, or moved to the offhand. Whatever previously occupied slot 0 is moved elsewhere in the inventory rather than destroyed, and only dropped at the player's feet if the whole inventory is full
- Right-clicking the compass, or running `/hub`, opens a destination menu. The destination matching the player's current world is left out automatically
- Treasure heads: `/treasurehead` places a clickable player-head block at the admin's feet with a configurable custom skin (texture URL), reward range, and per-rarity independent cooldown per player and per physical head
- Admins can create, remove, and list rarities live from in-game without editing config.yml by hand
- Exposes `ITreasureCooldownService` through AkitosCore's ServiceRegistry so other plugins (for example AkitosDrugs' amnesia-powder) can reset a player's treasure-head cooldowns without depending on AkitosLobby's internals directly

## Commands

| Command | Description | Permission |
|---|---|---|
| `/lobby` | Teleport to the configured lobby world's spawn | `akitoslobby.use` |
| `/hub` | Open the WorldCentral destination menu (works without holding the compass) | `akitoslobby.use` |
| `/treasurehead [rarity]` | Place a treasure head of the given rarity (default `normal`) at your feet | `akitoslobby.admin` |
| `/treasurehead create <rarity> <min> <max> <url>` | Create or update a rarity | `akitoslobby.admin` |
| `/treasurehead remove <rarity>` | Remove a rarity (already-placed heads keep their skin but fall back to reward defaults when claimed) | `akitoslobby.admin` |
| `/treasurehead list` | List configured rarities | `akitoslobby.admin` |

## Configuration

`plugins/AkitosPlugins/AkitosLobby/config.yml`:

```yaml
lobby-world: "world"

worldcentral:
  lobby:
    trigger-world: "world"
    display-name: "&bServer Selector"
    lore:
      - "&7Right-click to choose a destination"
    menu-title: "&1Where to?"
    destinations:
      lobby:
        display-name: "&6Lobby"
        material: GOLD_BLOCK
        lore:
          - "&7Teleport back to the lobby"
        world: "world"
      survival:
        display-name: "&aSurvival"
        material: GRASS_BLOCK
        lore:
          - "&7Teleport to the survival world"
        world: "world"

treasure-head:
  cooldown-days: 30
  rarities:
    normal:
      min-reward: 5
      max-reward: 8
      texture-url: "PUT-MINECRAFT-HEADS-URL-HERE"
    big:
      min-reward: 8
      max-reward: 15
      texture-url: "PUT-MINECRAFT-HEADS-URL-HERE"
    mega:
      min-reward: 15
      max-reward: 20
      texture-url: "PUT-MINECRAFT-HEADS-URL-HERE"
```

| Key | Type | Description |
|---|---|---|
| `lobby-world` | string | World `/lobby` teleports players to |
| `worldcentral.<id>.trigger-world` | string | World that triggers this compass to be pinned |
| `worldcentral.<id>.display-name` / `.lore` | string / list | Compass item's name and lore (`&`-color codes) |
| `worldcentral.<id>.menu-title` | string | Title of the destination menu |
| `worldcentral.<id>.destinations.<id>` | section | One selectable destination: `display-name`, `material`, `lore`, `world` |
| `treasure-head.cooldown-days` | integer | Days before the same physical head can be claimed again by the same player |
| `treasure-head.rarities.<id>.min-reward` / `.max-reward` | integer | Reward range for that rarity, rolled per claim |
| `treasure-head.rarities.<id>.texture-url` | string | A minecraft-heads.com "Minecraft-URL" field (not the base64 "Value" field). Falls back to the placing player's own face if blank or malformed |

You can have multiple WorldCentral entries (one per trigger world) under `worldcentral:`; each gets its own compass and destination menu. Rarity ids are read live from config, so a rarity added via `/treasurehead create` is usable immediately without a reload.

### Known gaps

- `InventoryDragEvent` (shift-drag) across multiple slots including hotbar slot 0 is not covered by the pinned-compass protection. A rare edge case, left as a known gap rather than guessed at.
- Heads placed before per-head cooldown IDs existed have no stored ID and fall back to a shared "legacy" cooldown bucket per player, rather than each having an independent cooldown.

## Part of the Akitos Plugin Network

- [AkitosCore](https://github.com/AkitoSekuna/AkitosCore) (required)

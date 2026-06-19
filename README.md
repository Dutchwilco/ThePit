# ThePit

> A feature-rich PvP Pit arena plugin for Minecraft servers — killstreaks, leveling, prestige, perks, a gold economy, KOTH events, leaderboards, and much more.

**Author:** Dutchwilco — [dutchcoding.nl](https://dutchcoding.nl)  
**Supported versions:** Minecraft 1.16 – 1.21.x  
**API:** Spigot / Paper  

---

## 📋 Table of Contents

- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Commands](#-commands)
- [Permissions](#-permissions)
- [Configuration](#-configuration)
- [Soft Dependencies](#-soft-dependencies)
- [License](#-license)

---

## ✨ Features

| Category | Details |
|---|---|
| **Leveling System** | XP-based leveling with a configurable base XP and per-level multiplier |
| **Prestige System** | Players can prestige after reaching max level, unlocking prestige ranks |
| **Kill Streaks** | Streak tracking with rewards, titles, and announcements |
| **Gold Economy** | Plugin-internal gold currency earned from kills and assists |
| **Perks** | Purchasable perks that enhance gameplay (managed via in-game GUI) |
| **Shop** | In-game GUI shop for spending gold |
| **Stats** | Per-player stats: kills, deaths, assists, KDR, gold, level, prestige |
| **Leaderboards** | Hologram leaderboards (via DecentHolograms) for kills, level, and prestige |
| **KOTH Events** | King of the Hill event system with automated scheduling |
| **Combat System** | Combat tagging, combat logging prevention, and kill-credit for assists |
| **Death Titles** | Configurable title shown to players on death |
| **Ender Pearl Cooldown** | Configurable ender pearl restrictions |
| **Block Protection** | Auto-remove placed blocks with configurable duration and hit limits |
| **Spawn System** | Configurable spawn point with `/spawn set` |
| **Admin Tools** | Admin commands to give/remove/set gold, level, and prestige |
| **License System** | License key validation via EdLicense on startup |

---

## 📦 Requirements

- **Java 11** or higher
- **Spigot or Paper** 1.16.5 – 1.21.x
- A valid **ThePit license key** (purchase at [dutchcoding.nl](https://dutchcoding.nl))

---

## 🚀 Installation

1. Download the latest `ThePit.jar` from [dutchcoding.nl](https://dutchcoding.nl)
2. Place the jar into your server's `plugins/` folder
3. Start the server once to generate the config files
4. Open `plugins/ThePit/config.yml` and enter your license key:
   ```yaml
   license: "YOUR-LICENSE-KEY-HERE"
   ```
5. Set the pit spawn by standing at the desired location and running:
   ```
   /spawn set
   ```
6. Restart the server — you're ready to go!

---

## 🔧 Commands

### Player Commands

| Command | Description |
|---|---|
| `/pit` | Opens the main ThePit menu |
| `/stats [player]` | View your own or another player's stats |
| `/shop` | Open the gold shop |
| `/prestige` | Open the prestige menu |
| `/perks` | Open the perks menu |
| `/spawn` | Teleport to the pit spawn |

### Admin Commands

| Command | Description | Permission |
|---|---|---|
| `/spawn set` | Set the pit spawn to your current location | `thepit.admin` |
| `/gold <give\|remove\|set> <player> <amount>` | Manage a player's gold | `thepit.admin.gold` |
| `/level <give\|remove\|set> <player> <amount>` | Manage a player's level | `thepit.admin.level` |
| `/prestigeadmin <give\|remove\|set> <player> <amount>` | Manage a player's prestige | `thepit.admin.prestige` |
| `/pit hologram <create\|delete\|list>` | Manage leaderboard holograms | `thepit.admin` |

---

## 🔑 Permissions

| Permission | Description | Default |
|---|---|---|
| `thepit.spawn` | Allows use of `/spawn` | `true` |
| `thepit.admin` | Full admin access | `op` |
| `thepit.admin.gold` | Manage player gold | `op` |
| `thepit.admin.level` | Manage player levels | `op` |
| `thepit.admin.prestige` | Manage player prestige | `op` |

---

## ⚙️ Configuration

The `config.yml` is generated automatically on first startup inside `plugins/ThePit/`.

```yaml
# License key — required for the plugin to start
license: "ENTER-YOUR-LICENSE-KEY-HERE"

settings:
  # Show a title screen on death
  death-titles: true

  # Rewards per kill
  kill-gold: 6
  kill-xp: 10

  # Rewards for assists (within 5 seconds of a kill)
  assist-gold: 2
  assist-xp: 5

  # Leveling curve
  base-xp: 100          # XP needed from level 1 → 2
  xp-multiplier: 1.6    # 60% more XP required per level

  # Auto-remove placed blocks
  # duration: seconds until auto-removal (-1 = never)
  # hits: hits to break (-1 = indestructible)
  auto-remove-blocks:
    OBSIDIAN:
      duration: 120
      hits: 2
    COBWEB:
      duration: 120
      hits: 1
```

---

## 🔌 Soft Dependencies

These plugins are **optional** but enhance ThePit when present:

| Plugin | Purpose |
|---|---|
| [DecentHolograms](https://www.spigotmc.org/resources/decentholograms.96927/) | Renders leaderboard holograms in-world |
| [LiteBans](https://www.spigotmc.org/resources/litebans.3715/) | Prevents banned players from accessing the pit |

---

## 📄 License

ThePit is a **premium plugin** — a valid license key is required to run it.  
Purchase your license at **[dutchcoding.nl](https://dutchcoding.nl)**.

Each license key is tied to your server. Sharing or reselling license keys is strictly prohibited.

---

*© Dutchwilco — dutchcoding.nl*

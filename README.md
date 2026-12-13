<div align="center">

# SolaceRanks

**Advancement-based ranks for Minecraft Paper servers.**

Players earn ranks by completing advancements. SolaceRanks counts their progress and updates their LuckPerms group automatically.

[![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-28694F)](https://github.com/MrHassaanX/SolaceRanks/releases/tag/v1.0.0)
[![Java 21](https://img.shields.io/badge/Java-21-D97706)](build.gradle)
[![Paper API 1.21.8](https://img.shields.io/badge/Paper_API-1.21.8-2563EB)](build.gradle)
[![GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-4B5563)](LICENSE)

[**Download v1.0.0**](https://github.com/MrHassaanX/SolaceRanks/releases/tag/v1.0.0) · [Quick start](#quick-start) · [Rank progression](#rank-progression) · [Commands](#commands-and-permissions) · [Configuration](#configuration)

</div>

> [!NOTE]
> This README covers **v1.0.0**, the original SolaceMC release on `main`. The original source is also preserved on [`legacy/1.x`](https://github.com/MrHassaanX/SolaceRanks/tree/legacy/1.x). Work on v2 takes place on [`develop`](https://github.com/MrHassaanX/SolaceRanks/tree/develop).

## Quick start

1. Start Paper with **LuckPerms** installed so its commands are available.
2. Create a LuckPerms group for each rank ID you plan to use. The default IDs are listed [below](#rank-progression). For example, run `/lp creategroup newbie` if that group is missing.
3. Stop Paper, download [`SolaceRanks-1.0.0.jar`](https://github.com/MrHassaanX/SolaceRanks/releases/download/v1.0.0/SolaceRanks-1.0.0.jar) and place it in `plugins/`. Start Paper again. The [release](https://github.com/MrHassaanX/SolaceRanks/releases/tag/v1.0.0) includes [SHA256 checksums](https://github.com/MrHassaanX/SolaceRanks/releases/download/v1.0.0/SHA256SUMS.txt) and source archives.
4. To customize progression, edit [`config.yml`](src/main/resources/config.yml) and run `/rank reload` to apply the configuration and sync online players.
5. Join the server and run `/rank` to check your advancement count and current rank.

### Compatibility

| Component | v1.0.0 details |
| --- | --- |
| **Java** | Built with Java 21. Use the Java runtime required by your Paper version. |
| **Paper** | Built against Paper **1.21.8** and reported working on **26.2**. Paper **26.3** and other versions remain unverified. |
| **LuckPerms** | Required for rank synchronization. |
| **Floodgate** | Optional. Detects Bedrock players when installed. |

## Rank progression

SolaceRanks counts completed advancements, excluding recipes. When a player joins or earns an advancement, the plugin picks the highest threshold they meet and assigns that rank's LuckPerms group as their primary group. Synchronization replaces membership in the other configured rank groups.

The original SolaceMC defaults award a new rank every 10 advancements through Archon.

| Completed advancements | Rank | Default LuckPerms group ID |
| ---: | --- | --- |
| 0–9 | Newbie | `newbie` |
| 10–19 | Wanderer | `wanderer` |
| 20–29 | Explorer | `explorer` |
| 30–39 | Guardian | `guardian` |
| 40–49 | Luminary | `luminary` |
| 50–59 | Eclipse | `eclipse` |
| 60–69 | Celestial | `celestial` |
| 70–79 | Eternal | `eternal` |
| 80–89 | Divine | `divine` |
| 90–99 | Ascendant | `ascendant` |
| 100+ | Archon | `archon` |

## Commands and permissions

| Command | What it does | Permission |
| --- | --- | --- |
| `/rank` | Show your rank, advancement count, and next rank. | `solaceranks.rank` |
| `/rank top` | Show the 10 stored players with the most completed advancements. | No separate permission |
| `/rank help` | Show command help and list admin actions for authorized users. | No separate permission |
| `/playerrank <player>` | Look up a stored player's rank, progress, and remaining advancements to the next rank. | `solaceranks.playerrank` |
| `/rank reload` | Reload the configuration and quietly sync online players. | `solaceranks.admin` |
| `/rank sync <player>` | Recalculate and synchronize one online or stored player's rank. | `solaceranks.admin` |
| `/rank recalculate` | Recalculate ranks for all stored players using the current thresholds. | `solaceranks.admin` |
| `/rank info <player>` | Show a player's detailed stored rank data. | `solaceranks.admin` |

`solaceranks.rank` and `solaceranks.playerrank` are granted to players by default. `solaceranks.admin` defaults to server operators. See [`plugin.yml`](src/main/resources/plugin.yml) for the permission declarations.

## Configuration

| File | Use it to |
| --- | --- |
| [`config.yml`](src/main/resources/config.yml) | Set rank IDs and thresholds, configure promotion broadcasts, titles, and sounds, and format `/playerrank` output. |
| [`messages.yml`](src/main/resources/messages.yml) | Customize plugin messages. |
| `players.yml` | Inspect the generated, UUID-based database for progress, rank history, edition, and join timestamps. Stop the server before editing this file. |

With Floodgate installed, SolaceRanks uses its API to identify Bedrock players. Without Floodgate, v1 can recognize SolaceMC's original `br_` username prefix. Both Java and Bedrock player records use UUIDs. When synchronizing an offline player, the plugin can use saved advancement files when available.

## Build from source

Use JDK 21 and run the Gradle wrapper from the repository root.

```bash
./gradlew clean build
```

On Windows, run `.\gradlew.bat clean build`. The JAR is written to `build/libs/`.

## License and credits

Created by **Mohammed Hassaan** ([@MrHassaanX](https://github.com/MrHassaanX)) for **SolaceMC**. Copyright © 2026 Mohammed Hassaan.

Licensed under the [GNU General Public License v3.0 only](LICENSE) (`GPL-3.0-only`).

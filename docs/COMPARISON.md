# RimLords Online vs Multiplayer vs RimWorld Together

**English** · [한국어](COMPARISON.ko.md)

RimLords Online is a multiplayer mod for RimWorld 1.7 with a dedicated server. Many players share one persistent planet, and each colony runs at its own speed. You can visit another colony and play on the same map live, trade with real people, become a lord or a vassal, and raid a colony even while its owner is offline.

This page compares it with the two best-known RimWorld multiplayer mods: **Multiplayer** (by Zetrith and the rwmt team) and **RimWorld Together**. Both are long-running community projects, and each is good at different things. The facts about them come from their own pages, listed under [Sources](#sources).

> **Last checked: 2026-12-29.** Mods change quickly. If something here is out of date, please tell us on [Discord](https://discord.gg/dM9a7JYZWg) or open an issue.

## Short answer

- **You want a shared world that keeps going, where friends drop in and out at different times:** RimLords Online or RimWorld Together. Both have a dedicated server and separate colonies.
- **You want raids on offline players to really change their colony, plus lords, vassals, taxes and borders:** RimLords Online.
- **You want several people running one colony together, live, with a big list of tested mods:** Multiplayer.

## Comparison table

| | **RimLords Online** | **Multiplayer** (Zetrith, rwmt) | **RimWorld Together** |
|---|---|---|---|
| RimWorld version | 1.7 [O2] | Latest release v0.11.5 is "for RW 1.6.4633". Workshop tags: 1.5, 1.6. 1.7 support is in open pull requests, one marked draft. [M1][M2][M5] | 1.7 (1.6 is legacy since release 26.10.20.1). Workshop tags: 1.6, 1.7. [R1][R2] |
| Where the game runs | A dedicated server keeps the world. Each player's game runs their own colonies. The server does not run RimWorld. [O1][O4] | Usually the host starts a game and chooses "Host a server", and others join that game. There is also a standalone server, which the project offers "for testing". Everyone runs the same shared game. [M4][M6] | A dedicated server program that you download and run. [R2] |
| Do players need to be online together? | No. You play your colony whenever you like. | Mostly yes. Its FAQ calls it "more for 'live' play" and points people who want "everyone plays when they want" to RimWorld Together. [M3] | No. Each player keeps a separate colony and pace. [R1] |
| Game speed | Each colony has its own clock and speed. On a shared map nobody can pause, and with a hostile player present it stays at 1x. [O1][O4] | Optional "Async time" gives each map its own time. Time control: everyone, lowest wins, or host only. [M2][M4] | Separate pace for each colony. [R1] |
| Playing on the same map live | Yes. Visit by caravan, drop pod, shuttle or gravship. The owner's game runs the map and visitors see it live. [O1][O2] | Yes. This is its core: everyone plays in the same game. [M2] | Online visiting and online raiding were added in 2026 (26.3.6.2 and 26.2.7.1). The wiki says live raiding needs preview features and is "highly experimental". [R2][R3] |
| Raiding a player who is offline | The raider plays against the owner's real saved colony. The result is saved back, and the owner starts from it next time, with a letter about the raid. The owner's colonists defend themselves. [O2][O4] | One shared game, so the target is whoever is in the game. [M3] | A raid "load[s] a copy of the target player's last saved state". Actions in it "do not affect the target player's actual game". [R3] |
| Trade | Offer table with chat, closed when both accept. Offline shops sell your goods while you are away. [O1] | Same game, so items can simply be moved. Moving colonists between factions uses dev mode in multifaction. [M3] | Trade, gift, drop-pod transfer and aid. "Both players must be online for gifting and trading." [R4] |
| Factions and politics | Your own faction. Titles from baron to duke, vassals, taxes, borders on the world map, walls and gates, roads. [O1][O2] | One faction by default. Multifaction (separate player factions, co-op or PvP) is a beta option. [M2][M3] | Player "guilds" with owner, moderator and member roles. Roads, sites and events sent to other players. [R1][R5] |
| Mods | Everyone must use the server's mod list. If yours differs, a window can subscribe to the missing mods, fix the order and restart. Most mods are untested. [O1][O2] | Mods and their settings must be identical. Not all mods work. There is a compatibility list with ratings. [M2][M3] | Mods can be required, optional or forbidden. The Workshop page says "over 90%" of mods work out of the box. [R1][R6] |
| DLC | Not needed. Our public server runs with all DLC off. Your own server can require DLC if every player has it. [O1][O3] | Everyone needs the same DLC. Anomaly "some parts of it work". [M3] | Works "regardless of mods or DLCs" (Workshop page). The wiki explains how to set DLC on the server. [R1][R6] |
| Joining | Steam account login with no password. Public server open to everyone. [O1] | Steam join with no port forwarding, or LAN or direct connect. [M2][M4] | Direct connect or a server browser. [R2][R7] |
| Maturity | New. Version 1.0 came out in December 2026. | Since 2018. About 465,000 Workshop subscribers. [M1][M2] | Since 2023. About 118,000 Workshop subscribers. [R1] |

## Common problems, and how RimLords Online handles them

These are problems the other projects describe in their own documents. Each comes with our answer, and our answer has limits too (see [Limitations](#limitations-of-rimlords-online)).

### Multiplayer

1. **It is meant for playing together, live.** Usually one player hosts, and the others join that game. A standalone server exists since 2026, but the project offers it "for testing", and it still runs one shared game. The FAQ itself suggests another mod for people who want to play at different times. [M3][M4][M6]
   **RimLords Online:** the world lives on a dedicated server. Anyone can log in and play their colony at any time. If you visit a colony whose owner is online, the owner's game runs it. If the owner is offline, your game runs a copy of their saved colony, and the result goes back to them.
2. **Desyncs.** Its FAQ lists desyncs from a bad connection, incompatible mods, unsynced config files, or different game files. [M3]
   **RimLords Online:** visitors do not run the same simulation in lockstep. They see a mirror of the host's map and send commands to it. The world is shared, but each colony is simulated by one game.
3. **RimWorld 1.7.** On the day we checked, the latest Multiplayer release targets 1.6, and 1.7 support is in open pull requests. [M1][M5]
   **RimLords Online:** built for 1.7 only.
4. **Separate colonies are not its main mode.** Multifaction is a beta option. The FAQ warns that many colonies hurt performance, and that several factions on one tile are "likely going to be unstable". [M2][M3]
   **RimLords Online:** separate player factions are the normal mode. Each player's game runs only their own colonies and the maps they visit.

### RimWorld Together

1. **Raids on offline players do not change their colony.** A raid loads a copy of the last save, and what you do there does not affect the target's real game. [R3]
   **RimLords Online:** a raid on an offline player is played on their real saved colony, and the result is kept. You can occupy the colony or turn it into ruins. The owner's colonists defend themselves while the owner is away.
2. **Live raiding is experimental.** The wiki says it needs preview features and "could cause major issues with your save". [R3]
   **RimLords Online:** playing on the same map live, visiting and raiding are the core of the mod. A raid on an online player is fought live on the owner's map.
3. **Trades and events need the other player online.** [R4][R5]
   **RimLords Online:** trading at the offer table also needs both players. Offline shops let others buy your goods while you are away.

## Which mod should I pick?

**Pick RimLords Online if:**
- you play RimWorld 1.7 and want a server that is always there, even when the host is asleep;
- your group plays at different times, and each player wants their own colony at their own speed;
- you want raids to matter, including on offline players, with real conquest (occupy or ruin);
- you like the political layer: lords and vassals, titles, taxes, borders, walls, gates and roads;
- you want to try it now on a public server, without DLC, by logging in with Steam.

**Pick Multiplayer if:**
- you want two to eight friends sharing one colony and one faction, all online together;
- you rely on a large mod list and want the most tested compatibility list;
- you play RimWorld 1.6 or earlier, or you want the longest-running project.

**Pick RimWorld Together if:**
- you want a persistent world with separate colonies and a large mod list, including mods that only some players use (optional mods);
- you prefer interactions that do not risk your real colony, since raids on offline players use a copy.

## Limitations of RimLords Online

- RimWorld 1.7 only.
- Every player must use the server's exact mod list. Most mods are untested, so test with friends first.
- You start a new colony on the server's planet. You cannot bring in an existing save.
- Our public server runs with all DLC off.
- A shared map holds 6 guests by default, not counting the host.
- Hosting your own server is easiest on Windows. Linux gets less testing. Players outside your home network need port forwarding or a VPN such as Tailscale.
- The project is new (1.0 in December 2026), and the community is small.
- It is developed with the help of AI (Claude). It includes code adapted from Multiplayer (MIT). See [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

## Sources

All checked on 2026-12-29.

**RimLords Online**
- [O1] This repository's [README](../README.md) (server v1.0.1)
- [O2] [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3848011470) (tag 1.7)
- [O3] [Server settings](SETTINGS.md)
- [O4] Design of the mod (owner or raider runs a shared map, server keeps the canonical copy, time rules), as described in this repository's [FAQ](FAQ.md)

**Multiplayer** (Zetrith, rwmt)
- [M1] [GitHub repository and releases](https://github.com/rwmt/Multiplayer/releases): latest release "v0.11.5 for RW 1.6.4633" (2026-04-29)
- [M2] [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=2606448745): tags 1.5 and 1.6, about 465,000 subscribers, "We recommend a max of 8", async time, multifaction beta
- [M3] [FAQ](https://hackmd.io/@rimworldmultiplayer/faq) (last edited 2025-07-30)
- [M4] [Playing Rimworld Multiplayer](https://hackmd.io/@rimworldmultiplayer/play) (last edited 2025-07-30): hosting, async time, time control
- [M5] Pull requests [#997 "[Draft] Add experimental RimWorld 1.7 support"](https://github.com/rwmt/Multiplayer/pull/997) and [#1000 "RimWorld 1.7 runtime fixes"](https://github.com/rwmt/Multiplayer/pull/1000), both open
- [M6] ["Continuous" development build](https://github.com/rwmt/Multiplayer/releases/tag/continuous) (2026-11-06): "Supported RimWorld versions: latest 1.6", and a standalone server "for testing". The v0.11.5 notes also list work on dedicated server support.

**RimWorld Together**
- [R1] [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3005289691): tags 1.6 and 1.7, about 118,000 subscribers, feature list, licence CC BY-NC-ND 4.0
- [R2] [GitHub repository](https://github.com/RimWorld-Together/Rimworld-Together) and [releases](https://github.com/RimWorld-Together/Rimworld-Together/releases): online raiding (26.2.7.1), online visiting (26.3.6.2), 1.7 (26.10.20.1)
- [R3] [Wiki: Raiding](https://rimworldtogether.wiki.gg/wiki/Raiding) (last edited 2026-06-13)
- [R4] [Wiki: Trading](https://rimworldtogether.wiki.gg/wiki/Trading) (last edited 2026-06-13)
- [R5] [Wiki: Events](https://rimworldtogether.wiki.gg/wiki/Events) (last edited 2025-10-18)
- [R6] [Wiki: Adding Mods and DLCs](https://rimworldtogether.wiki.gg/wiki/Adding_Mods_and_DLCs) (last edited 2026-06-12)
- [R7] [Wiki: Troubleshooting](https://rimworldtogether.wiki.gg/wiki/Troubleshooting) (last edited 2025-12-05)

RimLords Online is a fan project and is not affiliated with Ludeon Studios, the Multiplayer team, or the RimWorld Together team.

# All settings

**English** | [한국어](SETTINGS.ko.md) | [Back to the manual](../README.md)

Both files are in the server folder. Restart the server after a change. Settings you leave out use the default. Names are case-sensitive. One game day is 60,000 ticks.

## `server_balance_config.json`

### Connection and security

| Setting | Default | In the download | Meaning |
|---|---|---|---|
| `ServerPort` | 7777 | 7777 | TCP port. Order: `--port=N`, environment variable `WE_SERVER_PORT`, this value. |
| `SteamOnlyLogin` | true | true | Only Steam accounts can join. The server gives each account a token on first join, which blocks impersonation. |
| `AllowTestControl` | false | false | Back door for automated tests. Never turn it on. The environment variable `WE_ALLOW_TEST_CONTROL=1` also turns it on. |
| `AutoAdminFirstPlayer` | false | false | Makes the first player an admin. Keep it off on a public server. |
| `MaxConcurrentPlayers` | 100 | 100 | Players online at once (0 = no limit). Others get `SERVER_FULL`. Admins and `capexempt` players can always join. |
| `MaxConnections` | 200 | 200 | TCP connections in total, including ones that have not logged in yet |
| `MaxPendingConnections` | 64 | 64 | Connections that have not logged in yet |
| `MaxPendingPerAddress` | 8 | 8 | The same, per IP address. 127.0.0.1 is not counted. |
| `HandshakeTimeoutSeconds` | 15 | 30 | Time a new connection has to log in |
| `RequiredGameVersion` | "1.7" | "1.7" | RimWorld version. Empty = no check. |
| `AllowDlcInRequiredMods` | false | not set | Lets the required mod list contain DLC. Turn it on before you create the world. |
| `ModConfigExcludedPackageIds` | empty | not set | Mods (by packageId) whose settings are never stored or shared, for example `["some.mod", "other.mod"]`. They are added to a built-in list of interface mods and mods that hold keys. Stored settings of these mods are deleted at the next start. |
| `WorldHostAccountId`, `WorldHostSecret` | empty | not set | Account for a special world-host client. Leave empty. |

### Time

| Setting | Default | Meaning |
|---|---|---|
| `WorldTimeSpeed` | 3.0 | World clock speed (3.0 = 180 ticks per second). Caravans, gravships and taxes follow it. |
| `WorldConditionTimeScale` | 1.0 | Length of planet-wide events and the gap between them. 1 = same as RimWorld. |
| `WorldConditionCheckSeconds` | 5 | How often the server checks those events |
| `SessionSpeedControl` | "Everyone" | Who may change the speed of a shared map: `Everyone` or `HostOnly` |
| `RestartCooldownSeconds` | 0 | Wait before landing again after abandoning a colony |

### Factions and titles

| Setting | Default | Meaning |
|---|---|---|
| `TierRequirements` | City-state 1 member, 40000; minor faction 3, 80000; nation 5, 150000; empire 9, 250000 | A faction reaches a tier with `MinMembers` members and one settlement worth `MinSettlementWealth`. Keys: `CityState`, `MinorFaction`, `Nation`, `Empire`. |
| `TierBorderRadii` | Tribe 1, city-state 2, minor faction 3, nation 4, empire 5 | Border radius in tiles |
| `TitleTerritoryRadii` | Baron and viscount 1, count and marquis 2, duke 3, king 4, emperor 5 | Land radius of each title, in tiles |
| `TierDirectVassalQuota` | table | Direct vassals each title may have. Titles not in the table get 0. |
| `TierPromotionRequiresConfirmation` | true | The ruler confirms a promotion. false = immediate. |
| `DemotionGracePeriodWorldTicks` | 180000 (3 days) | Grace period before a demotion |
| `SuccessionDeferTicks` | 180000 (3 days) | How long a title succession can be put off (that player's game time) |
| `CooldownFactionJoinRequestSeconds` | 30 | Wait between requests to join a faction |

### Shared maps

| Setting | Default | Meaning |
|---|---|---|
| `SessionMaxParticipants` | 6 | Guests in one shared map, not counting the host |
| `MaxMapBundlesPerPlayer` | 8 | Maps other than settlements (camps and so on) stored per player |
| `BlobDownloadBytesPerSecond` | 8000000 | Map download budget, bytes per second |
| `SessionResumeGraceMilliseconds` | 1000 | Grace time when a shared map resumes |
| `CrisisEndQuietSeconds` | 10 | Quiet time after which a crisis counts as over |
| `MaxMapMarkersPerPlayer` | 20 | Map markers per player |
| `BorderAlertCooldownTicks` | 2500 (1 game hour) | No second alert for the same caravan at the same border within this time |
| `PresenceOfflineDelaySeconds` | 3 | A player who reconnects within this time is not reported as offline |

### Caravans and transport

| Setting | Default | Meaning |
|---|---|---|
| `CaravanVisionShootingStep` / `CaravanVisionMinRadius` / `CaravanVisionMaxRadius` | 4 / 2 / 5 | Caravan vision = best Shooting skill ÷ 4, from 2 to 5 tiles |
| `CaravanRouteMaxTiles` | 5000 | Longest route |
| `CaravanEdgeTicksMin` / `CaravanEdgeTicksMax` | 100 / 200000 | Allowed travel time per tile (server check) |
| `TransporterMaxTicks` | 600000 (10 days) | Longest pod, shuttle or gravship flight |
| `RideReleaseSeconds` | 600 | If a gravship owner stays offline this long, passengers go back to their owners (10 to 86400) |

### Settlements and ruins

| Setting | Default | Meaning |
|---|---|---|
| `SettlementFoundReservationSeconds` | 300 | How long the first landing tile stays reserved |
| `CooldownSettlementFoundSeconds` / `CooldownSettlementAbandonSeconds` / `CooldownSettlementRenameSeconds` | 60 / 60 / 10 | Waits for founding, abandoning and renaming (0 = none) |
| `RuinsSiteDurationSeconds` | 86400 | How long ruins stay, in real seconds |
| `RuinDestroyRatio`, `RuinHpMinPercent`, `RuinHpMaxPercent` | 0.6, 1, 100 | Share of buildings destroyed, and hit points left on the rest |
| `RuinExpiryCheckSeconds` | 60 | How often old ruins are checked |
| `SiteReservationMaxDays` / `SiteReservationMaxPerPlayer` | 30 / 50 | Quest site reservations: real days and number per player |
| `MetricsJumpWealthFactor` / `MetricsJumpMinWealthDelta` / `MetricsJumpPawnDelta` | 3.0 / 20000 / 5 | Sudden jumps in wealth or people that are written to `audit` (not blocked) |

### Communication and Discord radio

| Setting | Default | Meaning |
|---|---|---|
| `CommsConsoleCooldownSeconds` | 60 | Wait between comms console messages |
| `CarrierPigeonMaxRangeTiles` / `CarrierPigeonCooldownSeconds` | 30 / 300 | Range and wait for carrier pigeons |
| `DiscordGuildId` / `DiscordRadioChannelId` | empty | Discord server and channel for the radio. Empty = no bot. |
| `DiscordSetNickname` | false | Sets the Discord nickname to the in-game name (the bot needs Manage Nicknames) |
| `RadioCooldownSeconds` / `RadioGlobalIntervalSeconds` | 60 / 10 | Wait per player, and between any two broadcasts |
| `DiscordBotToken` | empty | Do not put the token here. Use `discord_token.txt` or `WE_DISCORD_TOKEN`. |

### Trade, NPCs and orbital traders

| Setting | Default | Meaning |
|---|---|---|
| `NpcStockRestockDays` | 30 | NPC restock interval, world days |
| `NpcStockLockSeconds` | 600 | How long one player can hold an NPC trade window |
| `NpcStockMaxItems` / `NpcStockMaxXmlChars` | 500 / 8000000 | Size limits of NPC stock |
| `OrbitalShipMeanDays` / `OrbitalShipMax` | 15 / 5 | Average days between orbital traders, and how many at once |
| `OrbitalShipMinStayTicks` / `OrbitalShipMaxStayTicks` / `OrbitalShipStayScale` | 5000 / 200000 / 3.0 | How long they stay |

### Walls and roads

| Setting | Default | Meaning |
|---|---|---|
| `WallStoneCost` / `GateStoneCost` | 200 / 150 | Stone for one wall or gate tile |
| `WallBuildConst` / `GateBuildConst` / `WallDestroyConst` / `GateDestroyConst` | 75 / 75 / 150 / 75 | Real minutes = this ÷ the caravan's total skill (at most `WorkSkillCap`). Work stops at night. |
| `WorkSkillCap` | 30 | Upper limit of total skill in that formula |
| `WallDemolishMinRealSeconds` / `WallDemolishRefund` / `WallMaxPerPlayer` | 60 / 0.5 / 50 | Shortest demolition, share of stone returned, walls per player |
| `RoadKinds` | dirt path, dirt road, stone road, asphalt | Material, time and speed of each road. If you set it, it replaces the whole table. |
| `RoadMaxPerPlayer` / `RoadDemolishMinRealSeconds` | 200 / 60 | Roads per player, shortest demolition |
| `RoadForbiddenBiomes` | "Ocean,Lake,SeaIce,IceSheet,GlacialPlain,Space" | Biomes without roads |

### Taxes

| Setting | Default | Meaning |
|---|---|---|
| `TaxDefaultPeriodDays` | 60 (1 year) | Default tax period, world days |
| `TaxMinPeriodDays` / `TaxMaxPeriodDays` | 5 / 300 | Range a liege can choose |
| `TaxMaxWealthPercent` | 10.0 | Highest tax per period, as % of the vassal's total settlement wealth |
| `TaxOfflineOncePerAbsence` | true | Only one collection while the vassal is offline |
| `TaxLockSeconds` / `TaxReopenSeconds` | 180 / 60 | Tax window hold time, and wait before it opens again |
| `TaxSummaryMaxRows` | 2000 | Rows kept in the tax summary |

### Saves

| Setting | Default | Meaning |
|---|---|---|
| `SnapshotAutosaveIntervalSeconds` | 300 | How often each player's save is sent to the server |
| `SnapshotBackupCount` | 3 | Older saves kept per player |
| `SnapshotMaxCompressedBytes` / `SnapshotMaxRawBytes` / `SnapshotChunkBytes` | 64 MB / 1 GB / 256 KB | Size limits |

## `server_game_settings.json`

Starting values for a new world. The file is optional. What the first admin picks in the new-game screens wins. After the world is locked, scenario and world values in this file are ignored with a warning.

| Setting | Default | Meaning |
|---|---|---|
| `ScenarioDefName` / `StorytellerDefName` / `DifficultyDefName` | Crashlanded / Cassandra / Rough | Scenario, storyteller, difficulty |
| `MaxPlayerSettlements` | 1 | Settlements per player (1 to 100) |
| `WorldSeed`, `WorldPlanetCoverage`, `WorldRainfall`, `WorldTemperature`, `WorldPopulation`, `WorldPollution` | empty, 0.3, 3, 3, 3, 0.05 | Same as RimWorld's planet screen |
| `WorldFactionDefNames` | empty | NPC factions in the world |
| `RequiredModFingerprint` | empty | Leave empty. The server learns the mod list from the admin (`modfp`). |
| `ClimateCycleEnabled` | false | Climate cycle |

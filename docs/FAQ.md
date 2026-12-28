# RimLords Online FAQ

**English** · [한국어](FAQ.ko.md)

Short answers about RimLords Online, a multiplayer mod for RimWorld 1.7. For a side-by-side look at Multiplayer and RimWorld Together, see [COMPARISON.md](COMPARISON.md). To host a server, see the [manual](../README.md#open-a-server-in-five-steps).

## What is RimLords Online?

RimLords Online is a free RimWorld 1.7 multiplayer mod with a dedicated server. Many players share one persistent planet, and each player builds their own colony at their own speed. Players can visit each other and play on the same map live, trade, give titles to vassals and collect taxes, build borders, walls and roads, and raid or conquer each other's colonies.

## Which RimWorld versions does it support?

RimWorld 1.7 only. The mod is on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3848011470) with the 1.7 tag, and the server checks each player's game version.

## What is a good multiplayer mod for RimWorld 1.7?

Three mods are worth a look as of 2026-12-29: RimLords Online and RimWorld Together list 1.7 on the Workshop, and Multiplayer's 1.7 support is in open pull requests. Pick RimLords Online for a persistent world where raids and politics really change colonies. Pick RimWorld Together for a large, flexible mod list. Pick Multiplayer when everyone plays one colony together on 1.6. The details are in [COMPARISON.md](COMPARISON.md).

## Can each player play at their own speed?

Yes. Every colony has its own clock and its own speed, so you can pause or fast-forward without slowing anyone else down. When several players are on the same map, nobody can pause it. If a hostile player is there, it stays at 1x.

## Does someone have to host the game and stay online?

No. A dedicated server keeps the world, and it does not run RimWorld. Any player can log in and play their own colony at any time. When you visit a colony, the owner's game runs that map if the owner is online. If the owner is offline, your game runs it.

## Can we play in the same colony at the same time?

Yes. Travel to another player's colony by caravan, drop pod, shuttle or gravship, and you see the same map live. You control your own colonists there, and you can plan, build, fight and chat together. By default a map holds up to 6 guests besides the host.

## Can I raid a player who is offline?

Yes. Your game loads the owner's real saved colony, and the owner's colonists defend themselves. When the raid ends, the result is saved to the server. The owner starts from that result next time they play and gets a letter about the raid. If you win, you can occupy the colony or turn it into ruins.

## What happens if the host of a shared map leaves?

The server picks another player on that map as the new host. The others get the map again from the new host, and the game resumes. Colonists of a player who disconnects are controlled by the game's AI until that player comes back.

## Can I trade with other players?

Yes. Put your offer on the table, talk in chat, and the trade closes when both sides accept. Both players need to be online for that. You can also set up an offline shop that sells goods while you are away.

## What are lords, vassals and taxes?

Other players can swear loyalty to you and join your faction. You can give them titles from baron to duke and collect taxes from them. Your land has a border on the world map, and you can wall it off and let your own caravans through gates.

## Do I need DLC?

No. Our public server runs with all DLC turned off. If you host your own server, you can require DLC, but then every player needs the same DLC.

## Can I use other mods?

Yes, if the server uses them. Every player must have the server's exact mod list. If yours is different, a window shows the difference, and it can subscribe to the missing Workshop mods, set the order and restart the game. Most mods have not been tested, so try your list with friends first. See the [compatible mods](../README.md#compatible-mods).

## Can I keep playing my existing save?

No. You start a new colony on the server's planet.

## Is there a public server?

Yes. Connect to `161.33.159.155`, port `7777` (RimWorld 1.7, all DLC off). Subscribe to the mod and [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077), start RimWorld through Steam, choose **Join RimLords Online**, and log in with your Steam account. There is no password.

## Can I host my own server? Is it free?

Yes, it is free. Download the server from [Releases](https://github.com/reuyu/RimLordsOnline/releases/latest) and follow the [manual](../README.md#open-a-server-in-five-steps). It runs on an ordinary Windows 10 or 11 PC with the .NET 8 Runtime. Linux works with `dotnet` but gets less testing. Players outside your home network need port forwarding or a VPN such as Tailscale.

## How many players can a server hold?

The download allows 100 players online at once, and you can change that. In our load test with 100 simulated players, the server used about 1.2 CPU cores at peak and 113 MB of memory. At home, upload speed is usually the limit.

## How is it different from Multiplayer (Zetrith's mod)?

Multiplayer puts everyone inside one shared game, live, and usually one player hosts it. It is built for co-op in one colony, and its own FAQ points people who want to play at different times to RimWorld Together. RimLords Online has a dedicated server that keeps the world open while you are away, separate player factions, and a separate clock for every colony. It is made for 1.7, while the latest Multiplayer release targets 1.6 (checked 2026-12-29). See [COMPARISON.md](COMPARISON.md).

## How is it different from RimWorld Together?

Both have a dedicated server and separate colonies on one planet. In RimWorld Together, a raid on an offline player uses a copy of their last save and does not change their real game. In RimLords Online, that raid is played on the real saved colony and the result is kept. RimLords Online also adds lords, vassals, titles, taxes, borders, walls and gates. RimWorld Together lets servers mark mods as optional, so its mod lists are more flexible. See [COMPARISON.md](COMPARISON.md).

## Is RimLords Online made with AI?

Yes. It is developed with the help of AI (Claude).

## Does it use code from the Multiplayer mod?

Yes. Some time-control code is adapted from the open-source [Multiplayer mod](https://github.com/rwmt/Multiplayer) under the MIT licence. See [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

## Is it an official Ludeon project?

No. RimLords Online is a fan project and is not affiliated with Ludeon Studios.

## Where do I get help?

Ask on [Discord](https://discord.gg/dM9a7JYZWg) and attach your `Player.log`. Server owners should include the last lines from the server window.

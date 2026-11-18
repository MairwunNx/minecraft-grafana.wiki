The dashboard has twelve rows, and shows the ones that fit what it looks at. A server shows every row but “Your world”. A singleplayer world (`side="integrated"` from minecraft-exporter 3.1.0) shows “Your world” instead of Players, Plugins and console, and Chat and events. JVM and Exporter stay folded until you click them. Every panel with a description shows it under the ⓘ next to its title.

A panel marked “Needs a WorldAPI token with …” stays empty until the exporter (or, for the tables, the Infinity data source) has a token with that permission. [Data sources](Data-sources) says which permission fills what.

## Server

Headline numbers, one stat each:

- **Status:** up, down, paused, or frozen. Up when the exporter reached WorldAPI on its last scrape, down when it didn't or Prometheus has nothing fresh from it. Paused: a singleplayer game sits in its menu. Frozen: `/tick freeze` stopped the ticks.
- **Version:** the server software, Paper with its build, Fabric, or NeoForge.
- **Uptime.**
- **TPS** over the last minute. Full speed is 20, unless `/tick rate` changed it: the tile turns orange below 90% of the target and red below 75%.
- **Tick time p95:** 95% of recent ticks took less. Past the tick budget, 50 ms at 20 TPS, the server falls behind.
- **Heap:** the Java heap in use, of its maximum.

## Your world

For a singleplayer world only:

- **Game:** playing or paused. A paused world doesn't tick, so TPS stops too.
- **Play time**, **Level**, **Deaths**, **Diamonds mined**, and **Advancements** of the players you pick: you, and LAN friends if any.
- **Health and food** over time.
- **Mods** in the game with their versions. Needs `server:read`.

## Performance

- **TPS** over one, five, and fifteen minutes, against the rate the server aims for (dashed).
- **Tick time:** the median, the slow ticks, and the slowest, against the tick budget (dashed): 50 ms at 20 TPS. Above it the server can't keep up.
- **Java heap.**
- **CPU** across every core: the server's process and the whole machine.
- **Garbage collection:** the share of time each collector spends collecting. A few percent is normal. Long pauses show up as tick spikes.

## Host

The machine under the server, as WorldAPI sees it. Needs `system:read`.

- **Load average** against the CPU count (long dashes). Above it, work queues up. In a container, its CPU limit shows too (short dashes).
- **Host memory:** in use on the machine, and how much the server's process holds. In a container, its memory limit shows too (short dashes).
- **Disk free** and **Disk left** under the server folder, where the world grows.
- **Open files:** files and sockets the server holds, against its limit.

## Worlds

- **Loaded chunks**, **Entities**, and **Block entities** per world. Hoppers in bulk cost ticks.
- **Most common entities** across every world, now, as a ranked table. One type piling up usually means a farm or a lag source.
- **Weather:** clear, rain, or a thunderstorm over time, in each world that has weather. The legend names the colors.
- **Day:** days the overworld has lived.
- **Time of day** in the overworld: morning, afternoon, sunset, night, or sunrise.
- **Weather now** in the overworld.

## Lag sources

What crowds each world's loaded chunks. Needs `server:read`.

- **Items on the ground**, stacks added up. Thousands usually mean a farm without a collector.
- **Villagers.** Trading halls and breeders cost ticks.
- **Pets and named mobs**, which never despawn.
- **Busiest chunks:** the chunks with the most entities in each world, with their block entities and hoppers. The coordinates are chunk coordinates: multiply by 16 for blocks.

## Players

For servers only.

- **Players online** now, and **Players ever**: everyone who has joined at least once.
- **Online over time**, stacked by the world players are in, with the player limit, and each one's **Ping**.
- **Online now:** world, game mode, coordinates, health and food with a bar each, level, ping, idle time, time played in the range and in all, deaths, and advancements. Coordinates show with `players:private`, or when WorldAPI shows them to everyone.
- **Every player:** lifetime statistics from the game's own counters: played, last seen, first joined, advancements, deaths, mobs and players killed, hearts dealt and lost, blocks mined, diamonds, items crafted, distance traveled, trades, and experience gained. Click a header to sort.
- **Chat by player:** messages each player sent within the time range. Needs `chat:read`.
- **New players:** first-time joins.

## Activity

Counted from WorldAPI's event history since the exporter started, and from the game's statistics. Each bar counts its slice of time.

- **Joins, deaths, advancements.**
- **Played in this period:** time each player spent online within the dashboard's time range, as a ranked table.
- **Mobs killed**, **Blocks mined**, and **Distance traveled**, by player.
- **Deaths by cause** within the time range, with the killer next to the cause when there was one.
- **Other plugins' events:** what other plugins share through WorldAPI.

The tables of the time range (Played in this period, Deaths by cause, Chat by player, Warnings and errors by source) subtract each counter's value at the start of the range, so they don't lose the first event. When Prometheus has no value there, say the exporter was down, they count from zero and show the lifetime total.

## Plugins and console

For servers only.

- **Plugins and mods:** every plugin, or every mod on Fabric and NeoForge, with its kind, version, and state. Needs `server:read`.
- **Console lines** by level. Needs `logs:read`.
- **Warnings and errors by source:** a plugin, Minecraft, or a library, by the last part of its name. Needs `logs:read`.

## Chat and events

For servers only. Three tables read straight from WorldAPI through the Infinity data source, newest first, up to 200 rows each:

- **Chat** within the time range. Needs `chat:read`, and `events.chat: true` in WorldAPI's config.
- **Events** within the time range: joins, leaves, kicks, deaths, advancements, skipped nights, the Ender Dragon or the Wither killed, and finished raids.
- **Console warnings and errors** since the server started. Needs `logs:read`.

## JVM

Folded. Memory pools, non-heap memory, collections per minute by collector, threads, and direct and mapped buffers.

## Exporter

Folded.

- **Scrape time:** how long the exporter took to read WorldAPI.
- **Failed requests** by endpoint, in five-minute bars: timeouts, errors, a server that's down. Missing permissions don't count here.
- **What the token can read:** each WorldAPI endpoint the exporter uses, and whether its token may read it.

Next: [Variables](Variables)

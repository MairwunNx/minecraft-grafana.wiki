The dashboard has twelve rows. The first ten open by default; JVM and Exporter stay folded until you click them. Every panel with a description shows it under the ⓘ next to its title.

A panel marked “Needs a WorldAPI token with …” stays empty until the exporter (or, for the tables, the Infinity data source) has a token with that permission. [Data sources](Data-sources) says which permission fills what.

## Server

Headline numbers, one stat each:

- **Status:** whether the exporter reached WorldAPI on its last scrape.
- **Players online.**
- **TPS** over the last minute; 20 is full speed.
- **Tick time p95:** 95% of recent ticks took less. Past 50 ms the server falls behind.
- **Heap:** the Java heap in use, of its maximum.
- **Uptime.**
- **Version:** the server software; the tooltip's labels hold WorldAPI's version.
- **Players ever:** everyone who has joined at least once.

## Performance

- **TPS** over one, five, and fifteen minutes.
- **Tick time:** the median, the slow ticks, and the slowest, against a red line at 50 ms. Above it the server can't keep 20 TPS.
- **Java heap.**
- **CPU** across every core: the server's process and the whole machine.
- **Garbage collection:** the share of time each collector spends collecting. A few percent is normal; long pauses show up as tick spikes.

## Host

The machine under the server, as WorldAPI sees it. Needs `system:read`.

- **Load average** against the CPU count (dashed). Above it, work queues up.
- **Host memory:** in use on the machine, and how much the server's process holds.
- **Disk free** and **Disk left** under the server folder, where the world grows.
- **Open files:** files and sockets the server holds, against its limit.

## Worlds

- **Loaded chunks**, **Entities**, and **Block entities** per world. Hoppers in bulk cost ticks.
- **Most common entities** across every world, now. One type piling up usually means a farm or a lag source.
- **Weather:** clear, rain, or a thunderstorm, in each world that has weather.
- **Day:** days the overworld has lived.

## Lag sources

What crowds each world's loaded chunks. Needs `server:read`.

- **Items on the ground**, stacks added up. Thousands usually mean a farm without a collector.
- **Villagers.** Trading halls and breeders cost ticks.
- **Pets and named mobs**, which never despawn.
- **Busiest chunks:** the chunks with the most entities in each world, with their block entities and hoppers. The coordinates are chunk coordinates: multiply by 16 for blocks.

## Players

- **Players online** and each one's **Ping**.
- **Online now:** world, game mode, health, food, level, ping, and idle time. Coordinates show with `players:private`, or when WorldAPI shows them to everyone.
- **Played in this period:** time each player spent online within the dashboard's time range.
- **Every player:** lifetime statistics from the game's own counters: played, last seen, first joined, advancements, deaths, mobs, blocks mined, diamonds, distance traveled, and experience gained. Click a header to sort.

## Activity

Counted from WorldAPI's event history since the exporter started, and from the game's statistics. Each bar counts its slice of time.

- **Joins, deaths, advancements.**
- **Deaths by cause** within the time range, with the killer next to the cause when there was one.
- **Mobs killed**, **Blocks mined**, and **Distance traveled**, by player.
- **Other plugins' events:** what other plugins share through WorldAPI, like Mo’Bosses' boss kills and level-ups.
- **Chat by player:** messages each player sent. Needs `chat:read`.
- **New players:** first-time joins.

## Plugins

- **Bosses alive:** Mo’Bosses bosses in the world now.
- **Bans**, **Operators**, and **Whitelisted.** Need `players:moderate`.
- **Plugins:** every plugin with its version and state. Needs `server:read`.
- **Bosses by class:** Mo’Bosses bosses spawned (up) and killed (down).

## Console

The server's console, counted by the exporter. Needs `logs:read`.

- **Console lines** by level.
- **Warnings and errors by source:** a plugin, Minecraft, or a library.

## Chat and events

Three tables read straight from WorldAPI through the Infinity data source, newest first, up to 200 rows each:

- **Chat** within the time range. Needs `chat:read`, and `events.chat: true` in WorldAPI's config.
- **Events** within the time range: joins, leaves, kicks, deaths, advancements, skipped nights, boss kills, and finished raids.
- **Console warnings and errors** since the server started. Needs `logs:read`.

## JVM

Folded. Memory pools, non-heap memory, collections per minute by collector, threads, and direct and mapped buffers.

## Exporter

Folded.

- **Scrape time:** how long the exporter took to read WorldAPI.
- **Failed requests** by endpoint: timeouts, errors, a server that's down. Missing permissions don't count here.
- **What the token can read:** each WorldAPI endpoint the exporter uses, and whether its token may read it.

Next: [Variables](Variables)

The Minecraft dashboard shows a Minecraft server on Paper, Fabric, or NeoForge, or a singleplayer world, in Grafana: how fast it ticks, what fills its worlds, who plays and what they do, and the chat. It draws the metrics of [minecraft-exporter](https://github.com/MairwunNx/minecraft-exporter), which reads the server through [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi). This wiki walks you through it step by step: start with [Installation](Installation) and follow the “Next” links.

## For server owners

1. [Installation](Installation): from grafana.com, from the release file, or provisioned.
2. [Data sources](Data-sources): Prometheus with minecraft-exporter, and Infinity with WorldAPI.
3. [Keeping it private](Keeping-it-private): why a token-fed Grafana needs a login.
4. [What the dashboard shows](What-the-dashboard-shows): every row and panel.
5. [Variables](Variables): the server, the players, and the restart marks.
6. [Troubleshooting](Troubleshooting)

## For developers

- [Editing the dashboard](Editing-the-dashboard)
- [Releasing](Releasing)

The dashboard needs three things around it:

- **Grafana 13** or newer. The dashboard is a v2 dashboard, which hides the rows a server or a singleplayer world doesn't need.
- **Prometheus** scraping [minecraft-exporter](https://github.com/MairwunNx/minecraft-exporter), which reads a Paper server through [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi).
- **The Infinity plugin** for Grafana, only for the chat, event, and console tables. [Data sources](Data-sources) sets it up.

Pick one of three ways in. Each brings the same dashboard, with the uid `minecraft-worldapi` and the title “Minecraft server (minecraft-exporter)”.

## From grafana.com

1. In Grafana, open **Dashboards → New → Import**.
2. Enter `25941` and press **Load**.
3. Pick a folder and press **Import**.
4. At the top of the dashboard, pick your Prometheus in the “Prometheus” variable.

grafana.com gets each release a little after GitHub, since its revisions go up by hand. For the newest one, import the release file.

## From the release file

1. Download [`minecraft.json`](https://github.com/MairwunNx/minecraft-grafana/releases/latest/download/minecraft.json). This link always reaches the newest release.
2. In Grafana, open **Dashboards → New → Import** and upload the file.
3. Pick a folder and press **Import**, then pick your Prometheus at the top.

Dashboard settings show the release in the description, like “(v1.1.0)”.

## Provisioned from a folder

Grafana can load the dashboard from disk on start and reload it when the file changes. The dashboard picks its data sources through variables, so the file needs no editing.

1. Put `minecraft.json` in a folder Grafana can read, like `/var/lib/grafana/dashboards/`.
2. Point a dashboard provider at that folder, in `provisioning/dashboards/minecraft.yml`:

   ```yaml
   apiVersion: 1
   providers:
     - name: minecraft
       type: file
       options:
         path: /var/lib/grafana/dashboards
   ```

3. Restart Grafana. The dashboard opens at `/d/minecraft-worldapi`.

To update it, download the newest `minecraft.json` over the old one. Don't edit a provisioned copy in Grafana: the next file change replaces it.

minecraft-exporter's [`examples/`](https://github.com/MairwunNx/minecraft-exporter/tree/master/examples) folder holds a whole stack in Docker Compose: Prometheus, Grafana with both data sources, and this dashboard, provisioned.

Next: [Data sources](Data-sources)

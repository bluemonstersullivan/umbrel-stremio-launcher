# Stremio Launcher for Umbrel

This Community App Store adds a dashboard launcher for an existing Stremio Web
server at `http://192.168.4.112:8080`. It does not install a second Stremio
server.

## Install

1. Upload these files to the root of a public GitHub repository, preserving the
   directory structure.
2. In Umbrel, open **App Store > Community > Add Community App Store**.
3. Paste the GitHub repository URL.
4. Open the **Stremio Launcher App Store** and install **Stremio**.

Umbrel exposes the launcher on port `48192` and proxies it to Stremio on port
`8080`. If the Stremio host address changes, update `APP_HOST` in
`stremio-launcher-stremio/docker-compose.yml`, commit the change, refresh the
Community App Store, and update or reinstall the launcher.
submission: https://github.com/bluemonstersullivan/umbrel-stremio-launcher

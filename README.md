# Tantalar for Unraid

One Unraid container handles media search, automation, downloads, library management and playback. The Usenet and BitTorrent clients come built in. Connect your own indexers for search and a Usenet provider if you use Usenet.

The library, player, indexers and download clients run as independent plugins. You can restart an indexer while a film keeps playing, or [build your own plugin](https://github.com/tantalarapp/tantalar/blob/main/docs/guides/first-plugin.md).

Tantalar adds imports to your library immediately, so you can schedule scans for external changes when your disks are already active. It streams compatible files directly to avoid video conversion. Watch in a browser or a [compatible Jellyfin app](https://github.com/tantalarapp/tantalar/blob/main/docs/guides/jellyfin-clients.md).

This release is alpha software. Back up your settings, database and media before updates.

## New installation

1. Create a database directory on a mounted pool. For a pool named cache, use /mnt/cache/appdata/tantalar/db. Keep it on that pool. Do not use /mnt/user for the database.
2. Select a writable media share. Tantalar stores downloads in its downloads subfolder. Choose library folders under /media.
3. Keep the web port on a trusted network. Open the WebUI and create the administrator account immediately.

Existing installation? Keep your original folder mappings and configuration. See the [Unraid guide](https://github.com/tantalarapp/tantalar/blob/main/docs/guides/unraid.md) before changing any paths.

[Support](https://github.com/tantalarapp/tantalar/discussions)

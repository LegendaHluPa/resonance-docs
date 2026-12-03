# Installation

## Requirements

- **Paper or Folia**, Minecraft **1.21.4 or newer** (tested on 1.21.4, 1.21.11 and 26.3). Forks of Paper
  (Purpur, Pufferfish…) work as well. Spigot is not supported.
- **Java 21** or newer (whatever your server version needs).
- **[PacketEvents](https://modrinth.com/plugin/packetevents)** 2.14 or newer — a free plugin, install it next to Resonance.
- Players: any client the server accepts. Sounds work on every version; the `/soundsettings` dialog needs 1.21.6+
  (older clients get a chest menu).

## First start

1. Put `PacketEvents` and `Resonance` into `plugins/` and start the server.
2. Resonance creates `plugins/Resonance/` with `config.yml`, `messages.yml`, `sequences.yml`, `triggers.yml` and a
   `sounds/` folder, builds the resource pack and starts its web server:
   ```
   [Resonance] Web server listening on 0.0.0.0:8765 — links use the address each player connects with ...
   [Resonance] Web server is also reachable on the game port (25565)
   [Resonance] Resource pack built: 0 sound(s), ...
   ```
3. Run `/sounds editor` in game (operators have access by default) and open the link.

## Hosting

Players download the resource pack, and you open the editor, from Resonance's built-in web server.
Its address must be reachable from the internet.

### Hosts with a single port (most game hosts)

Nothing to do: with `web.share-game-port: true` (the default) the pack and the editor are served on the game port
itself. Minecraft players are not affected in any way.

You do not have to set any address either: each player gets links built from the address **they** connected with —
a player who joined `play.example.com` downloads the pack from `http://play.example.com:25565`, a player who joined
by IP downloads it from that IP. Set `web.public-url` only to force one address (for HTTPS, for example):

```yaml
web:
  public-url: "https://sounds.example.com"
```

### Behind Velocity or BungeeCord

Players join through the proxy, so the game port of this server is usually closed to the internet.
Open a separate port for Resonance (`web.port`, 8765 by default) on this server and set:

```yaml
web:
  public-url: "http://play.example.com:8765"
```

Each backend server with Resonance needs its own port, or an HTTPS proxy in front (see [HTTPS](HTTPS.md)).
Resonance warns in the console when it detects a proxy setup.

### HTTPS

On a public server, encrypt editor links — it takes a few minutes with Cloudflare: [HTTPS guide](HTTPS.md).

## Several servers (network)

- Settings that players choose in `/soundsettings` can be shared: set `database.type: mysql` on every server.
- Sounds, presets and triggers live in each server's `plugins/Resonance/` folder. Copy the folder (or sync it) to
  share them.

## Updating

Replace the jar and restart. Your sounds, presets, triggers and settings are kept. New options of `config.yml`
work with their default values even if they are not in your file yet; see `CHANGELOG.md` for what changed.

## Uninstalling

Remove the jar. `plugins/Resonance/` keeps your sounds (`sounds/*.ogg`) — they are ordinary Ogg Vorbis files.

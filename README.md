# Resonance — documentation

Resonance adds your own sounds to a Minecraft server without any client mods: upload audio in a web editor,
and players hear it right away. It also gives every sound on the server 3D acoustics: walls muffle sounds,
caves and closed rooms add an echo.

| Guide | What is inside |
|---|---|
| [Installation](INSTALLATION.md) | Requirements, first start, hosting with one port, proxies, updating |
| [Web editor](EDITOR.md) | Uploading sounds, sizes, presets, triggers |
| [Commands & permissions](COMMANDS.md) | Every command and permission |
| [Configuration](CONFIGURATION.md) | `config.yml`, `sequences.yml`, `triggers.yml`, `messages.yml` |
| [3D acoustics](ACOUSTICS.md) | How it works, tuning, testing, performance |
| [ItemsAdder, Nexo, Oraxen, CraftEngine](PACK-MERGING.md) | One resource pack together with your item plugin |
| [HTTPS](HTTPS.md) | Encrypting editor links with Cloudflare or nginx |
| [FAQ & troubleshooting](FAQ.md) | Common problems and their fixes |

## Quick start

1. Install [PacketEvents](https://modrinth.com/plugin/packetevents) and Resonance, restart the server.
2. Join the server and run `/sounds editor` — click the link in chat.
3. Drop an audio file (mp3, wav, ogg…) onto the page, press **Upload**, then **Apply to server**.
4. Players get the new sound immediately. Play it with `/playsound resonance:<name> master @s`,
   or build a preset in the **Presets** tab and use `/sounds play <preset>`.

That is all for a server on your own PC. On a hosted server, read [Installation → Hosting](INSTALLATION.md#hosting)
once: the pack must be reachable from the internet.

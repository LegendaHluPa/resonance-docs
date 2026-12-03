# Changelog

## 1.0.0 — first release

### Custom sounds
- Web editor in the browser (`/sounds editor`): drag & drop any audio (mp3, wav, ogg, flac, m4a), converted to
  Ogg Vorbis mono in the browser — no tools to install, works offline.
- Size presets (Small / Balanced / High), silence trimming, one-click "Compress" for sounds already on the server,
  resource pack size with warnings.
- Preview exactly like in game (pitch changes speed), "Play in game", ready `/playsound` command.
- Apply without restarting: the pack is rebuilt and pushed to online players (`/sounds reload` does the same).

### Resource pack
- Built automatically (deterministic zip, SHA-1), hosted by the plugin itself, sent next to the server's own pack.
- Works on hosts with a single port: the pack and the editor are served on the game port.
- Merge mode for ItemsAdder, CraftEngine, Nexo, Oraxen and other pack plugins: the sounds go into their pack, players
  download one pack. Startup hints tell exactly what to configure.
- Long sounds (10 s+) are streamed by the client.

### Presets and triggers
- Sound presets (Sound Sequences): layers with delay, volume and pitch, timeline editor in the browser.
- Triggers: join, first join, quit, death, respawn, world change, block click → a preset or a single sound,
  for the player or everyone nearby, with worlds, permission, cooldown and delay. Editable in the browser.

### 3D acoustics
- Walls muffle sounds (volume and pitch by the thickness of the obstacle), enclosed places add echo.
- Sound bends around obstacles: single blocks, pillars and nearby openings barely muffle; solid walls do.
- Works for every sound, vanilla included (explosions too); players can turn it off for themselves.
- Visible sound waves in `/sounds acoustics test`: glowing rings (horizontal and through you) — new rings start from corners where the sound bends around them, blue through walls, white rings come back where it echoes.

### Players
- `/soundsettings`: music and ambient volume, 3D acoustics on/off — a dialog on 1.21.6+ clients, a chest menu otherwise.
- Settings stored in SQLite or MySQL.

### Platforms
- Paper and Folia, Minecraft 1.21.4 and newer (tested on 1.21.4, 1.21.11 and 26.3).

### Security
- Editor links are single-use tokens that expire; a new link revokes the old one.
- Request limits, automatic blocking of addresses trying invalid links, strict browser security headers,
  console log of where the editor is opened from. HTTPS guide: `docs/HTTPS.md`.

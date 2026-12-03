# Configuration

All files are in `plugins/Resonance/`. Apply changes with `/sounds reload`; only `web.*` (ports, addresses)
needs a restart. A file with a YAML mistake is not loaded — the console shows the line and what is wrong, and the
plugin keeps the previous version, so a typo never switches your sounds off.

## config.yml

Every option is explained in the file itself. The ones you are most likely to change:

| Option | Default | Meaning |
|---|---|---|
| `namespace` | `resonance` | Prefix of your sound ids: a sound `boom` is `resonance:boom` |
| `web.share-game-port` | `true` | Serve the pack and the editor on the game port (one-port hosts) |
| `web.public-url` | `""` | Force one address, e.g. `https://sounds.example.com`. Empty = the address each player joined with |
| `web.port` | `8765` | Separate web port (needed behind Velocity/BungeeCord) |
| `web.trusted-proxies` | `[]` | Your HTTPS proxy addresses — see [HTTPS](HTTPS.md) |
| `web.editor-session-minutes` | `30` | How long an editor link works |
| `web.max-upload-mb` | `16` | Largest sound file you can upload |
| `pack.required` | `false` | Kick players who decline the pack |
| `pack.prompt` | text | Text of the "Download resource pack?" screen (MiniMessage) |
| `pack.mode` | `standalone` | `merge` = put the sounds into ItemsAdder/Nexo/CraftEngine's pack — [guide](PACK-MERGING.md) |
| `acoustics.enabled` | `true` | 3D acoustics on the whole server |
| `acoustics.disabled-worlds` | `[]` | Worlds without acoustics |
| `acoustics.occlusion.volume-per-block` | `0.6` | How strongly walls muffle — [tuning](ACOUSTICS.md#tuning) |
| `menu.settings-style` | `auto` | `/soundsettings` as `dialog`, `chest` or `auto` |
| `database.type` | `sqlite` | `mysql` to share player settings across servers |

## Sounds: `sounds/`

Uploaded sounds are stored as `plugins/Resonance/sounds/<folder>/<name>.ogg`. You can also copy `.ogg` files there
yourself (Ogg Vorbis, **mono** — stereo sounds are not positioned in 3D by Minecraft) and run `/sounds reload`.

Sound id = namespace + path with dots: `sounds/guns/shot.ogg` → `resonance:guns.shot`.
File names are normalized: `Big Boom.ogg` becomes `resonance:big_boom`.

Sounds of 10 seconds and longer are streamed by the client (like vanilla music), so long tracks do not use memory.

## Presets: sequences.yml

A preset plays one or more sounds with delays — one "composite" sound. Easiest to build in the editor
(**Presets** tab), but the file is plain YAML:

```yaml
sequences:
  explosion_big:
    category: block            # master, music, record, weather, block, hostile, neutral, player, ambient, voice
    layers:
      - { sound: minecraft:entity.generic.explode, delay: 0, volume: 1.0, pitch: 1.0 }
      - { sound: resonance:thunder_far,             delay: 4, volume: 0.8, pitch: 0.9 }
```

| Field | Range | Meaning |
|---|---|---|
| `delay` | 0–1200 ticks | When the layer starts (20 ticks = 1 second) |
| `volume` | 0–4 | Above 1 the sound is not louder, it is heard from farther away (like vanilla) |
| `pitch` | 0.5–2 | Speed and pitch together (like vanilla) |
| `category` | see above | Which game volume slider applies; `music`/`record` and `ambient`/`weather` also follow `/soundsettings` |

Up to 32 layers per preset. Play with `/sounds play <preset> [player]`.

## Triggers: triggers.yml

A trigger plays a preset or a single sound when something happens. Edit them in the editor (**Triggers** tab — they
work immediately, and your comments in the file are kept) or by hand:

```yaml
triggers:
  death-thud:
    event: death               # join, first-join, quit, death, respawn, world-change, block-click
    preset: explosion_big      # ...or instead: sound: minecraft:block.bell.use (+ volume, pitch, category)
    target: nearby             # player = only them; nearby = everyone around, in 3D with acoustics
    cooldown: 5                # seconds per player
    delay: 0                   # ticks
    worlds: []                 # empty = all worlds
    permission: ""             # empty = everyone
  door-creak:
    event: block-click
    preset: door_creak
    target: nearby
    blocks: [OAK_DOOR, SPRUCE_DOOR]   # block-click only; empty = any block
    enabled: false             # keep it in the file but switch it off
```

Notes:
- `quit` works only with `target: nearby` — the player who left cannot hear anything.
- A click that another plugin cancels (a protected region) plays no sound. Only the main hand counts.
- The resource pack loads a few seconds after joining: give `join`/`first-join` triggers that use **custom** sounds
  a `delay` of about 100 ticks. Vanilla sounds need no delay.

## messages.yml

Every text the plugin shows, in [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format.
Placeholders in `<angle brackets>` are filled in by the plugin. Translate or restyle freely; missing keys fall back
to the defaults.

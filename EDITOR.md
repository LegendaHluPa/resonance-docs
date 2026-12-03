# Web editor

Open it with `/sounds editor` and click the link (from the console the link is printed). The link is personal:
anyone who has it can change sounds on your server until it expires (30 minutes by default). Running the command
again gives a new link and revokes the old one. Do not share it, and see [HTTPS](HTTPS.md) for public servers.

The editor has three tabs.

## Sounds

**Upload.** Drop audio files onto the page (mp3, wav, ogg, flac, m4a — anything your browser can play).
Each file is converted right in your browser to the format Minecraft needs: Ogg Vorbis, mono. Nothing is installed
and the files never go through a third-party service.

- **Name** — becomes the sound id: `resonance:<name>`. **Folder** (optional) groups sounds: folder `guns` and
  name `shot` give `resonance:guns.shot`.
- **Size** — the quality/size trade-off, remembered in your browser:
  - *Small* — 22 kHz, about 35 kbit/s. Steps, clicks, ambience, voice — usually indistinguishable in game.
  - *Balanced* (default) — 44.1 kHz, about 60 kbit/s. Good for almost everything.
  - *High* — 44.1 kHz, about 100 kbit/s. Music and detailed sounds.
  The resulting size is shown before you upload; changing the setting re-encodes the queue.
- **Trim silence** — cuts silence at the start and the end, so the sound plays without delay.
- **Preview** — play button and waveform; the Pitch and Volume sliders behave exactly like in game
  (pitch changes the speed too).

**Apply.** Uploaded sounds reach players after **Apply to server**: the pack is rebuilt and pushed to everyone online
— no rejoin needed. The counter on the button shows changes that are not applied yet.

**Sounds on the server.** The list shows every sound with its size and whether players already have it.
- Click a name to copy its id; **Play in game** plays it to you (after it is applied).
- **Compress** re-encodes a sound with the current Size settings; **Compress all** does it for every sound.
  A sound is replaced only if it gets at least 10% smaller.
- The resource pack size is shown above the list. From 25 MB you get a warning — players download the pack when
  they join, and a heavy pack makes joining slow.

## Presets

A preset combines several sounds into one: layers with their own delay, volume and pitch.

- **+ New** creates a preset; the name is what you use in `/sounds play <name>`.
- Each layer: a sound (start typing for suggestions — Minecraft's sounds and your applied ones), delay in ticks
  (20 = 1 s), volume and pitch. Badges show *custom*, *game only* (a Minecraft sound) or *unknown* (does not exist —
  it would be silent).
- **⇥ after previous** starts a layer exactly when the previous one ends.
- The timeline shows the layers with their real length (for your own sounds).
- **Preview in browser** plays your own sounds; Minecraft's sounds are not available in a browser — use
  **Play in game**.
- **Save** — presets work right away, no Apply needed. Category sets which volume slider applies.

## Triggers

Play a preset or a single sound when something happens to a player: join, first join, quit, death, respawn,
world change, right-click on a block.

- The switch in the list turns a trigger on or off. Entries of `triggers.yml` with mistakes are shown in red with
  the reason.
- **Play**: a *Preset* or a *Single sound* (with volume, pitch and category).
- **Who hears it**: the player only, or everyone nearby (positioned in 3D, muffled by walls).
- **Delay**, **Cooldown** (per player), **Blocks** (for block clicks), **Worlds**, **Permission**.
- Problems are shown before you save; the Save button stays disabled until they are fixed.
- **Test in game** plays what is in the form to you, without saving.
- **Save** — the trigger works immediately; only this trigger changes in `triggers.yml`, your comments stay.

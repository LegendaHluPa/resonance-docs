# 3D acoustics

Resonance changes how every positioned sound reaches each player — vanilla sounds included (mobs, blocks, doors,
explosions), not only your own:

- **Walls muffle.** Between the sound and the player Resonance measures how much solid block the sound passes
  through. Each block of wall makes it quieter and a little lower ("dull"). Only full, opaque blocks count as wall:
  doors, glass, leaves, fences, slabs and other see-through or partial blocks let sound through.
- **Sound bends around obstacles**, like a real wave: a single block, a pillar, a tree trunk or an opening next to
  the line of sight barely muffle it; only a solid wall or a closed room muffles it fully.
- **Enclosed places echo.** In caves, halls and closed rooms short sounds get one or two quiet repeats.
- Every player hears the result for **their own** position: two players on different sides of a wall hear the same
  sound differently.

Players can switch acoustics off for themselves in `/soundsettings`. You can disable them in some worlds or entirely
in `config.yml`.

## Trying it out

1. Stand where a sound should come from: `/sounds acoustics mark`.
2. `/sounds acoustics test <preset>` — the preset plays at the mark repeatedly (for about 45 s).
3. Watch the rings (only you see them; they glow through walls). Solid rings spread from the mark like ripples on
   water — horizontally and in a vertical plane through you, so you also see what is heard above and below:
   - **light blue** — the sound is heard in full;
   - **turquoise rings starting from a corner or an edge** — the sound bends around the obstacle into the space
     behind it (the edge becomes a new source of the wave, like in real acoustics);
   - **blue** — the sound passes through a wall, muffled; a **gap** — it can no longer be heard there;
   - **white rings coming back** from the walls in an enclosed place — players hear an echo there (Resonance adds
     the echo by how enclosed a place is; the rings illustrate it).
4. Walk behind a wall, into a room, close a door. The action bar shows what Resonance computed for you: walls,
   volume, pitch, enclosure, echo.
5. `/sounds acoustics stop` ends the test.

`/sounds acoustics` alone shows how enclosed your current position is and whether sounds get an echo there.

## Tuning

In `config.yml` → `acoustics`:

| Option | Default | Effect |
|---|---|---|
| `occlusion.volume-per-block` | 0.6 | Share of volume each block of wall removes. 0.6: one wall → 40 %, two → 16 % |
| `occlusion.pitch-per-block` | 0.08 | How much lower a muffled sound gets |
| `occlusion.max-blocks` | 4 | Thicker walls do not muffle further |
| `occlusion.min-volume` | 0.08 | A sound never gets quieter than this |
| `echo.min-enclosure` | 0.7 | How closed a place must be for an echo (share of directions with walls) |
| `echo.volume`, `echo.second-volume` | 0.35, 0.15 | Loudness of the repeats |
| `echo.max-sound-length` | 1.5 s | Longer sounds get no echo (a delayed copy of music sounds like a duplicate) |
| `scan-radius` | 16 | Blocks around the player taken into account |

Hearing is logarithmic: values below ~0.3 per block are barely noticeable.

## Performance

Block snapshots are taken in the player's own thread at most twice a second and only when they move; sounds are
then processed from that snapshot. Measured cost: about **0.7 ms of CPU per second per player**, around 0.6 ms per
snapshot. `/sounds acoustics stats` shows the numbers on your server.

## Limitations

- Minecraft sets a sound's volume once, when it starts. A long sound (music, speech) keeps the muffling it had at its
  start even if the player walks around a corner. Short sounds — almost all of them — are not affected.
- Sounds attached to an entity (some mob sounds) carry no position in the packet; they get echo but no muffling.

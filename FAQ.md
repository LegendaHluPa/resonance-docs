# FAQ & troubleshooting

Turn on `debug: true` in `config.yml` (then `/sounds reload`) to see in the console what Resonance does:
which pack is sent to whom, whether the player loaded it, what acoustics computed for each sound.

## Players do not get the resource pack / "Failed to download"

- With `debug: true` the console shows the exact link each player got (`Sent resource pack to <player>: <url>`).
  Open it in a browser **from another computer**: if it does not load, the player cannot download it either.
- Without `web.public-url` the link uses the address the player joined with, on the game port. If you turned
  `web.share-game-port` off, that address must also reach `web.port`.
- Behind Velocity/BungeeCord the game port of the backend server is closed — use `web.port` and `public-url`.
- `pack.mode: merge` → Resonance does not send a pack; your item plugin does. Run its rebuild command
  (`iazip`, `ce reload all`…) and check the console hints.

## The pack loads but my sound is silent

- Was it applied? The editor shows *not applied* next to new sounds → press **Apply to server**.
- Check the id: `/sounds list` shows every sound in the pack; click one to paste a working `/playsound`.
- A `join` trigger with a custom sound needs a `delay` (~100 ticks): the pack is still loading when the player joins.
- In a preset, a red *unknown* badge means the sound does not exist.

## The editor link does not open

- Use the link from the **latest** `/sounds editor` — a new link revokes the old one, and links expire.
- `This link is not encrypted` in chat is a reminder, not an error — see [HTTPS](HTTPS.md).
- "Too many invalid editor links from your address": your address tried many old links; wait 15 minutes or use the
  current link.
- On a hosted server, check the address the same way as for the pack (above).

## Uploading a file fails

- "Browser cannot decode this file": the browser does not support that format — convert it to mp3/wav first.
- "Too large": the encoded file is bigger than `web.max-upload-mb` — choose a smaller Size or trim the audio.

## My sound plays "in the head", not from a position

Stereo files are not positioned by Minecraft. Sounds uploaded through the editor are always converted to mono;
if you copied `.ogg` files into `sounds/` yourself, make sure they are mono.

## The pack is big / players wait long when joining

Use **Compress all** with the *Small* size in the editor, and remove sounds you do not use. Long music is fine
with *Balanced*; most effects sound the same with *Small* at a third of the size.

## Acoustics: I barely notice it / it is too strong

Change `acoustics.occlusion.volume-per-block` (default 0.6) — see [tuning](ACOUSTICS.md#tuning). Test with
`/sounds acoustics mark` and `/sounds acoustics test <preset>`.

## A long sound does not change when I walk behind a wall

That is a Minecraft limitation: a sound's volume is set once, when it starts. See [limitations](ACOUSTICS.md#limitations).

## Does it work with ViaVersion, ProtocolLib, other packet plugins?

Yes — tested with ViaVersion/ViaBackwards, ProtocolLib, CraftEngine and ItemsAdder. Resonance uses PacketEvents.

## Is it safe to give `/sounds editor` to staff?

The editor can upload and delete sounds and change presets and triggers — give `resonance.command.editor` only to
people you would let edit the server files. Every editor action is logged in the console with the player's name,
and the address the editor is opened from is logged too.

## Where are my files?

`plugins/Resonance/sounds/` — your sounds (normal `.ogg` files), `sequences.yml` — presets, `triggers.yml` —
triggers, `data.db` — players' settings (SQLite), `pack/` — built packs (rebuilt automatically, safe to delete).

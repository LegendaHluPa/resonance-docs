# Commands & permissions

`/sounds` has an alias: `/resonance`. Everything under `/sounds` is for admins (operators by default).

## Admin commands

| Command | What it does | Permission |
|---|---|---|
| `/sounds` | Command list | `resonance.command.help` |
| `/sounds editor` | Link to the web editor (valid 30 min; a new link revokes the old one) | `resonance.command.editor` |
| `/sounds reload` | Reload configs, presets and triggers, rebuild the pack and push it to online players | `resonance.command.reload` |
| `/sounds list` | Custom sounds in the pack (click one to paste `/playsound`) | `resonance.command.list` |
| `/sounds play <preset>` | Play a preset to yourself | `resonance.command.play` |
| `/sounds play <preset> <player>` | Play a preset to another player | `resonance.command.play.others` |
| `/sounds triggers` | Loaded triggers and their state | `resonance.command.triggers` |
| `/sounds acoustics` | Acoustics at your position (how enclosed it is, will there be an echo) | `resonance.command.acoustics` |
| `/sounds acoustics mark` | Mark your position as a test sound source | `resonance.command.acoustics` |
| `/sounds acoustics test <preset>` | Play the preset at the mark repeatedly and show the sound waves — walk behind walls and listen | `resonance.command.acoustics` |
| `/sounds acoustics stop` | Stop the test | `resonance.command.acoustics` |
| `/sounds acoustics stats` | CPU time the acoustics used since the previous call | `resonance.command.acoustics` |
| `/sounds resend [player]` | Send the resource pack again | `resonance.command.resend` / `.resend.others` |

`resonance.admin` gives all of the above.

**`resonance.command.editor` lets the holder upload and delete sounds on the server — give it only to people you trust.**

## Player commands

| Command | What it does |
|---|---|
| `/soundsettings` | Personal settings: a dialog with sliders (1.21.6+) or a chest menu |
| `/soundsettings info` | Current settings as text |
| `/soundsettings music <0-100>` | Volume of music played by the server (presets/sounds in the `music` and `record` categories) |
| `/soundsettings ambient <0-100>` | Volume of background sounds (`ambient` and `weather` categories) |
| `/soundsettings acoustics <on\|off>` | 3D acoustics for this player |

Permission: `resonance.settings` — **everyone has it by default**.

The volume settings apply to sounds played by Resonance (presets, triggers). Vanilla sounds follow each
player's own game options.

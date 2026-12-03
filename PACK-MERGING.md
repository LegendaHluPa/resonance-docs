# Together with ItemsAdder, Nexo, Oraxen, CraftEngine

Item plugins build their own resource pack. Resonance can live next to them in two ways.

## Option 1 — two packs (default, nothing to set up)

`pack.mode: standalone`. Resonance sends its own small pack in addition to theirs; Minecraft 1.20.3+ clients keep
both. Tested with CraftEngine. Players see two packs in the download prompt.

## Option 2 — one pack (recommended with an item plugin)

`pack.mode: merge`. Resonance does not send a pack. After every build it writes its sounds
(`assets/<namespace>/…`) into a folder that your item plugin includes in **its** pack, then runs that plugin's
rebuild command. Players download a single pack, and **Apply to server** in the editor updates it automatically.

Only Resonance's own namespace folder is written; nothing else in the target folder is touched, and an existing
`pack.mcmeta` is never overwritten. Unchanged sounds are not exported again, so restarts do not trigger rebuilds.

On startup Resonance detects these plugins and prints in the console exactly what is still missing.

### ItemsAdder

`plugins/Resonance/config.yml`:
```yaml
pack:
  mode: merge
  merge:
    export-to: ["Resonance/export/pack"]
    after-export-commands: ["iazip"]
```
`plugins/ItemsAdder/config.yml` — add the folder to the existing list:
```yaml
resource-pack:
  zip:
    merge_other_plugins_resourcepacks_folders:
      - ModelEngine/resource pack
      - Resonance/export/pack
```
Restart, run `iazip` once. Tested with ItemsAdder 4.0.18.

### CraftEngine

`plugins/Resonance/config.yml`:
```yaml
pack:
  mode: merge
  merge:
    export-to: ["Resonance/export/pack"]
    after-export-commands: ["ce reload all"]
```
`plugins/CraftEngine/config.yml`:
```yaml
resource-pack:
  merge-external-folders:
    - "ModelEngine/resource pack"
    - "Resonance/export/pack"
```
Restart, run `ce reload all` once. Tested with CraftEngine 26.11.

### Nexo

`plugins/Resonance/config.yml`:
```yaml
pack:
  mode: merge
  merge:
    export-to: ["Nexo/pack/external_packs/Resonance"]
```
Nexo merges everything in `pack/external_packs`. After changing sounds, reload Nexo's pack with its reload command
(add it to `after-export-commands` to make it automatic).

### Oraxen and other plugins

Point `export-to` at a folder that plugin merges into its pack, or use the zip that Resonance always writes:
`plugins/Resonance/export/resonance-pack.zip` (also usable with pack-merging plugins and for manual merging).
Add the plugin's pack rebuild command to `after-export-commands`.

## Game port

ItemsAdder and CraftEngine can host their pack on the game port too. Resonance shares the port with them: it only
takes requests under `/resonance/…` and passes everything else to them.

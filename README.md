# Pooltoy Origin

A custom origin for the [Origins](https://modrinth.com/mod/origins) mod: the **Pooltoy**, an inflatable that bounces, floats and drifts, but pops easily.

**Targets:** Minecraft **1.20.1** with Origins. It works on **Fabric** (Origins 1.10.x, which includes Apoli 2.9.x) and on **Forge** (the Origins Forge port by EdwinMindcraft, which includes the Forge Apoli). `pack_format` is **15**, the same number for data packs and resource packs on 1.20.1.

It ships as **one mod file**, `Pooltoy-<version>.jar`, which works on Forge, NeoForge and Fabric. It contains the origin and its powers (`data/`) and the English names (`assets/`). Separate data pack and resource pack zips are also built, for anyone who would rather not add a mod.

## Powers

| Power | File | Effect | Apoli type(s) |
|---|---|---|---|
| Air Pressure | `air.json` | The air gauge everything else reads: 0–300%, full at 100%, shown as a HUD bar (full is one third of the bar). **Pump** (hold the primary ability key): +5% per pump, costs hunger. At **5% air or less** you are too flat to pump yourself: the key only wheezes, and another player has to blow you up by **right-clicking you with an empty hand** (not sneaking; +10% per click, works at any pressure up to 300%). You can keep pumping far past full, up to 300%, where the skin won't take any more. **Valve** (hold the secondary key): −5% per puff, and the jet pushes you the way you're looking. Past **200%** you can't reach your own valve any more: the key does nothing, and only another player can let your air out, by **sneaking and right-clicking you** (−10% per click, works at any pressure). Slow seepage: −1% per 30 s down to 60%; while overinflated −1% per 5 s, but only up to 200%. **Heat** (Nether, hot biomes with temperature ≥ 1.5, or being on fire) expands the air: +1% per 5 s up to 115%. **Cold** (biome temperature < 0.15) shrinks it: −1% per 5 s down to 75% (not past 200%). Respawning refills to 100% and removes all holes | `apoli:multiple` → `apoli:resource` + 2× `apoli:active_self` + 2× `apoli:action_on_being_used` + 4× `apoli:action_over_time` + `apoli:action_on_callback` |
| Inflated | `wide.json` | At full pressure: looks 1.25× as wide, hitbox 1.66× as wide (about 1 block). Both scale with air (see Deflating). Needs **Pehkui**; does nothing without it | `apoli:action_on_callback` + `apoli:execute_command` (`scale set pehkui:model_width 1.25` / `pehkui:hitbox_width 1.66`, reset on removal, reapplied on respawn) |
| Deflating | `deflate.json` | Size and speed follow **air pressure**, not health. Pehkui `height`/`width` go from 150%/220% at 300% air through 100% (95–109% air) down to 50%/60% at 0% air, where the hitbox is about 0.9 blocks tall and 0.6 wide, so a flat pooltoy fits through 1-block gaps. **Base speed is 75% of a normal player's at any pressure**; the penalties below multiply on top of it (so −70% leaves about 22% of normal speed). Speed when soft: −15% under 75% air, −30% under 50%, −50% under 25%, −70% at 5% or less. Speed when overinflated: every pump past 100% costs another 2% (applied as −4% per 10% air), down to −80% at 300% | `apoli:multiple` → `apoli:action_over_time` (every 10 ticks, `apoli:if_else_list` on `apoli:resource` → `scale set pehkui:height …` / `pehkui:width …`) + `apoli:action_on_callback` (delay set / reset) + `apoli:attribute` (base −25%) + 24× `apoli:conditioned_attribute` (`generic.movement_speed` per pressure band) |
| Leaky | `leak.json` | Holes, not health loss. Each piercing hit (same hits as Puncturable) adds 1 hole, each burn adds 1 (at most one per 3 s), up to 5; a second HUD bar shows them. Each hole leaks 2% air per second, with a hiss that gets louder with more holes (bubbles underwater). Holes never close on their own: hold a patch item and press the primary key to seal one (uses up the item). Pierced while overinflated (>100% air): **burst**, +3 holes and −40% air at once. This is also the only way a pooltoy stuck past 200% gets smaller without help | `apoli:multiple` → `apoli:resource` (hole count) + 2× `apoli:action_when_damage_taken` + `apoli:action_over_time` |
| Limp | `limp.json` | Low air makes you floppy. 25–49% air: melee damage −25%, mining speed −25%. Below 25%: both −50%, no sprinting, and 30% slower horizontal movement in water | `apoli:multiple` → `apoli:prevent_sprinting` + 2× `apoli:modify_damage_dealt` + 2× `apoli:modify_break_speed` + `apoli:modify_velocity` |
| Stiff | `stiff.json` | Overinflated vinyl complains and won't bend. Past 125% air you creak while moving (custom sounds, one creak every 2 seconds), louder and every 1.25 seconds past 200%. Past **150%** crouching does nothing: Apoli can't cancel the crouch itself, so its effects are undone instead (Pehkui `hitbox_height` ×1.2 and `eye_height` ×1.275 keep you at standing height, a ×3.33 speed modifier cancels the sneak slowdown) and sneaking no longer cancels slow fall, skips the landing bounce or triggers the crouch squish. Not undone: the crouched arm/leg pose, not walking off edges, and the hidden name tag | `apoli:multiple` → 3× `apoli:action_over_time` + `apoli:conditioned_attribute` + `apoli:action_on_callback` |
| Bappy Paws | `paws.json` | Big round paws with next to useless digits. Items in `#pooltoy:fiddly` (bow, crossbow, fishing rod, spyglass, shield, trident, goat horn) can't be used. Swords and axes deal −35% damage. An empty paw deals normal fist damage but shoves the target away: a strong bap at 50–100% air, a bigger one when overinflated, none below 50%. Past 150% air no held item can be used at all (eating, drinking, throwing; placing blocks still works). **Reach shrinks as you swell**: Pehkui `pehkui:reach` (block and entity reach) drops 5% per 20% air past 110%, to 50% at 290% and above; it is set alongside the size in `deflate.json` | `apoli:multiple` → 2× `apoli:prevent_item_use` + 3× `apoli:modify_damage_dealt` (with `bientity_action` `apoli:add_velocity`) |
| Big Feet | `feet.json` | Boots can't be worn. Landing from a fall of 3+ blocks with at least 50% air shoves every entity within 2.5 blocks away | `apoli:multiple` → `apoli:restrict_armor` + `apoli:action_on_land` (`apoli:area_of_effect`) |
| Squishy | `squishy.json` | Squash-and-stretch (Pehkui `model_height`/`model_width`/`eye_height`, hitbox unchanged) when landing or hit; squishes down and wider while crouching. Each squish plays `entity.fox.ambient` (hit squeak comes from Squeaky). Landings under 2 blocks get a small, quieter squish; 2+ blocks get the full squash and bounce you back up (not while sneaking). Needs **Pehkui** | `apoli:multiple` → `apoli:action_on_land`, `apoli:action_when_damage_taken`, `apoli:action_over_time` (`rising_action`/`falling_action` on `apoli:sneaking`), `apoli:delay` + `apoli:if_else` sequencing |
| Squeaky | `squeaky.json` | Fox squeak (`entity.fox.ambient`) when hurt (on top of the normal hurt sound). Needs at least 25% air: a flat pooltoy can't squeak | `apoli:action_when_damage_taken` + `apoli:play_sound` |
| Bouncy | `bouncy.json` | No fall damage at 50% air or more, half fall damage at 25–49%, normal fall damage below 25% | `apoli:multiple` → 2× `apoli:modify_damage_taken` |
| Buoyant | `buoyant.json` | At 50% air or more you can't go underwater: forced back up whenever water is above chest height or over your head. At 25–49% you only float weakly; below 25% you sink and swim like anyone else (so letting air out is how a pooltoy dives). +50% horizontal speed in water from 25% air | `apoli:multiple` → 3× `apoli:modify_velocity` (`min_total` on Y: a floor on upward movement) |
| Floaty Jump | `floaty_jump.json` | +25% jump velocity from 50% to 150% air, −30% below 25%, about −50% at 5% or less, −50% past 200%; slow fall with at least 25% air (sneak to fall normally) | `apoli:multiple` → 4× `apoli:modify_jump` + `apoli:modify_falling` |
| Air Reserve | `air_reserve.json` | Breath runs out half as fast underwater while you have any air pressure left | `apoli:action_over_time` + `apoli:gain_air` |
| Puncturable | `weakness_sharp.json` | +50% damage from arrows, tridents, sword/axe hits, thorns, cactus, berry bushes, bee stings, dripstone; +100% while overinflated (taut skin); no extra damage below 25% air (nothing left to pop) | `apoli:multiple` → 2× `apoli:modify_damage_taken` |
| Meltable | `weakness_fire.json` | Double damage from fire, lava, magma blocks, fireballs. Burns also melt holes (see Leaky) | `apoli:modify_damage_taken` |
| Lightweight | `weakness_knockback.json` | Knockback resistance is removed, and with at least 25% air each hit adds extra knockback | `apoli:multiple` → `apoli:attribute` + `apoli:modify_damage_taken` |

The "sharp" damage sources are listed in `data/pooltoy/tags/damage_type/sharp.json`, and the patch items (slime ball, honeycomb, leather, rabbit hide, phantom membrane) in `data/pooltoy/tags/items/patches.json`, and the items big paws can't use in `data/pooltoy/tags/items/fiddly.json`. Edit those files to add or remove entries.

### How the air works

| Air | State | What changes |
|---|---|---|
| 201–300% | Stuck | Huge (up to 1.5× tall, 2.2× wide) and 40–80% slower, jump halved. You can't reach your valve and the air no longer settles: only another player (sneak + right-click), a puncture or dying brings you back down |
| 101–200% | Overinflated | Bigger and taut: 2% slower per pump, double sharp damage, and a piercing hit bursts you (+3 holes, −40% air). Slowly settles back to 100%, and your valve still works |
| 50–100% | Inflated | Everything works: bounce, no fall damage, can't sink, high jump |
| 25–49% | Soft | Smaller and 30% slower. No bounce or jump boost, half fall damage, floats only weakly, hits and mining 25% weaker |
| 0–24% | Flat | Small enough for 1-block gaps, 50% slower (70% at 5% or less). At 5% or less you can't pump yourself back up: another player has to (right-click with an empty hand). Sinks, weak jump, no sprinting, no slow fall, full fall damage, hits and mining halved, no squeak and no extra knockback, but no extra sharp damage either |

The pump and valve use Origins' **primary** and **secondary ability keys** (Options → Controls → Origins; the primary key is G by default, the secondary key is unbound until you set it).

## Sounds

The mod carries its own sound events in `assets/pooltoy/sounds.json`: `pooltoy:creak`, `pooltoy:pump` and `pooltoy:valve` (mono Ogg Vorbis files in `assets/pooltoy/sounds/`). They are in the jar and in the resource pack zip; with only the data pack installed those sounds are silent. Powers play them with the `playsound` command (through `apoli:execute_command`) rather than `apoli:play_sound`, because `apoli:play_sound` only accepts registered sound events and a mod without code can't register any: a power that names an unregistered sound fails to load.

## Install (Windows)

### CurseForge app

1. **Create Custom Profile** → Minecraft **1.20.1** → pick **Forge**, **NeoForge** or **Fabric**.
2. In the profile, use **Add Content** to install **Origins** (the Forge version, or Fabric Origins plus **Fabric API**) and **Pehkui**. Pehkui is optional, but the Inflated, Deflating and Squishy powers need it. Without it the air gauge still drives speed, jumping, floating and damage; you just don't change size.
3. Click **⋯ → Open Folder**, open the `mods` folder, and drop `Pooltoy-<version>.jar` in.
4. Press **Play**.

### Vanilla launcher

1. Install the mod loader and Origins:
   - **Forge / NeoForge:** install Forge (or NeoForge) for 1.20.1, then put **Origins (Forge, 1.20.1)** and the mods it lists as required in `%APPDATA%\.minecraft\mods`.
   - **Fabric:** install Fabric Loader for 1.20.1, then put **Fabric API** and **Origins (Fabric, 1.20.1)** in `%APPDATA%\.minecraft\mods`.

   Origins already includes Apoli. Also add **Pehkui** for your loader on 1.20.1. It's optional, but Inflated, Deflating and Squishy need it.
2. Download `Pooltoy-<version>.jar` from the [Releases page](https://github.com/Jayty07/PooltoyOrigin/releases), or build it (see below), and drop it into the same `mods` folder.
3. Start the game and open any world. Pooltoy shows up in the origin selection screen. In a world where you've already picked an origin, run `/origin gui @s` (needs cheats/op).

**Servers:** put the jar in the server's `mods` folder too. Every player needs it, since it also carries the text.

**Upgrading from the zips:** remove `Pooltoy-datapack.zip` from your world's `datapacks` folder and `Pooltoy-resourcepack.zip` from `resourcepacks`. The jar replaces both.

### Uploading to CurseForge

Upload the jar as a **Mod** file and tick **1.20.1** plus the **Forge**, **NeoForge** and **Fabric** loaders. Under related projects, mark **Origins** as a required dependency and **Pehkui** as optional. On Fabric, Fabric API is also required.

### Without the mod (data pack + resource pack)

1. Copy `Pooltoy-datapack.zip` into `%APPDATA%\.minecraft\saves\<YourWorld>\datapacks\`.
2. Copy `Pooltoy-resourcepack.zip` into `%APPDATA%\.minecraft\resourcepacks\` and turn it on under **Options → Resource Packs**.

## Build it yourself

Requires [Python 3](https://www.python.org/downloads/). Open a terminal in this folder and run:

```
python tools/validate.py
python tools/build.py
```

`validate.py` checks that every JSON file is valid, that every Apoli type ID is in the verified 1.20.1 list, that the origin's powers exist, and that every name/description has a translation. `build.py` writes the mod jar and both zips to `dist/`. The mod metadata lives in `mod/`: `fabric.mod.json` for Fabric, and `META-INF/mods.toml` for Forge/NeoForge, using the `lowcodefml` loader for mods that contain no code.

## Notes on Apoli 1.20.1

These were checked against [apace100/apoli `2.9.2+mc.1.20.1`](https://github.com/apace100/apoli/tree/2.9.2+mc.1.20.1) and [EdwinMindcraft/origins-architectury](https://github.com/EdwinMindcraft/origins-architectury):

- **`apoli:swimming` is not used.** On 1.20.1 it lets you swim through the *air* while sprinting. It does not make you float.
- **Swim speed uses `apoli:modify_velocity` rather than an attribute.** Fabric Apoli 1.20.1 registers `apoli:modify_swim_speed` but never applies it. The swim-speed attribute is named `additionalentityattributes:generic.water_speed` on Fabric and `additionalentityattributes:water_speed` on Forge, so neither name works on both loaders. `modify_velocity` does work on both.
- **Forge:** every power, condition and action ID used here also exists in [EdwinMindcraft/apoli `1.20.x/forge`](https://github.com/EdwinMindcraft/apoli/tree/1.20.x/forge), with the same field names.
- **Jump uses `apoli:modify_jump`, not an attribute.** Players don't have a jump-strength attribute until 1.20.5.
- **Knockback resistance can't go below 0**, so reducing the attribute alone doesn't add knockback. It's set to ×0 (which also cancels Netherite's resistance) and an extra push is added on each hit.
- **Air Reserve:** Apoli has no "water breathing" power type. Origins' Merling gills are handled in Origins' own Java code. Air Reserve refunds 1 air every 2 ticks while underwater instead.

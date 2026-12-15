# Client Xtended

## Features, installation, usage, and known issues.

Client Xtended is a [MetaHook](Chapter%20I%20-%20B.md) plugin for Counter-Strike 1.6. It raises engine limits, loads CS:Online (CSO) style assets, and lets AMX Mod X plugins control what players see.

> [!IMPORTANT]
>
> - Made **only** for the **build 8684** of the game. Other builds are not supported, and custom releases (like csldr) might not work.
> - **Windows only.**
> - **Not tested for online play**, so playing online with it is not recommended.
> - It is still a work in progress and not considered stable.

## Contents

- [Download](#download)
- [Requirements](#requirements)
- [Installation](#installation)
- [Features](#features)
- [Usage for Modders](#usage-for-modders)
- [Scripting with AMX Mod X](#scripting-with-amx-mod-x)
- [Console Commands and Settings](#console-commands-and-settings)
- [Known Issues and Limitations](#known-issues-and-limitations)

## Download

Download from [GameBanana](https://gamebanana.com/mods/660356).

## Requirements

- [Counter-Strike 1.6, **build 8684**](Chapter%20I%20-%20A.md).
- [MetaHookSv](Chapter%20I%20-%20B.md).
- [AMX Mod X](Chapter%20I%20-%20C.md).
- A **modified** `Renderer.dll`, for some visual features (see the warning below).

> [!WARNING]
> Client Xtended calls functions that the official MetaHookSv `Renderer.dll` does not have. Using the two together is expected to crash the game. Use my modified Renderer made for Client Xtended. It's included in the zip/rar from GB.

Features that need the modified Renderer: viewmodel sprites, viewmodel muzzleflashes, extra viewmodels, texture sprites and CSO reflections.

## Installation

### $\color{GreenYellow}{Client\ Plugin}$

0. Strongly recommended to make backups.
1. Extract all the folders from `ClientXtended <date>.rar` into `cstrike`.
2. Open `cstrike\metahook\configs\plugins.lst` with any text editor.
3. Write `ClientXtended.dll` at the **bottom** of the list, then save it.
4. Open `cstrike\delta.lst` with any text editor.
5. Find **every** `modelindex`, `viewmodel` and `weaponmodel` entry, change the value `10` to `16`, then save it. Leave entries that already show `16`.

```
DEFINE_DELTA( modelindex, DT_INTEGER, 10, 1.0 ),    // before
DEFINE_DELTA( modelindex, DT_INTEGER, 16, 1.0 ),    // after
```

7. Add `-heapsize 4194304` to your game's launch options. This gives the game more memory for large amounts of resources.
8. Start the game and type _`mh_pluginlist`_ in the console. Client Xtended should be listed.

> [!NOTE]
> **Only if you replace the default player models:** untick **Enable HD models if available** (Options > Video) and set `mp_consistency 0` on the server. See [Replacing the default player models](#replacing-the-default-player-models).

### $\color{GreenYellow}{AMX\ Mod\ X\ Module}$

1. Copy `ClientXtended_amxx.dll` into `cstrike\addons\amxmodx\modules`.
2. Copy `clientxtended.inc` into `cstrike\addons\amxmodx\scripting\include` folder or your working folder.
3. Open `cstrike\addons\amxmodx\configs\modules.ini` and add `clientxtended` on a new line.
4. Start a map and type _`amxx modules`_ in the console to check that the module is running.

## Features

### $\color{ProcessBlue}{Higher\ Engine\ Limits}$

| Limit                 | Stock  | Client Xtended |
| --------------------- | ------ | -------------- |
| Model precache        | 512    | 2048           |
| Sound precache        | 512    | 4095           |
| Generic precache      | 512    | 1024           |
| Textures              | 4800   | 16384          |
| Known models          | 1024   | 4096           |
| Known sounds          | 1024   | 8192           |
| Visible entities      | 512    | 2048           |
| Resource list         | 1280   | 5120           |
| Resource catalog size | 64 KiB | 128 KiB        |
| Model attachments     | 4      | 16             |

If the main method for raising the precache limits cannot be applied, an older fallback system takes over.

### $\color{ProcessBlue}{Asset\ Support}$

- CSO **SPR3** sprites.
- CSO **version 2026** models.
- External **`.seq`** animation packs, including CSO "wide" animations.

### $\color{ProcessBlue}{Animation}$

- Play a chosen animation on a player model or on your own viewmodel.
- Swap player animation extensions. The swap follows aim, shoot, reload and crouch states.
- Leg movement repair for animations from `.seq` packs.
- Extra viewmodels: up to 16 layers drawn over your weapon, each with its own animation.
- Model scaling through `pev_scale` / `var_scale`.

### $\color{ProcessBlue}{Visual\ Effects}$

- Sprites that follow viewmodel attachments. Several can be shown at once.
- Correct sprite position on mirrored melee viewmodels.
- Muzzleflashes on attachments beyond the first four.
- CSO style `#I...` muzzleflash events on viewmodels and player models.
- Stretched sprite beams between two points.
- Animated sprites on model textures.
- CSO environment reflections.
- Backface culling fix.
- CSO style "breathing" glow (just like on Gungnir weapon).

### $\color{ProcessBlue}{Free\ Camera}$

A third-person camera that orbits the player, with mouse wheel zoom and wall collision. Movement follows the camera direction. It is switched on and off by the server.

## Usage for Modders

### $\color{GreenYellow}{Animation\ Packs}$

Place the packs next to the model, with the model's name followed by a number, starting at `1`:

```
models/player/foo/foo.mdl
models/player/foo/foo1.seq
models/player/foo/foo2.seq
```

Loading stops at the first missing number.

### $\color{GreenYellow}{Muzzleflash\ Events}$

Attachments are counted from `0`. Attachment `n` uses event number `5001 + 10 * n`.

| Attachment | 0    | 1    | 2    | 3    | 4    | 5    | ... | 15   |
| ---------- | ---- | ---- | ---- | ---- | ---- | ---- | --- | ---- |
| Event      | 5001 | 5011 | 5021 | 5031 | 5041 | 5051 | ... | 5151 |

```
{ event 5041 0 "21" }
```

**CSO style events** draw `sprites/muzzleflash<I>.spr`:

```
{ event 5001 0 "#I77 S0.06 P30 T0.1 A1 L0 X0" }
```

| Letter | Meaning                                                          | Default                     |
| ------ | ---------------------------------------------------------------- | --------------------------- |
| `I`    | Sprite number (required)                                         | none                        |
| `S`    | Scale                                                            | 0.2                         |
| `P`    | Animation frames per second                                      | 20                          |
| `T`    | Duration in seconds                                              | 0.01                        |
| `A`    | `1` = animate                                                    | 0                           |
| `L`    | `1` = loop                                                       | 0                           |
| `X`    | Attachment to follow                                             | taken from the event number |
| `D`    | Non-zero = alpha blended, for player model effects such as smoke | 0                           |

### $\color{GreenYellow}{Texture\ Sprites}$

Create a `.json` file with the same name as the model, in the same folder. For `v_example.mdl`, create `v_example.json`:

```json
{
  "bindSpr": [
    {
      "texIndex": 0,
      "sprName": "sprites/example_glow.spr",
      "sprFPS": 30
    }
  ]
}
```

`texIndex` is the texture's position in the model's texture list, starting at `0`.

To tie the sprite frames to animations, add a `sequence` list to the entry:

```json
"sequence": [
  {
    "index": 0,
    "isSyncFrame": true,
    "startFrame": 0,
    "endFrame": 10,
    "frameRate": 1.0
  }
]
```

### $\color{GreenYellow}{CSO\ Reflections}$

A texture named like `$20@004_example.bmp` uses reflection number `4`. The plugin reads:

- `shader/@004.txt` for the reflection and brightness settings
- `shader/env.txt` for the cubemap name
- `gfx/env/<name>ft.tga`, `bk`, `lf`, `rt`, `up` and `dn` for the six cubemap faces

## Scripting with AMX Mod X

Include `clientxtended` in your plugin. The effects only appear for players who have Client Xtended installed.

This example toggles the free camera when a player says `/cam`:

```pawn
#include <amxmodx>
#include <clientxtended>

new bool:g_bFreeCam[33]

public plugin_init()
{
    register_plugin("CX Free Camera Demo", "1.0", "demo")
    register_clcmd("say /cam", "CmdCam")
}

public client_putinserver(id)
{
    g_bFreeCam[id] = false
}

public CmdCam(id)
{
    g_bFreeCam[id] = !g_bFreeCam[id]
    CX_SetFreeCam(id, g_bFreeCam[id])
    return PLUGIN_HANDLED
}
```

\*Not the actual working code. You have to use `CX_SetFreeCam` at the existing third-person cam plugin.

### $\color{GreenYellow}{Natives}$

| Native                                            | Purpose                                           |
| ------------------------------------------------- | ------------------------------------------------- |
| `CX_ViewmodelSprite`                              | Show a sprite on a viewmodel attachment           |
| `CX_ViewmodelSprite_Kill`                         | Remove that sprite                                |
| `CX_SetPlayerSeq` / `CX_ClearPlayerSeq`           | Override a player model's animation               |
| `CX_SetAnimExt` / `CX_ClearAnimExt`               | Swap a player's animation extension               |
| `CX_SetViewSeq` / `CX_ClearViewSeq`               | Override your own viewmodel's animation           |
| `CX_AddExtraViewModel` / `CX_ClearExtraViewModel` | Add or remove extra viewmodel layers              |
| `CX_SetFreeCam`                                   | Turn the free camera on or off                    |
| `CX_BeamSprite` / `CX_BeamSprite_Kill`            | Draw or remove a stretched sprite beam            |
| `CX_GetPrecacheCount` / `CX_PrecacheCountReset`   | Count precached resources (include `cx_precache`) |

Each native's parameters are described in the include file.

### $\color{GreenYellow}{Extended\ Player\ Sequence\ Animations}$

There are two ways to change how a player model animates:

|                                          | `PlayerSeq`                | `AnimExt`                                    |
| ---------------------------------------- | -------------------------- | -------------------------------------------- |
| What it does                             | Plays one named animation  | Swaps the weapon animations the server picks |
| Follows aiming, shooting, reload, crouch | No                         | Yes                                          |
| Typical use                              | Emotes and special attacks | Custom weapons                               |
| Active per player                        | 1                          | Up to 4, one per base weapon                 |

If both are active on a player, `PlayerSeq` is shown. `AnimExt` takes over again when it ends.

#### Rules for both

- **Visual only.** The server's animation does not change, and neither do the hitboxes.
- **Animation names** are looked up in the player model that the target is using, including its `.seq` packs. They are case sensitive. A model viewer such as HLAM lists them.
- **`target`** is the player being animated (1 to 32). **`viewer`** is who sees it: `0` for everyone, or one player's index.
- **Players who join later** do not receive earlier calls. Send them again, with the newcomer as `viewer`.
- **Nothing is cleared automatically.** A looping animation stays through death and map changes until your plugin clears or replaces it.
- Not recommended to use on existing player sequences in the `<player>.mdl` file

### General Extended Sequences List

I don't have permission to share my modified Half-Life Asset Manager that can view the contents of `.seq` files. So, I will list all of them here. The list comes from the packs of 159 player models that have all 13 packs. **Pack** is the number in `<model>N.seq`. Placeholder entries are left out.

**Set** shows which models have the animation:

- **All**: every model, apart from the exceptions listed below.
- **A**: 96 models, such as `19s1marinegirl`, `alice2` and `alin`.
- **B**: 63 models, including the standard ones such as `arctic`, `gsg9` and `urban`.

<details>
<summary>Set A: all 96 models</summary>

```text
19s1marinegirl        buffclass23s4tr       choijiyoon
19s1pirategirl        buffclass23s5tr       choijiyoon2
alice2                buffclass24s1ct       criss
alin                  buffclass24s2ct       gunsmith
blair                 buffclass24s2tr       heroine
boxxergirl            buffclass24s3ct       idolgirl
buffclass19s1ct       buffclass24s3tr       jennifer
buffclass19s2tr       buffclass24s4ct       jennifer2
buffclass19s3ct       buffclass24s4tr       jinct
buffclass19s3tr       buffclass25s1ct       jintr
buffclass19s4tr       buffclass25s1tr       jpngirl01
buffclass20s2tr       buffclass25s2tr       lisa
buffclass20s3ct       buffclass25s3ct       ma_alice
buffclass20s4ct       buffclass25s3tr       marinegirl
buffclass20s4tr       buffclass25s4ct       mila
buffclass21s1ct       buffclass25s4tr       natasha
buffclass21s2ct       buffclass25s5ct       natasha2
buffclass21s2tr       buffclass26s1tr       nojinct
buffclass21s3tr       buffclass26s2ct       nojintr
buffclass21s4tr       buffclass26s3ct       pirategirl
buffclass22s1ct       buffclass26s4tr       pirategirl2
buffclass22s1tr       buffclassa            police
buffclass22s2ct       buffclassb            ritsuka
buffclass22s3tr       buffclassblair        sccjy
buffclass22s4ct       buffclasschoijiyoon   scyuri
buffclass22s4tr       buffclasshunter       soi
buffclass23s1ct       buffclasslycan        thief
buffclass23s1tr       buffclasspass26s3ct   vngirl
buffclass23s2ct       buffclassphoenix      y19s3alin
buffclass23s2tr       buffclasspirategirl   y19s4ritsuka
buffclass23s3tr       buffclassyuri         yuri
buffclass23s4ct       chngirl01             yuri2
```

</details>

<details>
<summary>Set B: all 63 models</summary>

```text
707                   eta                   sas
allstarbrct           fernando              scjra
allstarbrtr           gerrard               scvip
arctic                gign                  sdefence
buffclass19s1tr       gsg9                  sozo
buffclass19s2ct       guerilla              spade
buffclass19s4ct       henry                 spetsnaz
buffclass20s2ct       hero                  terror
buffclass20s3tr       hunter                twctclass
buffclass21s1tr       ira                   twtrclass
buffclass21s3ct       jra                   urban
buffclass21s4ct       lasthero              victor
buffclass22s2tr       leet                  vip
buffclass22s3ct       magui                 vnman
buffclass23s3ct       marineboy             y19s2black
buffclass24s1tr       mercenaryct           y19s2gerrard
buffclass25s2ct       mercenarytr           y19s3dominique
buffclassfernando     militia               y19s4henry
buffclasspass26s2tr   pirateboy             y20s1leechang
davidblack            rb                    y20s1yeongsin
dominique             saf                   zim
```

</details>

`ma_aliceblue` and `ma_alicered` have no packs of their own. The plugin lends them the packs of `ma_alice`, so they are in set A too.

**Weapon animations**

The full name is `ref_<state>_<name>` when standing and `crouch_<state>_<name>` when crouching. For example, `ref_aim_katana`. With `AnimExt`, use the name, as in `katana@knife`. It reaches `aim`, `shoot` and `reload`, and numbered states through `+2` or `+3`. Play any other state with `PlayerSeq`.

| Name               | Pack | Standing (`ref_`)                                                                                                       | Crouching (`crouch_`)                                               | Set |
| ------------------ | ---- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | --- |
| `at4`              | 1    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | All |
| `katana`           | 1    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `skullaxe`         | 1    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `soccer`           | 1    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | B   |
| `dragontail`       | 2    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `slingshot`        | 2    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | All |
| `mountgun`         | 4    | `aim`, `shoot`                                                                                                          | -                                                                   | All |
| `sfmg`             | 4    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | All |
| `tomahawk`         | 4    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `katanad`          | 5    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `nataknife`        | 5    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `violingun`        | 5    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | All |
| `chainsaw`         | 6    | `aim`, `shoot`, `shoot2`, `reload`                                                                                      | `aim`, `shoot`, `shoot2`, `reload`                                  | All |
| `dragonsword`      | 6    | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `m249ep`           | 6    | `aim`, `shoot`, `shoot2`, `reload`                                                                                      | `aim`, `shoot`, `shoot2`, `reload`                                  | All |
| `m16a1ep`          | 7    | `aim`, `shoot`, `shoot2`, `reload`                                                                                      | `aim`, `shoot`, `shoot2`, `reload`                                  | All |
| `skull8`           | 7    | `aim`, `shoot`, `shoot2`, `reload`                                                                                      | `aim`, `shoot`, `shoot2`, `reload`                                  | All |
| `rpg7`             | 8    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | All |
| `sfsword`          | 8    | `aim`, `aim2`, `shoot`, `shoot2`                                                                                        | `aim`, `aim2`, `shoot`, `shoot2`                                    | All |
| `dualpistols`      | 9    | `shoot3`                                                                                                                | `shoot3`                                                            | A   |
| `dualpistols_1`    | 9    | `shoot3`                                                                                                                | `shoot3`                                                            | B   |
| `gt`               | 9    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | A   |
| `gtEmpty`          | 9    | `aim`                                                                                                                   | `aim`                                                               | A   |
| `guilotine`        | 9    | `aim`, `shoot`, `reload`                                                                                                | `aim`, `shoot`, `reload`                                            | B   |
| `guilotineEmpty`   | 9    | `aim`                                                                                                                   | `aim`                                                               | B   |
| `stormgiant`       | 9    | `shoot`, `shoot2`                                                                                                       | `shoot`, `shoot2`                                                   | All |
| `bloodhunter`      | 10   | `aim`, `shoot`, `shoot2`, `reload`                                                                                      | `aim`, `shoot`, `shoot2`, `reload`                                  | All |
| `bunkerbuster`     | 10   | `aim`                                                                                                                   | `aim`                                                               | All |
| `pesticidesprayer` | 10   | `aim`, `shoot`, `slash`                                                                                                 | `aim`, `shoot`, `slash`                                             | All |
| `gungnir_b`        | 11   | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |
| `holysword`        | 11   | `parying`                                                                                                               | `parying`                                                           | All |
| `laserfist`        | 11   | `shoot`                                                                                                                 | `shoot`                                                             | All |
| `zhebox`           | 12   | `aim`, `aim_hurt`, `flinch`, `flinch_hurt`, `repair`, `repair_self`                                                     | `aim`, `aim_hurt`, `flinch`, `flinch_hurt`, `repair`, `repair_self` | All |
| `zhehand`          | 12   | `aim`, `aim_hurt`, `flinch`, `flinch_hurt`, `repair`, `repair_self`, `fatal`, `fatal_walk`, `fatal_help`, `fatal_death` | `aim`, `aim_hurt`, `flinch`, `flinch_hurt`, `repair`, `repair_self` | All |
| `pianogun`         | 13   | `aim`, `shoot`                                                                                                          | `aim`, `shoot`                                                      | All |

**Other animations** (`PlayerSeq` only)

These are full names.

| Animations                                                                                                                                                                                                 | Pack | Set |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | --- |
| `soccer_crouch_idle`, `soccer_crouch_idle_upper`, `soccer_crouchrun`, `soccer_crouchrun_upper`, `soccer_idle1`, `soccer_idle1_upper`, `soccer_run`, `soccer_run_upper`, `soccer_walk`, `soccer_walk_upper` | 1    | B   |
| `emotion01` to `emotion10`                                                                                                                                                                                 | 3    | All |
| `zombiekick`                                                                                                                                                                                               | 8    | All |
| `emotion11`                                                                                                                                                                                                | 9    | All |
| `crouchgunkata`, `crouchgunkata_end`                                                                                                                                                                       | 11   | A   |
| `gunkata`, `gunkata_end`                                                                                                                                                                                   | 11   | All |
| `crouch_gunkata`, `crouch_gunkata_end`                                                                                                                                                                     | 11   | B   |
| `roll`                                                                                                                                                                                                     | 13   | All |

**Exceptions**

- `emotion04` is duplicated on `buffclass26s1tr` (a typo, one should be `05`), the two have different animations.
- `emotion06` is missing from `buffclass20s2tr`, `buffclass21s1ct`, `buffclass21s2ct`.
- `roll` is missing from `y20s1leechang`.
- `buffclass24s4ct` (set A) also has the `soccer` animations.

#### PlayerSeq

```pawn
CX_SetPlayerSeq(target, viewer, const seq_label[], bool:bLoop)
CX_ClearPlayerSeq(target, viewer)
```

- With `bLoop` set to `false`, the animation plays once at its own frame rate, then the player returns to normal. Its timer starts when the player is first drawn.
- With `bLoop` set to `true`, it repeats until cleared.
- Repeating the same call while it is still active does nothing. To restart it, clear it first, then set it again.
- It does not follow crouching, so choose a `ref_` or `crouch_` animation yourself.
- Each player has only one. The newest call wins, even if it comes from another plugin.
- `CX_ClearPlayerSeq` returns `0`, and does nothing, if another plugin set the current animation.
- A return value of `1` only means the request was sent. If the model has no animation with that name, nothing plays, and `clientxtended_debug.log` records it.

This example plays the knife attack animation, which the standard player models have, when a player says `/slash`:

```pawn
#include <amxmodx>
#include <fakemeta>
#include <clientxtended>

public plugin_init()
{
    register_plugin("CX PlayerSeq Demo", "1.0", "demo")
    register_clcmd("say /slash", "CmdSlash")
    register_event("DeathMsg", "Event_Death", "a")
}

public client_putinserver(id)
{
    CX_ClearPlayerSeq(id, 0) // nothing left over in this player slot
}

public CmdSlash(id)
{
    if (!is_user_alive(id))
        return PLUGIN_HANDLED

    new bool:bDuck = (pev(id, pev_flags) & FL_DUCKING) ? true : false

    CX_ClearPlayerSeq(id, 0) // lets a second /slash restart the animation
    CX_SetPlayerSeq(id, 0, bDuck ? "crouch_shoot_knife" : "ref_shoot_knife", false)
    return PLUGIN_HANDLED
}

public Event_Death()
{
    CX_ClearPlayerSeq(read_data(2), 0)
}
```

#### AnimExt

```pawn
CX_SetAnimExt(target, viewer, const animext[])
CX_ClearAnimExt(target, viewer)
```

The server names weapon animations `ref_<state>_<base>` and `crouch_<state>_<base>`, for example `ref_aim_m249`, `crouch_shoot_m249` or `ref_reload_m249`. While an `AnimExt` is active, the client plays the same animation with your name in place of the base weapon's.

| `animext`      | What happens                                                             |
| -------------- | ------------------------------------------------------------------------ |
| `"at4@m249"`   | Only `m249` animations are swapped: `ref_aim_m249` becomes `ref_aim_at4` |
| `"at4"`        | Animations of **every** weapon are swapped                               |
| `"at4+2@m249"` | `+2` is added to the state: `ref_aim_m249` becomes `ref_aim2_at4`        |

- Use the `name@base` form. It cannot affect other weapons, so you do not need to clear it when the player switches weapons. Without `@base`, clear it when the weapon is put away.
- If the model has no matching animation, it uses the one without the `+` part, then the `aim` animation. If those are missing too, the server's animation plays.
- Other animations, such as idling, swimming and dying, are never swapped.
- Swapped animations are stretched to the base weapon's timing, so a reload lasts as long as the base weapon's reload.
- A new call for the same base weapon replaces the old one. A fifth base weapon pushes out the oldest.
- `CX_ClearAnimExt` removes **everything your plugin set** on that player, for all base weapons. Other plugins' swaps stay.
- Always clear with `viewer` set to `0`. The module forgets a swap after the first clear, so clearing one viewer at a time only reaches the first.

For standard/built-in sequences in the `.mdl` file, I recommend to use this code block instead of using `m_szAnimextension`:

```pawn
// iSide: 0 = left pistol ("shoot"), 1 = right pistol ("shoot2")
stock Play_ShootAnim(id, iSide)
{
	new const szSuffix[][] = { "", "_1", "_2" }
	new szAnim[48]
	new bool:bDuck = (get_entvar(id, var_flags) & FL_DUCKING) ? true : false

	for (new i = 0; i < sizeof(szSuffix); i++)
	{
		formatex(szAnim, charsmax(szAnim), "%s_%s_dualpistols%s", bDuck ? "crouch" : "ref", iSide ? "shoot2" : "shoot", szSuffix[i])
		if (UTIL_PlayerAnimation(id, szAnim))
			break
	}

	// If the hand change still looks blended in-game, try (CS sets this for non-looping attack anims):
	set_entvar(id, var_effects, get_entvar(id, var_effects) | EF_NOINTERP)
}

stock bool:UTIL_PlayerAnimation(const iPlayer, const szAnim[])
{
	new iAnimDesired, Float:flFrameRate, Float:flGroundSpeed, bool:bLoops

	if ((iAnimDesired = lookup_sequence(iPlayer, szAnim, flFrameRate, bLoops, flGroundSpeed)) == -1)
		return false   // model has no such sequence: leave CS's own animation alone

	new Float:flGameTime = get_gametime()
	set_entvar(iPlayer, var_frame, 0.0)
	set_entvar(iPlayer, var_framerate, 1.0)
	set_entvar(iPlayer, var_animtime, flGameTime)
	set_entvar(iPlayer, var_sequence, iAnimDesired)

	set_member(iPlayer, m_fSequenceLoops, _:bLoops)
	set_member(iPlayer, m_fSequenceFinished, 0)
	set_member(iPlayer, m_flFrameRate, flFrameRate)
	set_member(iPlayer, m_flGroundSpeed, flGroundSpeed)
	set_member(iPlayer, m_flLastEventCheck, flGameTime)
	return true
}
```

-> Modify to your needs.

This example gives a player katana animations on the knife when they say `/katana`. The player model needs the `katana` animations, which come from CSO animation packs.

```pawn
#include <amxmodx>
#include <fakemeta>
#include <hamsandwich>
#include <clientxtended>

#define KATANA_EXT "katana@knife"
#define m_pPlayer  41

new bool:g_bKatana[33]

public plugin_init()
{
    register_plugin("CX AnimExt Demo", "1.0", "demo")
    register_clcmd("say /katana", "CmdKatana")
    RegisterHam(Ham_Item_Deploy, "weapon_knife", "fw_KnifeDeploy_Post", 1)
}

public client_putinserver(id)
{
    g_bKatana[id] = false

    // Remove a swap left over from an earlier map. Clearing only works on what was set, so set it first.
    CX_SetAnimExt(id, 0, KATANA_EXT)
    CX_ClearAnimExt(id, 0)

    if (is_user_bot(id))
        return

    // Tell the newcomer about the katanas already in play.
    for (new i = 1; i <= get_maxplayers(); i++)
    {
        if (g_bKatana[i] && is_user_connected(i))
            CX_SetAnimExt(i, id, KATANA_EXT)
    }
}

public CmdKatana(id)
{
    g_bKatana[id] = !g_bKatana[id]

    if (g_bKatana[id])
        CX_SetAnimExt(id, 0, KATANA_EXT)
    else
        CX_ClearAnimExt(id, 0)

    return PLUGIN_HANDLED
}

public fw_KnifeDeploy_Post(weapon)
{
    new id = get_pdata_cbase(weapon, m_pPlayer, 4)

    if (is_user_connected(id) && g_bKatana[id])
        CX_SetAnimExt(id, 0, KATANA_EXT) // in case another plugin replaced the knife swap
}
```

## Console Commands and Settings

| Command            | Shows                               |
| ------------------ | ----------------------------------- |
| `cx_limits_info`   | Information about the raised limits |
| `cx_limits_models` | Information about loaded models     |
| `cx_res128_info`   | Resource catalog status             |

| Setting                     | Default | Purpose                                                 |
| --------------------------- | ------- | ------------------------------------------------------- |
| `cx_studio_scale_max`       | 32      | Largest allowed model scale                             |
| `r_gi_env_add_default`      | 0.7     | Default reflection brightness                           |
| `cl_camfree_mindist`        | 50      | Closest camera distance                                 |
| `cl_camfree_maxdist`        | 400     | Farthest camera distance                                |
| `cl_camfree_zoomstep`       | 20      | Distance per mouse wheel step                           |
| `cl_camfree_sensitivity`    | 1.0     | Camera mouse sensitivity                                |
| `cl_camfree_smooth`         | 30      | Camera smoothing (higher is snappier)                   |
| `cl_camfree_turnspeed`      | 1440    | Player turn speed in degrees per second (`0` = instant) |
| `cl_camfree_collide`        | 1       | Stop the camera passing through walls                   |
| `cl_camfree_margin`         | 8       | Space kept between camera and wall                      |
| `cl_camfree_collide_smooth` | 10      | How fast the camera moves back out after a wall         |

## Known Issues and Limitations

### $\color{GreenYellow}{General}$

- If the game crashes, try opening it again a few times.
- The official MetaHookSv `Renderer.dll` is not compatible (see [Requirements](#requirements)).
- Linux is not supported.

### $\color{GreenYellow}{Models\ and\ Animation}$

- Engine beams, particles and lights can only use the first four attachments.
- Version 2026 models lose some quality: each vertex follows only one bone, textures are reduced to 256 colors and at most 512x512, and texture coordinates are rounded.
- Very long CSO "wide" animations may lose some frames or very small movements.

#### Replacing the default player models

> [!WARNING]
> **Turn off HD models.** With **Enable HD models if available** ticked (Options > Video), the game loads the default characters from `cstrike_hd\models\player\`, not from `cstrike\models\player\`. The HD models don't have the CSO animations (for example `m134`) and name the dual pistol animations differently, so characters can show the wrong animation or the `dummy` pose.

After you replace a default model (`arctic`, `gign`, `terror` and so on) with another one, you may see these console messages:

| Message | Cause | What to do |
| :--- | :--- | :--- |
| `VerifyIntegrityForPhysicObjectConfig: "models/player/<name>/<name>.mdl" failed the crc32-bonechunk integrity check` | BulletPhysics: `<name>_physics.txt` next to the model was made for a different model. | Redo the physics file for the new model, or rename the old one. |
| `Server is enforcing file consistency for models/player/<name>/<name>.mdl` | The game checks that default player models have not been replaced. | Set `mp_consistency 0`: add the line to `cstrike\listenserver.cfg` (game started from the menu) or `cstrike\server.cfg` (dedicated server), then restart the server. |

### $\color{GreenYellow}{Visual\ Effects}$

- Entities using the same model share one animated texture sprite.
- The `isloop` option for texture sprites is not supported. Angled or grouped sprite frames are not supported either.
- Double-sided drawing does not cover models with separate texture files (`T.mdl`).
- CSO reflections do not reproduce the lighting-dependent variant.
- Beams have no timeout. A removal message lost on a poor connection is not resent.
- At most 8 beams can be shown at once, using at most 16 different sprites per map.

### $\color{GreenYellow}{Free\ Camera}$

- Other plugins that read the view before Client Xtended does may still see the normal first-person view.

## Reporting Problems

Check `clientxtended_debug.log` in your game folder. It records errors from Client Xtended, so include it when you report a problem.

:globe_with_meridians: [Telegram Channel](https://t.me/dxcave)\
:speech_balloon: [Telegram Chat Group](https://t.me/dxcave_chat)

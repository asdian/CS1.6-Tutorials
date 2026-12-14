# MetaUI

## Features, installation, usage, and known issues.

MetaUI is a [MetaHook](Chapter%20I%20-%20B.md) plugin for Counter-Strike 1.6. It replaces parts of the game's interface with a CS:Online (CSO) style one, adds dynamic hand textures, and lets AMX Mod X plugins control what players see.

> [!IMPORTANT]
>
> - Developed and tested on **build 8684** of the game.
> - **Windows only.**
> - It is still in **beta**. Please report any bugs you find.

## Contents

- [Download](#download)
- [Requirements](#requirements)
- [Installation](#installation)
- [Features](#features)
- [Usage for Modders](#usage-for-modders)
- [Scripting with AMX Mod X](#scripting-with-amx-mod-x)
- [Console Commands and Settings](#console-commands-and-settings)
- [Known Issues and Limitations](#known-issues-and-limitations)
- [Reporting Problems](#reporting-problems)

## Download

Download from [GameBanana](https://gamebanana.com/mods/669466).

## Requirements

- [Counter-Strike 1.6, **build 8684**](Chapter%20I%20-%20A.md).
- [MetaHookSv](Chapter%20I%20-%20B.md), including its `Renderer.dll` and `VGUI2Extension.dll` plugins.
- [AMX Mod X](Chapter%20I%20-%20C.md).

MetaUI also works together with [Client Xtended](ClientXtended.md). If you use both, follow Client Xtended's notes about its modified `Renderer.dll`.

## Installation

### $\color{GreenYellow}{Client\ Plugin}$

0. Strongly recommended to make backups.
1. Extract the `cstrike` and `valve` folders from the download into your game folder.
2. Copy `MetaUI.dll` into `cstrike\metahook\plugins`.
3. Open `cstrike\metahook\configs\plugins.lst` with any text editor.
4. Write `MetaUI.dll` at the **top** of the list, then save it.
5. If you use your own `cstrike\sprites\hud.txt`, change the number on its first line to a larger one (e.g. `512`).
6. Start the game and type _`mh_pluginlist`_ in the console. MetaUI should be listed.

### $\color{GreenYellow}{AMX\ Mod\ X\ Module}$

1. Copy `metaui_amxx.dll` into `cstrike\addons\amxmodx\modules`.
2. Copy `metaui.inc` into `cstrike\addons\amxmodx\scripting\include` or your working folder.
3. Open `cstrike\addons\amxmodx\configs\modules.ini` and add `metaui` on a new line.
4. Start a map and type _`amxx modules`_ in the console to check that the module is running.

### $\color{GreenYellow}{Companion\ Plugin}$

`MetaUI_AddonPlugin` is recommended. It sends health, armor and ammo values above 255 to the HUD, and shows the bombsites on the radar. It needs [ReAPI](https://github.com/rehlds/reapi).

1. [Compile](https://forums.alliedmods.net/showthread.php?t=130511) `MetaUI_AddonPlugin.sma`.
2. Place `MetaUI_AddonPlugin.amxx` into `cstrike\addons\amxmodx\plugins`.
3. Write `MetaUI_AddonPlugin.amxx` into `cstrike\addons\amxmodx\configs\plugins.ini`.

## Features

### $\color{ProcessBlue}{HUD}$

- CSO style health, armor, ammo and money panels, with animated money changes.
- Weapon image for the current weapon, including [custom ones](#custom-weapon-hud).
- Character portrait that matches your player model.
- Flashlight, defuse kit, bomb and buy zone indicators.
- Damage direction and damage type indicators.
- Numbers above 255 (with the companion plugin).

### $\color{ProcessBlue}{Radar}$

A rendered overhead radar showing players, hostages, the bomb and bombsites, with your map location written under it. It can be resized, zoomed and set to rotate with your view.

### $\color{ProcessBlue}{Killfeed\ and\ Kill\ Effects}$

- Custom killfeed with headshots, assists and custom weapon icons.
- C4 kills can be added to the killfeed.
- CSO style kill banners (first blood, multi kills, headshot, revenge and more), triggered by a server plugin.

### $\color{ProcessBlue}{Crosshair\ and\ Scope}$

- Custom crosshair with five styles, which spreads as you move and shoot.
- Custom sniper scope overlay.
- Charge gauge for the HaloGunEX weapon, driven by the server.

### $\color{ProcessBlue}{Class\ Selection}$

A CSO style class picker with a portrait, description and stat bars for each class. It appears when a server plugin sends MetaUI a class list.

### $\color{ProcessBlue}{Dynamic\ Hand\ Textures}$

The hand texture of your current player model is applied to every supported v_model. See [the guide](#dynamic-hand-texture).

### $\color{ProcessBlue}{External\ Model\ Textures}$

Models other than v_models can load their textures from separate image files. See [the guide](#external-model-textures).

## Usage for Modders

### $\color{GreenYellow}{Dynamic\ Hand\ Texture}$

<a id="dynamic-hand-texture"></a>

#### 1. Determine the hand texture

CSO uses external texture files for their hand textures using targa files (`.tga`), in 512x512 dimension and 8-bit indexed color range. They use a slightly different hand texture system between males and females. For females, they're divided into 2 parts:

- `<handtexture_name>_femalelong.tga`
- `<handtexture_name>_femaleshort.tga`

For males, they're divided into 3 parts:

- `<handtexture_name>_malelong.tga`
- `<handtexture_name>_maleshort.tga`
- `<handtexture_name>_maleorg.tga`

MetaUI is mimicking that system into regular CS1.6.

Put the files in `cstrike\gfx\tattoo`. `<handtexture_name>` is the name of the player model, so the model `gign` uses `gign_maleorg.tga`.

If a model has no file of its own, these generic ones are used instead: `MaleOrg.tga`, `MaleLong.tga`, `MaleShort.tga`, `FeMaleShort.tga` and `FeMaleLong.tga`.

#### 2. Set the character's sex

Open `cstrike\addons\amxmodx\configs\ccx_classlist_cfg.ini` and add a section named after the player model. `sex = 1` shows the male hands and `sex = 2` shows the female hands.

```ini
[gign]
sex = 1
```

#### 3. Prepare the v_model files

Next, you need to prepare your custom v_models. Minimum requirements for your custom v_models are described below.

> [!NOTE]
> If you're using the raw files from CSO you should be good, no need to follow this section.

1. Make sure your custom v_model has a `bodygroup` entry under the `hands` studio name, and contains two hand model bodies, one male and one female. If it doesn't, modify the model first. (This guide is not about how to modify a v_model.)

![Hand bodygroup example.](https://github.com/asdian/CS1.6-Tutorials/blob/main/Pics/MetaUI/bodygroup.png)

2. Determine the hand types as you need. Please note that you have to be consistent with the hand types. If the male uses `malelong`, then the female must use `femalelong` as well. For `maleorg` it's optional, but for female counterparts use `femaleshort` (I might be wrong, if so please let me know).

3. Bind the texture files using one of these specific names:

| Texture name in the v_model            | Hand type     |
| -------------------------------------- | ------------- |
| `#256256hand.bmp`                      | `maleorg`     |
| `#256252hand.bmp`                      | `maleorg`     |
| `#512512cso_highq_hand__long_512.bmp`  | `malelong`    |
| `#512512cso_girl_hand.bmp`             | `femaleshort` |
| `#508506cso_girl_hand.bmp`             | `femaleshort` |
| `#512512cso_girl_hand_long.bmp`        | `femalelong`  |

4. Set the texture dimension inside the v_model to (4x1).

![Hand texture binding example.](https://github.com/asdian/CS1.6-Tutorials/blob/main/Pics/MetaUI/hand_texture.png)

5. That should be it. The hand texture should be applied dynamically to your v_model when you're using it.

> [!TIP]
> If you want a quick test, replace all the original v_models in `models/` directory with my [custom v_models pack](https://www.mediafire.com/file/xoelvdek62pdewc/new_vmodels.rar/file) to see how it works. If replacing models doesn't work for some reason, create and use an AMX Mod X plugin or use external files method as described in [Resource Replacer](https://github.com/hzqst/MetaHookSv/blob/main/docs/ResourceReplacer.md) (we're mandatory to use MetaHookSv anyways).

### $\color{GreenYellow}{Custom\ Weapon\ HUD}$

<a id="custom-weapon-hud"></a>

You can set a custom weapon HUD image for each weapon, similar to CSO.

![Weapon HUD image demo.](https://github.com/asdian/CS1.6-Tutorials/blob/main/Pics/MetaUI/weapon_HUD.png)

1. Make sure you have complete AMX Mod X installed.
2. Call [`metaui_set_custom_weapon`](#natives) inside your weapon's deploy hook:

```pawn
public Ham_CWeapon_Deploy_Post(iWpn)
{
	if (is_nullent(iWpn) || !Had_Weapon(iWpn, WEAPON_CODE))
		return;

	static id; id = get_member(iWpn, m_pPlayer);

	set_entvar(id, var_viewmodel, V_CHAINMG);
	set_entvar(id, var_weaponmodel, P_CHAINMG);

	Stock_SendWeaponAnim(id, iWpn, 1);

	// Register the custom weapon override on the client.
	metaui_set_custom_weapon(id, CSW_CHAINMG, "chainmg", g_config_clip, g_config_bpammo)

	//.. other codes
}
```

3. Create `sprites\weapon_<txt_name>.txt`. If you're using `chainmg` as the `txt_name`, the file is `weapon_chainmg.txt`:

```txt
5
weapon		640	640hud241	0	90	170	45
weapon_s	640	640hud241	0	135	170	45
ammo		640	640hud7		72	72	24	24
ammo2		640	640hud224	49	231	24	24
kill		640	640hud241	172	16	48	16
```

| Entry      | What it is used for                                             |
| ---------- | --------------------------------------------------------------- |
| `weapon`   | The weapon's selection image                                    |
| `weapon_s` | The weapon image on the HUD (required)                          |
| `ammo`     | The ammo icon (required)                                        |
| `ammo2`    | Icon for a second ammo counter, set with `metaui_set_ammo2`     |
| `zoom`     | Scope overlay. Adding it makes MetaUI treat the gun as a sniper |
| `kill`     | The killfeed icon                                               |

4. Make sure the listed `.spr` files exist. In this case: `640hud241.spr`, `640hud7.spr` and `640hud224.spr`.

5. The killfeed icon is registered automatically from the `kill` entry. You don't need to add it to `sprites\hud.txt`.

### $\color{GreenYellow}{External\ Model\ Textures}$

<a id="external-model-textures"></a>

In a p_, w_ or player model, give a small placeholder texture a name that starts with `#` followed by the size the model was made for, such as `#256256beamgun.bmp` (256x256). Then put the real image in `cstrike\models\texture` under the same name.

- Supported formats: `.bmp`, `.tga`, `.png`, `.jpg` and `.jpeg`.
- The image can be any size.
- You may replace the `#` in the file name with `_`, for example `_256256beamgun.png`.
- v_models are not affected.

### $\color{GreenYellow}{Character\ Portraits}$

The HUD portrait is loaded from `resource\hud\portrait\hud_<modelname>.tga`.

### $\color{GreenYellow}{Class\ Menu\ Files}$

`<key>` is the class key you pass to `metaui_classmenu_add`.

| File                                                   | Content                                   |
| ------------------------------------------------------ | ----------------------------------------- |
| `gfx\vgui\<key>.tga`                                   | Class portrait                            |
| `gfx\vgui\t_random.tga`, `ct_random.tga`               | Auto-select portraits                     |
| `resource\ccx_classstats.ini`                          | Stat bars                                 |
| `resource\ccx_classdesc_english.txt`                   | Descriptions, token `CCX_Desc_<key>`      |
| `resource\UI\CSO_ClassMenu.res`                        | Menu layout                               |

Stat bars go from 0 to 30:

```ini
[sas]
Health=21
Attack=21
Mobility=21
Armor=21
Ammo=21
```

The description file must be saved as **UTF-16 LE with BOM**.

In the menu, press `1` to `9` to pick a class, `0` for auto-select, and `-` or `=` to change pages.

## Scripting with AMX Mod X

Include `metaui` in your plugin. The effects only appear for players who have MetaUI installed.

This example hides the crosshair when a player says `/nocrosshair`:

```pawn
#include <amxmodx>
#include <metaui>

new bool:g_bHidden[33]

public plugin_init()
{
    register_plugin("MetaUI Crosshair Demo", "1.0", "demo")
    register_clcmd("say /nocrosshair", "CmdCrosshair")
}

public client_putinserver(id)
{
    g_bHidden[id] = false
}

public CmdCrosshair(id)
{
    g_bHidden[id] = !g_bHidden[id]
    metaui_set_crosshair(id, g_bHidden[id])
    return PLUGIN_HANDLED
}
```

### $\color{GreenYellow}{Natives}$

<a id="natives"></a>

| Native                                                        | Purpose                                          |
| ------------------------------------------------------------- | ------------------------------------------------ |
| `metaui_send_extstats`                                        | Send health, armor and ammo values above 255     |
| `metaui_set_custom_weapon`                                    | Use a custom HUD for the player's weapon         |
| `metaui_set_ammo2`                                            | Update the second ammo counter                   |
| `metaui_set_crosshair`                                        | Hide or show the crosshair and scope             |
| `metaui_set_bombsitepos`                                      | Place a bombsite on the radar                    |
| `metaui_classmenu_clear` / `_add` / `_send`                   | Build and send the class list                    |
| `metaui_send_killfx`                                          | Show a kill banner                               |
| `metaui_send_assist`                                          | Add an assist to a killfeed entry                |
| `metaui_send_deathmsg`                                        | Add a kill the game did not report (C4)          |
| `metaui_send_haloaim`                                         | Control the HaloGunEX charge gauge               |
| `metaui_is_active`                                            | Check a player slot (see the limitations below)  |
| `metaui_get_msgid`                                            | Get the ID of the `MetaUI` message               |

Each native's parameters are described in the include file.

### $\color{GreenYellow}{Class\ Menu}$

Send the list once per map, from `plugin_cfg`. Teams are `1` for Terrorist and `2` for CT.

```pawn
public plugin_cfg()
{
    metaui_classmenu_clear()
    metaui_classmenu_add("sas", "SAS", 2)
    metaui_classmenu_add("arctic", "Arctic Avengers", 1)
    metaui_classmenu_send()
}
```

When a player picks a class, their game sends the server command `ccx_pickclass <key|auto> <team>`. Your plugin has to register that command, **join the player to the team**, and apply the class. The menu does not send `jointeam` itself.

If no class list is sent, players see the normal CS 1.6 menus.

## Console Commands and Settings

### $\color{GreenYellow}{Radar}$

| Setting               | Default | Meaning                                           |
| --------------------- | ------- | ------------------------------------------------- |
| `cl_radar_draw`       | 1       | Show the radar                                    |
| `cl_radar_size`       | 200     | Size in pixels, 100 to 400                        |
| `cl_radar_zoom`       | 10.0    | Zoom level, 0.1 to 100                            |
| `cl_radar_rotate`     | 1       | Rotate with your view                             |
| `cl_radar_alpha`      | 255     | Opacity, 0 to 255                                 |
| `cl_radar_brightness` | 1.0     | Brightness, 0.1 to 10                             |
| `cl_radar_location`   | 1       | Show the location name                            |
| `cl_radar_location_y` | 10      | Gap between the radar and the location name       |

### $\color{GreenYellow}{Crosshair}$

| Setting                    | Meaning                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| `cl_crosshair_type`        | `0` cross, `1` cross and dot, `2` circle and dot, `3` all, `4` dot. Added by MetaUI         |
| `cl_crosshair_color`       | Color as `"R G B"`                                                                          |
| `cl_crosshair_size`        | `auto`, `small`, `medium` or `large`                                                        |
| `cl_crosshair_translucent` | Additive drawing                                                                            |
| `cl_dynamiccrosshair`      | Spread while moving and shooting                                                            |

### $\color{GreenYellow}{Server\ Commands}$

| Command          | Meaning                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| `MetaUI_swapsite` | Admin command from the companion plugin. Swaps bombsites A and B on maps where they are detected the wrong way |

The swapped maps are saved in `addons\amxmodx\configs\MetaUI_bombsites.ini`.

## Known Issues and Limitations

- The server cannot tell who has MetaUI installed. `metaui_is_active` returns true for every connected player slot.
- The game's own crosshair is turned off (`cl_crosshair 0`) and replaced by MetaUI's.
- The radar needs `Renderer.dll`.
- Dynamic hand textures only work with the texture names listed in [the guide](#dynamic-hand-texture).
- Kill banners are only shown to the killer while alive, not to spectators.
- Custom weapon HUDs are cleared on every map change, so register them each time the weapon is deployed.
- The class menu holds up to 512 classes. Keys are limited to 31 characters and names to 63.

## Reporting Problems

Report bugs on [GameBanana](https://gamebanana.com/mods/669466) or the [Telegram chat group](https://t.me/dxcave_chat). Please include:

- what you did and what happened,
- your game build,
- your `metahook\configs\plugins.lst`,
- the `metahook.log` file from your game folder.

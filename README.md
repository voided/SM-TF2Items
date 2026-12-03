# TF2Items

TF2Items is a SourceMod extension for Team Fortress 2 that lets plugins change
items as the game gives them to players. Use it to modify a weapon's attributes,
quality or level, replace an item with another definition, or generate custom
items on your server.

This repository preserves [the original TF2Items history](https://github.com/asherkin/TF2Items).

## Installation

TF2Items supports 32-bit and 64-bit TF2 dedicated servers on Linux and Windows
with SourceMod 1.12 or 1.13 and Metamod:Source 1.12.

1. Download the archive matching your server's operating system and SourceMod
   version from [Releases](https://github.com/voided/SM-TF2Items/releases).
2. Extract it into your server's `tf/` directory so its `addons/` directory
   merges with the existing SourceMod installation. Keep the included
   `addons/sourcemod/gamedata/tf2.items.txt` with the extension.
3. Restart the server or load a plugin requiring TF2Items. Use `sm exts list`
   in the server console to verify that TF2Items loaded.

Each archive contains both server architectures, the autoload marker, gamedata,
the SourcePawn include, and the optional TF2Items Manager plugin.

## Using TF2Items in a plugin

Add `#include <tf2items>` to your SourcePawn plugin. The include is installed
in `addons/sourcemod/scripting/include/`.

The recommended way to modify items is through `TF2Items_OnGiveNamedItem`,
which runs before the item is given to the player.

| Return value | Effect |
| --- | --- |
| `Plugin_Continue` | Leave the item unchanged. |
| `Plugin_Changed` | Apply the item override supplied through the handle parameter. |
| `Plugin_Handled` | Prevent the item from being given to the player. |

Create an override with `TF2Items_CreateItem` and specify which properties you
want to change using the `OVERRIDE_*` flags. Properties not selected by those
flags retain their original values.

This example sets the level of items with definition index 13 to 50 without
changing the other item properties. It creates an override inside the callback
and keeps track of the last handle it created so it can be freed later.

```sourcepawn
#include <sourcemod>
#include <tf2items>

Handle g_LastOverride;

public Action TF2Items_OnGiveNamedItem(int client, char[] classname,
                                      int itemDefIndex, Handle &item)
{
    // Release our previous override, even if we skip this item.
    delete g_LastOverride;

    if (itemDefIndex != 13 || item != null)
        return Plugin_Continue;

    g_LastOverride = TF2Items_CreateItem(OVERRIDE_ITEM_LEVEL);
    TF2Items_SetLevel(g_LastOverride, 50);
    item = g_LastOverride;
    return Plugin_Changed;
}

public void OnPluginEnd()
{
    delete g_LastOverride;
}
```

- To change attributes, use `OVERRIDE_ATTRIBUTES`,
  `TF2Items_SetNumAttributes`, and `TF2Items_SetAttribute`. Use
  `PRESERVE_ATTRIBUTES` if the original attributes should also be retained.
- TF2Items reads the override handle after the forward returns and does not
  close it for you. Do not delete a newly created override before returning
  `Plugin_Changed`. The example deletes its previous handle on the next call
  (`delete` also sets it to `null`) and releases the last one on plugin unload.
  Leave handles supplied by other plugins alone.
- Use `TF2Items_OnGiveNamedItem_Post` to observe the generated item entity.
- For advanced use, `TF2Items_GiveNamedItem` can generate an item directly.
  Provide a valid classname, item definition, quality, level, and attributes.

[SourcePawn API reference (`tf2items.inc`)](pawn/tf2items.inc)

## TF2Items Manager (optional)

The bundled [TF2Items Manager](pawn/tf2items_manager.sp) allows server operators
to configure item overrides without writing a custom plugin.

1. Copy the included `addons/sourcemod/configs/tf2items.weapons.example.txt`
   to `addons/sourcemod/configs/tf2items.weapons.txt` and customize the rules.
2. Move `tf2items_manager.smx` from `addons/sourcemod/plugins/optional/` to
   `addons/sourcemod/plugins/`.
3. Reload the plugin or restart the server.

The [example configuration](tf2items.weapons.example.txt) demonstrates overrides
for specific item definitions, Steam IDs, and administrator access.

## Building from source

AMBuild 2.2 or newer is the supported build system. Use Clang 18 or newer on
Linux (Clang 22 in CI) and MSVC on Windows. Check out SourceMod and Metamod:Source
with their submodules, and the `tf2` branch of AlliedModders' HL2SDK.

With those dependencies checked out next to this repository, build on Linux:

```sh
mkdir build
cd build
spcomp -i ../pawn -i ../../sourcemod/plugins/include ../pawn/tf2items_manager.sp \
  -o tf2items_manager.smx
CC=clang CXX=clang++ python3 ../configure.py \
  --sm-path ../../sourcemod \
  --mms-path ../../mmsource \
  --hl2sdk-path ../../hl2sdk-tf2 \
  --manager-plugin tf2items_manager.smx \
  --target x86_64 \
  --enable-optimize
ambuild
```

Use the SourcePawn compiler matching the target SourceMod version, and
`--target x86` for a 32-bit build. The installation tree is written to
`build/package/addons`. The [CI workflow](.github/workflows/ci.yml) shows the
complete build and packaging process for both operating systems.
The output package defaults to the legacy filename; pass
`--package-suffix 2.tf2` to override only the packaged name for local testing.
The SDK and engine definitions remain TF2 in either case.

AMBuild compiles SourceMod's upstream SDK implementation. Linux builds hide
C++ runtime exports; run `python3 buildbot/verify_linux_symbols.py build/package`
to perform the same symbol check used by CI.

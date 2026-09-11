# NBT Editor (26.1.x / 26.2 fork)

This wiki documents this fork of [NBT Editor](https://github.com/mega12345mega/NBT-Editor) for Minecraft **26.1.x / 26.2** (Fabric). It keeps the original mod's feature set and adds several extras:

* **Villager trade editor** in the factory
* **Head database** with standalone `/headdb` (alias `/hdb`) commands
* Fixes for newer Minecraft versions

# List of Every Feature

Refer to this page: [List of Every Feature](List-of-Every-Feature)

# Updating the Client Chest

Refer to this page: [Updating the Client Chest](Updating-the-Client-Chest)

# NBT Editor Addon Setup

1. Setup a new Fabric mod ([https://fabricmc.net/wiki/tutorial:setup](https://fabricmc.net/wiki/tutorial:setup)) if you don't already have one
2. Put the dev version of the NBT Editor mod into the `mods` folder (found on the [GitHub releases](https://github.com/xjjakm/NBT-Editor26.1.x/releases) page)
3. Add the mod to the build path
4. Create a class that implements `NBTEditorAddon`
5. Add the entrypoint `nbteditor` to your `fabric.mod.json`, pointing to your `NBTEditorAddon` implementation
6. Use `onInit` to register your new features using the methods in `NBTEditorAPI`
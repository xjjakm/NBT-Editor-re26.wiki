# NBT Editor (26.2 & 26.3 fork)

This wiki documents this fork of [NBT Editor](https://github.com/mega12345mega/NBT-Editor) for Minecraft **26.2** and **26.3** (Fabric). It keeps the original mod's feature set and adds several extras:

* **Villager trade editor** in the factory
* **Head database** with standalone `/headdb` (alias `/hdb`) commands
* **Entity attributes editor** — edit entity Health, AI, Invulnerable, Motion, and more
* **Spawn egg attributes** — configure spawn eggs with the same attribute toggles
* Fixes for newer Minecraft versions

# 26.3 Notes

Minecraft 26.3 replaced the legacy NBT system with **DataComponents**. This mod reads and writes NBT through the official `ItemStack.CODEC` + `RegistryOps` pipeline, so it works correctly in both single-player and multi-player (unlike earlier reflection-based approaches that crashed on servers). Item NBT in the editor is represented as `{ id, count, components }` structure.

# List of Every Feature

Refer to this page: [List of Every Feature](List-of-Every-Feature)

# Updating the Client Chest

Refer to this page: [Updating the Client Chest](Updating-the-Client-Chest)

# NBT Editor Addon Setup

1. Setup a new Fabric mod ([https://fabricmc.net/wiki/tutorial:setup](https://fabricmc.net/wiki/tutorial:setup)) if you don't already have one
2. Put the dev version of the NBT Editor mod into the `mods` folder (found on the [GitHub releases](https://github.com/xjjakm/NBT-Editor26.2/releases) page)
3. Add the mod to the build path
4. Create a class that implements `NBTEditorAddon`
5. Add the entrypoint `nbteditor` to your `fabric.mod.json`, pointing to your `NBTEditorAddon` implementation
6. Use `onInit` to register your new features using the methods in `NBTEditorAPI`
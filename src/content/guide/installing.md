---
title: "Installing TBATEC"
nav_title: "Installing"
description: "What TBATEC needs, what it works with, and how to set it up on a client or a server."
order: 1
---

TBATEC is a mod for **Minecraft 1.21.1** on **NeoForge**. It must be installed on both the server and every player's game.

## What you need

| Mod | Version | |
| --- | --- | --- |
| [NeoForge](https://neoforged.net/) | 21.1.209 or newer | Required |
| [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib) | 4.9.3 or newer | Required: the models and animations of beasts, people and armour |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | 9.2.0 or newer | Required: rings, necklaces, bracelets, gauntlets, cloaks and charms are worn in Curios slots |
| [AttributeFix](https://www.curseforge.com/minecraft/mc-mods/attributefix) | 21.1.1 or newer | Required: the strongest bodies and weapons go past the game's attribute caps. It needs [Bookshelf](https://www.curseforge.com/minecraft/mc-mods/bookshelf) and [Prickle](https://www.curseforge.com/minecraft/mc-mods/prickle) |
| [Patchouli](https://www.curseforge.com/minecraft/mc-mods/patchouli) | any | Optional: the in-game guidebook, The Mage's Codex |
| [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) | 19 or newer | Optional: recipes and beast information |
| [Jade](https://www.curseforge.com/minecraft/mc-mods/jade) | 15 or newer | Optional: what you look at |

## Setting it up

1. Install NeoForge for Minecraft 1.21.1 (a launcher such as CurseForge or Prism does this for you).
2. Put TBATEC and the required mods above into the `mods` folder.
3. Start the game and make a **new world**. TBATEC adds its own lands (the kingdoms of Dicathen, the Beast Glades, the realm of Epheotus, the continent of Alacrya and the Relictombs); worlds made without it have none of them.
4. When you join, the heritage menu opens. [Your First Day](/first_steps/first_day) takes it from there.

> [!NOTE]
> A world first made with an older TBATEC keeps working: a town that is already begun keeps its old plan, and new land is made with the new version. The two public levels of the Relictombs are rebuilt the next time somebody comes near; what players had left in chests there is kept.

> [!WARNING]
> **Epheotus is the exception.** It was laid out anew, so its old land is removed once, at the first start with 1.31.0, with everything built or stored there, and no backup is made. Copy the world first if something there matters to you.

## Servers

The same mods go on the server. Every setting is in the `config` folder and is described in [Server Settings](/first_steps/settings); the admin commands are in [Commands](/first_steps/commands).

## Other mods

- **Epic Fight** or **Better Combat**: that mod animates and lands your blows; TBATEC's own attack animations stand down.
- **World mods** (Terralith, Biomes O' Plenty, Regions Unexplored and others built on TerraBlender or Biolith): the kingdoms of Dicathen are laid over their land. Datapacks can give any biome to a kingdom with the tags `tbatec:territory/elenoir`, `sapin`, `darv` and `beast_glades`, or keep it out with `left_alone`.
- **Shader packs**: TBATEC works with them. The mod's own sky and haze (`effects.worldMood`) rest while one is in use. Campfire smoke only rises within 32 blocks of you (`effects.campfireSmokeReach` in the client settings), which keeps big towns smooth.

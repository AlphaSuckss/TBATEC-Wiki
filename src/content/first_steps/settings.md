---
title: "Server Settings"
description: "Most of the mod's numbers live in the server config tbatec-mana-progression.toml."
order: "5"
icon: "/img/item/minecraft/comparator.png"
---
<!-- Generated from the in-game Codex by the TBATEC tools; edit the Codex, not this file. -->

Most of the mod's numbers live in the server config <span class="thing">tbatec-mana-progression.toml</span>. Some worth knowing:

**origins**: every race's core chance, element odds, gift odds and Random odds, and the list of wraith players<br>**breakthroughTrials**: the advancements each breakthrough needs

**world**: how much each beast core refines; the core needed to enter Epheotus (Black: anyone); the rebirth crystal's cooldown; Elshire's mist; where the kingdoms' borders and the Beast Glades lie<br>**environment**: whether spells change the world: fire starting fires, glass shattering, strong spells breaking the ground (spellsBreakTerrain), and that they keep to mobGriefing (followMobGriefing)<br>**environment.destructionNeverGoesOut, destructionOnPlayers, destructionWearsBearer**: whether Destruction burns to the end; how it burns a player: to the death, to half a heart, or until they are far enough away; whether it eats its own bearer's armour<br>**world.settlementPopulation, settlementCrowd**: how many people the cities hold (1.5: half again what was built), and the crowd near one spot past which no extra people are called (70)<br>**world.townsfolkRound, townsfolkWalkers**: whether townsfolk keep hours, and how many set out in a second<br>**spellCaps, spellScales, refinement, mastery, combat**: the numbers behind every spell, and how far its settings go

## Other Files

Other systems have files of their own:

**tbatec-relictombs.toml**: ascents (party size, building in zones, depth gates), aether, godrunes between players (godrunePvp), the flying blades, flight without the crown, one with Regis<br>**tbatec-bestowal.toml, tbatec-alacrya.toml**: offerings and odds, the share of runes of your own class (ownClassShare), battle groups<br>**tbatec-exoforms.toml**: whether an exoform may fly, and where not<br>**tbatec-trueform.toml, tbatec-wills.toml, tbatec-rebirth.toml**: true forms, beast wills, the rebirth<br>**tbatec-social.toml, tbatec-academy.toml, tbatec-story.toml, tbatec-events.toml**: standing and guards, Xyrus Academy, Kezess's offer, the world's events<br>**tbatec-wagons.toml**: whether traders' wagons travel the roads, and how often<br>**tbatec-alacrya-army.toml**: patrols, riders and scouts in Alacrya's wilds, corrupted beasts, the war camps<br>**tbatec-sovereigns.toml, tbatec-legacy.toml**: when beaten rulers return, the Victoriad, the Wraiths' hunts and night squads

## Client Settings

Most of these stand in the game: the Character screen, **Options**. The rest are in each player's own <span class="thing">tbatec-client.toml</span>.

**effects**: particle density and limits, screen shake, full-screen effects, light pools, the look of the spells (spellLook), the air of the lands and how loud it is (worldMood, worldMoodSound), bodies eaten by Destruction (eatenBodies), townsfolk each their own (mixedTownsfolk).

**hud**: style, how solid it is, boss bars. **music**: on or off, and how loud.

**combat**: your attack animations by weapon (playerAnimations), your own hand following each cut as you see it through your eyes (firstPersonSwings), the ribbon a blade leaves (weaponTrails).

**camera**: in third person the view stands back until a true form, a mount or a wagon fits in it (standBack), and your own big companion grows see-through where it stands in the way (clearView). The view leans in while you gather a spell (viewLean).

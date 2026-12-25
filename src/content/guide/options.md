---
title: "Options, Screen and Sound"
nav_title: "Options, Screen and Sound"
description: "What each player can switch and set for themselves: the HUD, the look of the spells, comfort, music, and the client settings file."
order: 5
---

Everything here is yours alone: it changes what you see and hear, never the game for others. No operator rights are needed.

## The Options page

Open the Character screen (<kbd>I</kbd>) and press **Options**. Point at a row to read what it does.

**On the screen**: the style of the HUD, how solid it is, and where its parts stand.

**Sight and sound**

| Row | What it does |
| --- | --- |
| Screen shake | The camera's kick from heavy impacts |
| View leans in | The view narrows a little while you gather a spell |
| Full-screen effects | Distortion, frost, heat haze, the bending of the view at gates |
| Transition effects | The wash, the sway and the gate sickness when you cross a gate or a portal |
| Destruction eats bodies | Whoever burns in its flame is seen coming apart |
| Music, Music volume | The mod's own music |

**Fighting**

| Row | What it does |
| --- | --- |
| Attack animations | Your own animations by weapon |
| First-person swings | Your hand follows the cut your body makes |
| Swing assist | A swing that reaches a creature lands, even a little beside the crosshair |
| Weapon trails | The ribbon a blade leaves |

With Epic Fight or Better Combat installed the first three stand down: that mod animates and lands your blows.

## Mana and spells on the screen

Four styles: **second hotbar** (the usual one), **core and rail**, **bare** and **classic**. Pick one here or with `/tbatec hud hotbar|core|bare|classic`. The **HUD** button on the Character screen moves and sizes the parts. [The HUD](/first_steps/hud) tells what each shows.

## The look of the spells

`/tbatec look cinematic` is the look of 1.31.0, `/tbatec look current` the one before it. A spell does the same in both.

If your machine labours, turn the game's **Particles** down to Decreased or Minimal: dust and sparks thin out, the spells stay whole.

## Music

The mod plays 27 pieces of its own, by where you are and what you fight, with long silences between. A boss fight has one piece that grows with it. It never plays over the game's own music.

Its switch and slider stand on the Options page and in the game's **Music & Sounds**.

| Command | What it does |
| --- | --- |
| `/tbatec music` | Says what plays |
| `/tbatec music next` | Ends the silence, or the piece |

## Tips

Short tips come up in chat when they matter, once per character.

| Command | What it does |
| --- | --- |
| `/tbatectips off` | Stops them |
| `/tbatectips on` | Brings them back |
| `/tbatectips reset` | Says them all again |

## The client settings file

The rest stands in `config/tbatec-client.toml`.

| Setting | Usual | What it does |
| --- | --- | --- |
| `effects.particleDensity` | 1.0 | How many particles: 0 to 2 |
| `effects.adaptiveDensity` | true | Fewer of them while the frame rate is under 40 |
| `effects.postEffectStrength` | 1.0 | How strong the full-screen effects are: 0 to 1.5 |
| `effects.shockwaveWarp` | 0.3 | How much a shockwave bends the view: 0 to 1 |
| `effects.lightPools` | true | Soft light under glowing spells and beasts |
| `effects.spellLook` | CINEMATIC | As `/tbatec look`: CINEMATIC or CURRENT |
| `effects.bookUnleash` | true | Destruction's Unleash as the books tell it; off, it has a burst |
| `effects.worldMood` | true | The air of the lands; it rests while a shader pack is in use |
| `effects.worldMoodSound` | 0.5 | How loud the lands are, under the Ambient volume |
| `effects.mixedTownsfolk` | true | Townsfolk each with a look of their own |
| `effects.fastPeople` | true | People drawn the fast way, with the same picture |
| `effects.campfireSmokeReach` | 32 | Blocks within which campfires smoke |
| `effects.eatenBodies` | true | Bodies eaten by Destruction, as on the Options page |
| `effects.viewLean` | true | The view leans in while you gather a spell |
| `camera.standBack` | true | Third person stands back until all of a true form, a ridden beast or a wagon is in the picture |
| `camera.clearView` | true | Your own big companion turns see-through when it is in the way (not with a shader pack) |
| `hud.bossBars` | true | Boss bars in the mod's style |
| `hud.signaturePips` | true | The small marks round the crosshair for mana you sense |
| `trueform.autoThirdPerson` | true | Taking a beast's true form swings the view behind you |

What a server owner can set is in [Server Settings](/first_steps/settings).

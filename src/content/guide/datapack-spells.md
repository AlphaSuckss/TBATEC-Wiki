---
title: "Datapack Spells"
nav_title: "Datapack Spells"
description: "Make your own spells with a datapack: every field, action, condition and number, with examples."
order: 3
---

Since 1.30.0 a datapack can add spells to TBATEC. A spell is one JSON file. Drop it into a datapack, `/reload`, and players can learn it, put it on their spell bar and cast it with the cast key like any other spell. Spells can be thrown, channelled, charged, toggled or passive. They can damage, heal, shield, summon, teleport, build, break, call lightning, run commands and functions, use any of the mod's own spell visuals, and cast the mod's built-in spells.

Everything below is checked when the pack loads. A typo or an unknown field stops that one spell from loading and says why: run `/tbatec packspell errors`.

An example datapack with 15 spells comes with the release (`TBATEC-example-spells.zip`). It covers every kind of cast, and copying one of its spells is the quickest way to start.

## Quick start

```
my_pack/
  pack.mcmeta                      {"pack": {"pack_format": 48, "description": "My spells"}}
  data/
    mypack/
      tbatec_spells/
        firebolt.json              -> the spell mypack:firebolt
        storms/thunder.json        -> the spell mypack:storms/thunder
      function/
        boom.mcfunction            (optional: functions your spells run)
```

The smallest spell that works:

```json
{
  "name": "Firebolt",
  "element": "fire",
  "cost": 15,
  "cooldown": 20,
  "effects": [
    {"type": "projectile", "speed": 1.5, "item": "minecraft:fire_charge", "trail": "minecraft:flame",
     "on_hit": [{"type": "damage", "amount": "4 + 2 * power", "element": "fire"}]}
  ]
}
```

Put the folder (or a zip of it) in the world's `datapacks` folder, run `/reload`, then try it with `/tbatec packspell scroll mypack:firebolt` (a scroll to learn it from) or `/tbatec packspell grant @s mypack:firebolt`.

How it works, in short:

- Running a spell means running its **actions**. Each action has a `type`.
- **Selectors** (`raycast`, `area`, `projectile`, `chain`...) find things and run their child actions on each one.
- **Effects** (`damage`, `heal`, `effect`, `teleport`...) act on the current **target** entity, or at the current **point**.
- Any **number** can be a plain number, an expression such as `"4 + 2 * power"`, or a `{"base": ...}` object.
- **Conditions** decide whether an action runs.

## The spell file

| Field | Default | What it is |
|---|---|---|
| `name` | the file name, in Title Case | Text, or a text component (`{"text": "...", "color": "gold"}`, `{"translate": "spell.mypack.firebolt"}`). |
| `description` | none | One text or a list of lines, shown on the Spell Scroll and by `/tbatec packspell info`. |
| `icon` | the built-in icon for its shape and element | An item id (`"minecraft:blaze_rod"`), or `{"item": ...}`, `{"preset": "meteor_fire"}` (any of the mod's spell icons, named `<shape>_<element or art>`) or `{"texture": "mypack:textures/gui/spells/firebolt.png"}` (a 16x16 image from a resource pack). |
| `element` | `none` | `fire`, `water`, `earth`, `wind` or `none`. Decides which mastery trains and grows the spell, and the default damage element. |
| `art` | none | A deviant or asuran art that tints the spell's visuals and spell-hits: `ice`, `lightning`, `gravity`, `metal`, `magma`, `plant`, `sound`, `emitter`, `diviner`, `aether`, `decay`, `force`, `phoenix`, `titan`, `hamadryad`, `leviathan`, `sylph`, `ark`. |
| `display_shape` | `bolt` | Which built-in spell shape the bar entry borrows when it has no icon of its own (any shape name, e.g. `meteor`, `wall`). |
| `color` | the element's colour | `"#RRGGBB"`: the spell's tint. |
| `power` | `1` | The spell's base power (a number or expression). It is then scaled (see `scaling`) and every number can read it as `power`. |
| `scaling` | all on | `{"core": true, "core_multipliers": [1, 1.5, 2, 2.75, 3.5, 4.5], "mastery": true, "gear": true}`. Power is multiplied by the core colour's entry (black to white), by element mastery (as for Workshop spells), and by staffs, foci and armour the caster wears. |
| `cast` | `"instant"` | How it is cast: see Kinds of cast. |
| `cost` | `10` mana | What it costs: see Cost, cooldown and charges. |
| `cooldown` | `20` | Ticks before it can be cast again (20 ticks = 1 second). Can be an expression. |
| `charges` | `1` | Casts it can hold. Each charge comes back `cooldown` ticks after it was used. |
| `requirements` | none | Who may learn and cast it: see Requirements. |
| `acquire` | from scrolls | How it is learnt: see Learning spells. |
| `passive` | none | Makes it a passive that triggers by itself: see Passive spells. |
| `pose` | `thrust` | The caster's arm gesture: `none`, `thrust`, `channel`, `push`, `slam`, `raise`. |
| `hidden` | `false` | Leaves it out of `/tbatec packspell list` (`list all` still shows it). |
| `effects` | none | The actions run when the spell goes off. |
| `on_start`, `on_tick`, `on_end` | none | Actions for charged, channelled and toggled spells. |
| `on_interrupt` | none | Actions run when a charge or channel is broken. |
| `on_fail` | none | Actions run when a cast is refused (not enough mana, a requirement not met...). Good for messages and sounds. |

A field whose name starts with `_` is a comment and is skipped (`"_note": "..."`), at any depth.

## Numbers and expressions

Any number field accepts any of these forms:

- **A plain number:** `6`
- **An expression:** `"4 + 2 * power"`, `"if(charge > 0.5, 12, 6)"`, `"max(2, target_max_health * 0.1)"`
- **An object:** `{"base": 4, "power": 2, "core": 1, "multiply": 1.5, "min": 2, "max": 30, "random": [0, 3]}`. This is the base, plus each listed variable times its factor, plus a random amount between the two numbers, then `multiply`, then `min` and `max`. `base` may itself be an expression.

**Operators:** `+ - * / % ^`, comparisons `< <= > >= == !=` (giving 1 or 0), `&&`, `||`, `!` and brackets. `^` binds tightest, so `0.75 ^ chain` is "0.75 to the power of chain". Dividing by zero gives 0, and a broken result is never infinite.

**Functions:** `min(a, b, ...)`, `max(a, b, ...)`, `clamp(x, lo, hi)`, `abs`, `floor`, `ceil`, `round`, `sqrt`, `pow(a, b)`, `sin`, `cos`, `tan`, `log`, `exp`, `sign`, `rand(lo, hi)`, `randint(lo, hi)`, `chance(p)` (1 with chance p, else 0), `if(test, then, else)`, `lerp(t, a, b)`. Also the constants `pi`, `e`, `true` and `false`.

**Variables:**

| Variable | Value |
|---|---|
| `power` | The spell's scaled power. |
| `charge` | 0-1: how far a charged spell was charged (1 for everything else). |
| `core`, `stage` | The caster's core colour (0 black ... 5 white) and stage (0 dark ... 7 integrated). |
| `mana`, `max_mana`, `mana_pct` | The caster's mana. |
| `mastery` | The caster's mastery of the spell's element (0-100). |
| `aether` | The caster's aether. |
| `health`, `max_health`, `health_pct`, `armor` | The caster's. |
| `target_health`, `target_max_health`, `target_health_pct`, `target_armor`, `target_y` | The current target's. |
| `level`, `xp`, `food` | The caster's experience level, experience points and food. |
| `distance` | From the caster to the current target (or point). |
| `targets`, `index` | How many things the current selector found, and which one this is (from 0). |
| `tick`, `count` | Inside `repeat`, a channel or a toggle: the pulse number (from 0) and how many there are. |
| `chain` | Inside `chain`: the jump number (0 is the first target). |
| `damage` | After `damage` (in its `then` and `on_kill`) the damage dealt. In passives, the blow's damage (or the fall distance, or the broken block's hardness). |
| `hits` | Living things this cast has struck so far. |
| `time`, `day` | The time of day (0-24000), and 1 by day. |
| `y`, `speed` | The caster's height and speed (blocks per second). |
| `sneaking`, `on_ground`, `in_water`, `burning` | 1 or 0, for the caster. |
| `light`, `difficulty`, `players` | The light level at the point, the difficulty (0-3) and players in the world. |
| `random` | A new random number from 0 to 1 each time it is read. |
| `var_<name>` | Your own variable, set with `set_var`. One cast shares its variables across all its actions. |

An unknown variable or function is a load error, so a typo never silently becomes 0.

## Kinds of cast

`"cast": "instant"` is shorthand for `"cast": {"type": "instant"}`. The full object:

| Field | Default | |
|---|---|---|
| `type` | `instant` | `instant`, `charge`, `channel` or `toggle`. |
| `time` | 20 | Charge: ticks to full charge. |
| `min_charge` | 0 | Charge: the least charge (0-1) at which casting again lets go early. |
| `release_early` | `true` | Charge: casting again lets go early. |
| `interval` | 10 | Ticks between pulses (channel and toggle), or between `on_tick` runs while charging. |
| `duration` | 100 | Channel: ticks it lasts. |
| `slow` | 0.5 (1 for instant) | The caster's speed while charging or channelling (1 = full speed, 0 = rooted). |
| `interrupt_on_damage` | `false` | Taking damage breaks the charge or channel and runs `on_interrupt`. |
| `cancel_on_move` | `false` | Moving more than about a block breaks it. |

- **instant**: `effects` runs once.
- **charge**: runs `on_start`, then `on_tick` every `interval` while `charge` climbs from 0 to 1. At full charge it releases by itself. Casting again lets go early (from `min_charge`). On release `effects` runs, and every number can read `charge`. If the charge is broken, only `on_interrupt` runs.
- **channel**: runs `on_start`, then every `interval` pays the upkeep and runs `on_tick` (or `effects` if there is no `on_tick`). Aim and position are refreshed each pulse. It ends after `duration`, when cast again, or when the upkeep can't be paid, and then runs `on_end`.
- **toggle**: like a channel with no end of its own. Cast again to turn it off (this runs `on_end`).

The price is paid once when the cast starts. The cooldown starts when the spell goes off, is let go, or ends.

## Cost, cooldown and charges

`"cost": 15` means 15 mana. The full object:

| Field | Default | |
|---|---|---|
| `mana` | 10 | Mana spent (a mana spell trains the core and mastery like any spell). |
| `mana_percent` | 0 | Also a share of the caster's maximum mana (0.2 = 20%). |
| `aether` | 0 | Aether spent (for the reborn). |
| `health` | 0 | Health spent. The cast is refused if it would kill. |
| `food`, `xp_levels` | 0 | Food points and experience levels spent. |
| `items` | none | `[{"item": "minecraft:redstone", "count": 2}]`: items used up. |
| `upkeep` | 0 | Paid at each pulse of a channel or toggle, in the spell's resource. |
| `resource` | `mana` (`aether` if only aether is given) | `mana`, `aether` or `none` (free of mana; other costs still apply). |

Creative players pay nothing. A passive costs nothing unless it has a `cost`.

## Requirements

All are optional. They apply both to learning the spell (except `dimensions` and `conditions`) and to casting it.

| Field | |
|---|---|
| `races`, `not_races` | Races that may or may not use it: `human`, `elf`, `dwarf`, `dragon`, `basilisk`, `pantheon`, `phoenix`, `titan`, `hamadryad`, `leviathan`, `sylph`, `wraith`, `goddess`, `none`. |
| `core`, `max_core` | Lowest and highest core colour: `black`, `red`, `orange`, `yellow`, `silver`, `white`. A mana spell always needs a core (except in creative). |
| `classes` | `augmenter` and/or `conjurer`. |
| `path` | `any` (default), `dicathen` or `alacryan`. |
| `reborn` | `forbidden` (default: the reborn have no mana), `allowed` or `required`. Use `allowed`/`required` with an aether or `none` cost. |
| `advancements` | Advancement ids the player must have. |
| `conditions` | Conditions on the caster at the moment of casting (e.g. `[{"type": "on_ground"}]`). |
| `dimensions` | Dimension ids it can be cast in. |
| `creative_only`, `permission_level` | For admin spells. |

## Learning spells

`acquire`: `{"everyone": false, "scroll": true, "consume_scroll": true, "forgettable": true}`.

- `everyone`: every player gets it automatically when they meet the requirements (checked at login and on `/reload`).
- `scroll`: it can be learnt from a **Spell Scroll** (`tbatec:spell_scroll`). The scroll names its spell in its custom data:
  - Command: `/give @p tbatec:spell_scroll[custom_data={PackSpell:"mypack:firebolt"}]`, or `/tbatec packspell scroll mypack:firebolt @p`.
  - Loot table entry: `{"type": "minecraft:item", "name": "tbatec:spell_scroll", "functions": [{"function": "minecraft:set_custom_data", "tag": "{PackSpell:\"mypack:firebolt\"}"}]}`
  - Use the scroll to learn the spell. It is used up unless `consume_scroll` is false. It shows the spell's name and description.
- `forgettable`: the player may delete it from their library (deleting is forgetting).
- Commands: `/tbatec packspell grant <players> <spell>`, `grantall`, `revoke`, `revokeall`, `known <player>`.

A learnt spell sits in the spell library like a rune's spell: it goes on the bar when there is room, the Workshop can't edit it, and it can't be copied. If its datapack is removed, it leaves the library at the next login or reload.

## Passive spells

`"passive": "on_kill"`, or `{"trigger": "on_hurt", "chance": 1, "cooldown": 0, "interval": 20, "conditions": [...]}`. A passive is learnt like any spell but never cast. Its `effects` run when the trigger fires (for a player who knows it and meets its requirements).

| Trigger | When | `target` | `damage` |
|---|---|---|---|
| `on_attack` | The player hurts something | The victim | Damage dealt |
| `on_hurt` | The player is hurt | The attacker (or the player) | Damage taken |
| `on_kill` | The player kills something | The victim | Its max health |
| `on_tick` | Every `interval` ticks | The player | 0 |
| `on_jump` | The player jumps | The player | 0 |
| `on_fall` | The player lands after falling more than 3 blocks | The player | The fall distance |
| `on_block_break` | The player breaks a block | (point = the block) | Its hardness |
| `on_cast` | The player casts a datapack spell | The player | 0 |

`chance` (0-1) and `cooldown` (ticks) limit how often it fires. A passive's `conditions` test the player unless they say `"subject": "target"`.

## Actions

Every action is `{"type": "...", ...}`. All of them also take:

| Field | |
|---|---|
| `chance` | 0-1: the chance it runs at all. |
| `conditions` | A condition or a list: all must hold, tested against the current target. |
| `delay` | Ticks to wait before running. |

**Target and point.** A cast begins with the target = the caster and the point = the caster's feet, aimed where the caster looks. Selectors pass their children a new target and point (the hit entity and where it was hit, the found creature, the projectile's landing spot...).

- Effects on an entity act on the target. Give `"on": "caster"` to act on the caster instead.
- Effects at a point happen at the point. Give `"at"` to choose another place (`point`, `caster`, `caster_eye`, `caster_hand`, `target`, `target_eye`), `"offset": [x, y, z]` to shift it, and `"local": true` to read the offset as `[right, up, forward]` along the aim.

**Directions** (wherever a `direction` is taken): `look` (the current aim), `caster_look`, `up`, `down`, `flat` (the aim, level), `toward_target`, `away_from_caster`, `random`.

### Flow

| Type | Fields (default) | |
|---|---|---|
| `sequence` | `actions` | Runs actions in order (handy inside `random`). |
| `random` | `actions`, `weights`, `picks` (1) | Runs `picks` of the actions, chosen by weight. |
| `if` | `if` (conditions), `then`, `else` | Branches. |
| `repeat` | `times` (3), `interval` (0), `actions` | Runs the actions `times` times, `interval` ticks apart; reads `tick` and `count`. |
| `set_var` | `name`, `value` | Sets `var_<name>` for the rest of this cast. |
| `stop` | | Ends this spell's charge, channel or toggle, and stops its pending repeats and beams. |
| `cast` | `spell`, `power` (this power) | Runs another datapack spell's effects here, free (for combos). Takes `at`/`offset`/`local`. |
| `builtin` | `shape`, `element` (fire), `art`, `power` (4), `range` (20), `speed` (1), `duration` (60), `count` (1), `scales` | Casts one of the mod's own spells as the player, with these numbers. `scales` shapes it further: `size` (0.5 to 3), `destruction` (0 to 3; 0 leaves every block alone), `push` (0 to 3), `lasting` (0 to 2), `count` (1 to 2), `spread` (0 to 2), all 1 at rest, and `pierce` (0 to 5), `arc` (0 to 1), `gather` (-1 to 1: sooner and weaker, or longer and stronger), all 0 at rest, e.g. `"scales": {"size": 2, "destruction": 0}`. A form ignores what it has no use for. Any shape, e.g. `bolt`, `stone_barrage`, `tidal_wave`, `meteor_strike`, `chain`, `wall`, `ice_dragon`. Player casters only. |

### Selectors

| Type | Fields (default) | |
|---|---|---|
| `self` | `actions` | Runs actions with the caster as target and point. |
| `at` | `actions`, `direction` (look) + `at`/`offset`/`local` | Moves the point (and aim) for its actions. |
| `raycast` | `range` (24), `hit` (any / entity / block), `filter`, `pierce` (0), `width` (0.3), `through_walls` (false), `fluids` (false), `from` (caster_eye), `on_hit`, `on_block`, `on_miss`, `on_end` | A ray along the aim. `on_hit` runs for each entity struck (`pierce` = how many more it passes through), `on_block` where it meets a block, `on_miss` if it hits nothing, `on_end` always, at the end of the ray. |
| `area` | `radius` (4), `shape` (sphere / cylinder / box / cone / ring), `height` (4), `inner` (0), `angle` (45), `filter`, `max_targets` (64), `sort` (nearest / farthest / random / lowest_health / highest_health), `actions`, `on_none` + `at`... | Every match in a region around the point. `cone` reaches out from the caster's eye along the aim, `angle` degrees each side. `cylinder` and `box` reach `height` up and down. `ring` excludes inside `inner`. `on_none` runs if nothing was found. |
| `nearest` | `radius` (16), `count` (1), `filter`, `actions`, `on_none` + `at`... | The nearest match(es). |
| `chain` | `jumps` (3), `range` (6), `filter`, `interval` (0), `particle`, `actions` | From the current target, leaps to the nearest new match `jumps` times. It runs the actions on each, with `chain` = the jump number, and draws `particle` between them. |
| `projectile` | `speed` (1.2), `gravity` (0), `drag` (1 = none), `lifetime` (100), `range` (48), `size` (0.3), `count` (1), `spread` (0 degrees), `homing` (0-1), `homing_range` (12), `pierce` (0), `bounce` (0), `hit_blocks` (true), `hit_fluids` (false), `filter`, `item`, `scale` (1), `glow` (true), `trail`, `trail_count` (2), `on_hit`, `on_block`, `on_end`, `on_tick`, `tick_interval` (1), `from` (caster_hand), `direction` (look) | A missile that shows `item` (any item, scaled, full-bright when `glow`) and leaves a `trail` particle. `on_hit` runs on each entity it strikes, `on_block` where it hits a block (it bounces `bounce` times first), `on_tick` as it flies, and `on_end` where it stops. `homing` steers toward the target or the nearest match. |
| `beam` | `range` (24), `duration` (0 = one pulse), `interval` (5), `width` (0.4), `filter`, `pierce` (0), `through_walls` (false), `particle`, `particle_step` (0.5), `from` (caster_hand), `follow_aim` (true), `on_hit`, `on_block` | A ray pulsed every `interval` ticks for `duration` ticks, drawn with `particle`, re-aimed each pulse. |
| `line` | `length` (8), `step` (1), `direction` (look), `to`, `actions` + `at`... | Runs the actions at points every `step` along a line (or up to the position named by `to`). |
| `points` | `radius` (3), `count` (8), `height` (0), `shape` (circle / sphere / random_disc / random_sphere / grid), `actions` + `at`... | Runs the actions at points around the point (a rising spiral when `height` is set on a circle). |

**Filters** (`filter` on any selector) choose who counts:

| Field | Default | |
|---|---|---|
| `self` | false | The caster. |
| `allies` | false | The caster's party, pets and summons (and, for a mob caster, its team). |
| `enemies` | true | Everything else that the caster may harm (PvP, parties and the mod's rules respected). |
| `players`, `creatures` | true | Players and other living things. |
| `once` | false | Skip anything this cast has already struck. |
| `types`, `exclude_types` | none | Entity ids or `#tags`. |
| `conditions` | none | Conditions each match must pass. |

A healing spell, for example, uses `"filter": {"self": true, "allies": true, "enemies": false}`.

### Effects on an entity (take `on`)

| Type | Fields (default) | |
|---|---|---|
| `damage` | `amount` (4), `element` or `damage_type`, `spell_hit` (true with an element), `ignore_invulnerability` (false), `percent_max_health` (0), `lifesteal` (0), `crit_chance` (0), `crit_multiplier` (1.5), `then`, `on_kill` | Hurts the target. With `element` it is spell damage of that element (with `spell_hit` it also gets the element's on-hit effect and the impact visuals; gear focus is already in `power`, and a spell with `"gear": false` gets it here instead). With `damage_type` it uses any damage type, e.g. `minecraft:magic` (ignores armour) or your own. `then` runs after a hit (reads `damage`), `on_kill` if it killed. |
| `heal` | `amount` (4), `percent` (false: amount is a share of max health when true) | |
| `shield` | `amount` (6), `duration` (200) | Absorption hearts that last `duration` ticks. |
| `effect` | `effect`, `duration` (100), `amplifier` (0), `ambient`, `particles` (true), `icon` (true), `mode` (replace / max / add / extend) | Any potion effect, vanilla or modded. `add` raises the level, `extend` adds duration. |
| `remove_effects` | `effects`, `category` (harmful when no effects are listed / beneficial / neutral / all / none) | |
| `ignite` / `extinguish` | `seconds` (4) | |
| `freeze` | `ticks` (140) | Powder-snow freezing. |
| `knockback` | `strength` (1), `direction` (away / toward / look / up / down), `vertical` (0.2) | Away from the caster (or the point). Respects knockback resistance. |
| `velocity` | `vector` ([0,0,1]), `multiply` (1), `mode` (add / set), `relative` (world / look / flat_look) | Sets or adds motion. Relative vectors are `[right, up, forward]`. Use it on the caster for dashes and leaps. |
| `teleport` | `to` (point / target / caster / forward), `distance` (8), `safe` (true), `keep_facing` (true) | `forward` stops short of walls. `safe` finds room for the body. |
| `swap` | | Swaps places with the caster. |
| `mana` | `amount` (20), `percent` (false), `transfer` (false) | Gives (or, when negative, drains) a player's mana. `transfer` gives the drained mana to the caster. |
| `aether` | `amount` (10) | Gives or spends aether. |
| `food` | `amount` (4), `saturation` (0.3) | |
| `experience` | `amount` (10), `levels` (false) | |
| `tag` | `add`, `remove` | Scoreboard tags. |
| `score` | `objective`, `operation` (set / add / remove / reset), `value` (1) | |
| `give_item` | `item`, `count` (1), `components` (item components as SNBT text) | |
| `take_item` | `item` (id or `#tag`), `count` (1) | |
| `set_cooldown` | `spell` (self), `ticks` | Sets a player's cooldown on this or another datapack spell. |
| `pose` | `gesture` | Plays a cast gesture. |
| `message` | `text`, `actionbar` (false), `to` (target / caster / nearby / all), `radius` (16) | Text or a text component. |
| `title` | `title`, `subtitle`, `fade_in` (10), `stay` (40), `fade_out` (10) | |
| `command` | `command`, `as` (target / caster / server) + `at`... | Runs a command (permission level 2, output suppressed) as that entity at the point, e.g. `"setblock ~ ~ ~ minecraft:fire"`. |
| `function` | `function`, `as` + `at`... | Runs an mcfunction the same way. |

### Effects at a point (take `at`, `offset`, `local`)

| Type | Fields (default) | |
|---|---|---|
| `sound` | `sound`, `volume` (1), `pitch` (1), `source` (players) | Any sound id, including resource-pack sounds. |
| `particles` | `particle`, `count` (8), `spread` ([0.2, 0.2, 0.2]), `speed` (0.02), `shape` (point / sphere / ball / ring / disc / line / helix / column / cone), `radius` (1), `points` (24), `height` (2), `turns` (2), `force` (false), `to` (caster_hand, for lines) | Any particle, with options as in `/particle`, e.g. `"minecraft:dust{color:[1,0,0],scale:1}"`. `count` is per shape point. |
| `fx` | `kind`, `element` (fire), `art`, `size` (2), `extra` (0), `power` (this power), `duration` (20), `tint`, `attach` (false) | One of the mod's own spell visuals (SpellFxEntity.Kind): `impact`, `eruption`, `vortex`, `well`, `pool`, `prison`, `spires`, `sanctuary`, `storm`, `strike`, `stasis`, `slam`, `fist`, `grove`, `wave`, `bubble`, `gust`, `cyclone`, `field`, `dome`, `pillar`, `crystal`, `mist`, `cage` and more (an unknown kind lists them all). `attach` sticks it to the target. |
| `lightning` | `visual_only` (false) | |
| `explosion` | `radius` (2), `fire` (false), `interaction` (none / block / mob / tnt / trigger) | `none` hurts without breaking blocks. The caster is not hurt. |
| `place_block` | `block`, `shape` (single / sphere / ball / disc / ring / cylinder / box / wall / line / column), `radius` (2), `height` (3), `replace` (replaceable / air / soft / any), `temporary` (0), `on_surface` (false), `spare_structures` (true) | Any block state, e.g. `"minecraft:oak_log[axis=y]"`. `temporary` puts the old blocks back after that many ticks. `wall` stands across the aim. `on_surface` drops each block onto the ground. Blocks with contents and unbreakable blocks are never replaced. |
| `break_block` | `shape`, `radius` (1), `height` (1), `max_hardness` (3), `drop` (true), `blocks` (ids or `#tags`), `spare_structures` (true) | |
| `summon` | `entity`, `nbt`, `count` (1), `spread` (0), `duration` (0 = stays), `owned` (true), `attack_target` (true), `name` | Spawns creatures. Owned ones are tamed and count as the caster's allies, and never turn on the caster. `attack_target` sends them at the current target. `duration` makes them vanish after that many ticks. |

The caster's own gear, claims and zones count: placing and breaking ask the game's own events first, and a spell never hurts whom its caster may not (party, PvP, pets). A temporary block drops nothing. Bosses are not teleported or swapped.

`spare_structures` keeps spells from building or breaking inside the mod's own structures (StructureGuard).

## Conditions

`{"type": "...", "subject": "target", "invert": false, ...}`. `subject` is `target` (default) or `caster`. A bare string is shorthand: `"on_ground"`, or an expression such as `"power > 3"`.

| Type | Fields | True when |
|---|---|---|
| `all_of` / `any_of` / `none_of` | `conditions` | All / any / none hold. |
| `not` | `condition` | It does not hold. |
| `expression` | `expression` | The expression is above 0. |
| `chance` | `chance` | A roll under the chance. |
| `is_caster`, `is_player`, `is_living`, `is_hostile`, `is_undead`, `is_boss` | | As named. `is_boss` covers the mod's bosses, the vanilla ones and `#c:bosses`. |
| `is_ally`, `is_enemy`, `is_owned` | | Friend or foe of the caster, or summoned/tamed by the caster. |
| `entity_type` | `types` | Its type is one of these ids or `#tags`. |
| `health` | `min`, `max`, `percent` | Its health is in range (a share of max health with `percent`). |
| `mana`, `aether` | `min`, `max` (`percent` for mana) | A player's mana or aether is in range. |
| `has_effect` | `effect`, `min_amplifier` | |
| `on_ground`, `in_water`, `in_lava`, `in_rain`, `burning`, `sneaking`, `sprinting`, `gliding`, `riding`, `invisible`, `frozen` | | |
| `block` | `blocks`, `offset` | The block the subject stands in (plus offset; `[0, -1, 0]` for the block under it) matches ids or `#tags`. |
| `biome`, `dimension` | `biomes` / `dimensions` | Ids or `#tags`. |
| `time` | `is` (day / night / any), `min`, `max` | |
| `weather` | `is` (clear / rain / thunder) | |
| `light`, `y` | `min`, `max` | |
| `holding` | `items`, `hand` (main / off / either) | |
| `wearing` | `items`, `slot` (head / chest / legs / feet / any) | |
| `has_tag` | `tag` | A scoreboard tag. |
| `score` | `objective`, `min`, `max` | |
| `race` | `races` | |
| `core` | `min`, `max` | Core colour, by name. |
| `path` | `is` (dicathen / alacryan) | |
| `reborn` | | |
| `advancement` | `advancement` | |
| `knows_spell` | `spell` | |
| `distance` | `min`, `max` | From the caster to the target. |
| `looking_at` | `angle` (30) | The subject faces the other within that many degrees. |
| `struck` | | This cast has already struck the target. |
| `game_mode` | `modes` | |

## Text placeholders

In `message`, `title` and `command` text, these are replaced: `{caster}`, `{caster_uuid}`, `{target}`, `{target_uuid}`, `{power}`, `{damage}`, `{charge}`, `{x}`, `{y}`, `{z}` (the point), `{bx}`, `{by}`, `{bz}` (its block), `{spell}`, and `{var_<name>}`. In a `command`, `{caster}` and `{target}` are a player's name, or the UUID of anything else, so they work as targets.

## Casting from commands, functions and mobs

- `/tbatec packspell cast <spell> [casters] [target]`: any living thing casts the spell free (no price, no cooldown), aimed at the target if one is given. This lets a datapack's boss cast your spells from a function.
- `/tbatec packspell castat <spell> <casters> <x y z>`: aimed at a position.
- `/tbatec packspell stop <casters>`: ends running charges, channels and toggles.
- `/tbatec packspell cooldown <players> <spell> <ticks>`, `info <spell>`, `list [all]`, `errors`.

Casting a running charge, channel or toggle again with `cast` lets it go or ends it, just as the cast key does.

## Limits

These keep a runaway spell from freezing a server:

- 4,096 actions per cast (per pulse of a charge, channel or toggle) and nesting 24 deep.
- 256 repeats, points, line steps or projectiles from one action.
- 512 blocks placed or broken by one action.
- 32 creatures summoned by one action.

Missiles, temporary blocks and timed summons are not saved with the world: on a restart, temporary blocks are put back and timed summons removed.

## Tips

- Start from the example pack: `ember_dart` (missile), `frost_nova` (area), `chain_spark` (chain), `blink` (teleport, charges), `earthen_wall` (temporary blocks), `mana_beam` (channel), `meteor` (charge), `iron_will` (toggle), `wolf_pack` (summons), `arcane_storm` (repeat and points), `healing_circle` (allies), `stone_barrage` (a built-in spell), and the passives `vampiric_touch`, `second_wind` and `fireworks_on_kill` (a function).
- `power` already grows with the caster's core, so `"4 + 2 * power"` gets stronger as players advance. Set `"scaling": {"core": false}` for a flat spell.
- Give names and descriptions as `{"translate": ...}` and ship a resource pack with the lang file to translate your spells.
- After any change, `/reload` and check `/tbatec packspell errors`.

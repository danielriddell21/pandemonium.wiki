# Demos

A tour of the game's features. Everything here is generated programmatically by
the committed capture tool (`tools/demogen`) straight from the simulation and the
headless renderer â€” the same pipeline the game uses. Regenerate it all with:

```
just demos        # or: go run ./tools/demogen
```

Each clip runs from a fixed seed, so the captures are reproducible.

## Bestiary

![the five demon kinds](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/bestiary.png)

The five demon kinds, each with a distinct silhouette and behaviour: a melee
charger, a fireball-lobbing imp, a hitscan gunner that fires the instant it has a
line on you, a fast low-health pinky, and a slow, heavily-armoured baron.

## Arsenal

![the weapon arsenal](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/arsenal.png)

The weapons, in selection order: fists (the melee fallback, devastating under
berserk), the precise pistol, the wide-spread shotgun, the rapid-fire chaingun,
and the rocket launcher, whose splash catches whole groups â€” and other demons in
the blast.

## Pickups & power-ups

![pickups and power-ups](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/pickups.png)

Collectibles scattered through every level. The front rank holds the staples â€”
health and armour, pistol/shotgun/rocket ammo, and a backpack that doubles your
carrying capacity. Behind them sit the power-ups: a soulsphere and megasphere
that push health past the usual maximum, berserk strength, temporary
invulnerability, and a radiation suit that shrugs off damaging floors.

## Hazards

![damaging floors: slime and lava](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/hazards.png)

Two kinds of damaging floor pool across some levels: radioactive slime (left),
which a radiation suit shrugs off, and molten lava (right), which burns about
twice as fast â€” and no suit will save you from it.

## Status bar

![the status bar](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/hud.png)

The HUD tracks health and armour, the current weapon's ammo, and the keycards
collected. The face in the centre reacts to damage â€” wincing toward the
direction a hit came from â€” and reflects the current health band.

## Level complete

![the level-complete tally](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/tally.png)

Throwing the exit switch ends the level on a tally â€” kills, items and secrets as
percentages, and your time against a par derived from the route's length â€” before
a fresh level is generated to continue into.

## Exploration

![exploration](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/exploration.gif)

Walking a procedurally generated level from the spawn through its rooms and
corridors toward the exit, opening doors along the way, over a textured floor and
under a textured ceiling â€” past the occasional courtyard open to the sky.

## Arena

![arena](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/arena.gif)

Every fifth level opens into a set-piece arena: one large room under open sky,
a megasphere-and-armour cache at its heart, and a heavier fight with nowhere to
hide. Fighting through chargers, pinkies, fireball imps, hitscan gunners and
armoured barons with the full arsenal â€” explosive barrels and stray shots catch
other demons in the crossfire, and demons animate and collapse as they fall.

## Automap

![automap](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/automap.gif)

Pressing `Tab` overlays an automap that fills in as you explore: walls and floor,
doors (locked ones tinted by their key colour), items, and the player's position
and heading.

## Terrain

![terrain](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/terrain.gif)

Levels are sculpted in quarter-wall steps: climbing a staircase up to a raised
landing, with the camera easing up each step and the ceiling stepping overhead.
Lifts and raised platforms reach ledges that plain steps cannot.

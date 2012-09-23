# Environment

The Omnicron gameplay occurs on a world's moons where several factions are battling it out for control of the newly discovered resources.

## Game world

A single game takes place on one of the moons.  The playable area is defined as "the game world".

The game world consists of:
* a ground level
* a sky level
* a space level

The game world is defined by a 2-dimensional fixed-size grid of hexagonal tiles at each of these levels, which wrap at the world's boundaries.

## Game environment

The game world's tiles initial content depends on the level.

### Ground level environment

The tiles are mostly either liquid or solid.  These can be traversed only by units fit for transportation over either or both of these types of terrain.

Debris and vegitation (on certain moons) is distrubted across the game world.

Randomly, astroids crash into the ground, destroying any non-liquid or solid in a 2 tile radius.  Astroid crashes leave resources in random tiles that were affected by the blast.  These resources can be of any type supported by the space level.

Certain tiles provide resources when mined.  See the section on Resources for more.

Certain moons contain ruins which are abandoned buildings that belong to no faction.  Ruined buildings can be reclaimed by repairing them.

### Sky level environment

The sky tiles are initially all empty.

### Space level environment

The space tiles are initially mostly empty except for a few pockets of space debris.

Randomly, new astroids enter the space level as debris.

Space debris can be mined.  See the section on Resources for more.

## Resources

Certain tiles in the game provide the ability to mine resources.  Tiles that provide resources are allocated in the beginning of the game.  Certain events throughout the game can introduce new resources, such as astroids collisions.

Mining buildings have a reach of three tiles, including their own.  All minable tiles in the building's reach have their available resource counts decreased over time as these resources are extracted and stored in the building.  When the resource count of a tile reaches zero, it can no longer be mined.  Space debris slowly disappears as it is mined until it is completely gone as soon as the resource availability reaches zero.

The game provides the following minable resources:
* Fuel (Fu)
* Silicone (Si)
* Metals (Mt)
* Rare Elements (Re)

Resources are available from tiles in the following levels:
* Ground Level, Mining Facility: Fu, Si, Mt
* Space Level, Mining Station: Fu, Si, Mt, Re

### Fu: Fuel

The fuel resource (Fu) is an abstraction of resources that can provide energy to machines.  Throughout the game, Fu is used for the following purposes:

* Power generation
* Vehicle running cost

This makes Fu the most important resource for keeping a live and healthy economy.

### Si: Silicone

High-tech machinery in the game operates on silicone-based circuitry.  The silicone resource (Si) is required for the construction of circuitry.  Throughout the game, Si is used for the following purposes:

* Construction of high-tech buildings and vehicles

Si's importance is therefore mainly in the fact that it provides the faction with much more evolved technology.  An abundance of Si allows for more powerful or efficiently operating equipment.

### Mt: Metals

The metals (Mt) resource is an abstraction of resources that provide construction and framing capabilities.  Throughout the game, Mt is used for the following purposes:

* Base construction cost
* Re-enforcement

As a result, Mt is the most important resource for an expanding faction.  A shortage of Mt will halt all construction and starve a faction of its ability to expand.

### Re: Rare Elements

The rare elements (Re) resource is an abstraction of rare resources that do not naturally occur on the surface.  They are foreign elements introduced through space objects entering orbit or colliding with the ground level.  Throughout the game, Re is used for the following purposes:

* Special equipment with extraordinary properties

Re allows a faction to get a unique edge or surprize other factions with a rare display of power.  Re is of special strategic importance, both to control and to prevent others from controlling.

## Victory Conditions

A game of Omnicron involves multiple factions (2+) battling it out until the first faction reaches one of the victory conditions.  Victory conditions cause the conflict to end by a re-balancing.

The following victory conditions exist, each of which may be individually enabled when a game is initiated:
* Supremacy: All other factions have surrendered or been destroyed.
* Migration: A faction has successfully completed mass exodus to Omnicron.
* Might: A faction has become a super-power by obtaining a score that is 10k greater than that of their second.

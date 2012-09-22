# Environment

The Omnicron gameplay occurs on a world's moons where several factions are battling it out for control of the newly discovered resources.

## Game world

A single game takes place on one of the moons.  The playable area is defined as "the game world".

The game world consists of:
 - a ground level
 - a sky level
 - a space level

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

Certain tiles in the game provide the ability to mine resources.  Resource mining on ground level occurs by constructing a Mining Facility on the tile.  Resource mining on space level occurs by installing a Mining Station on the tile.

Mining Facilities and Mining Stations have a mining reach of three tiles, including their own.  All minable tiles in the reach of the Mining building have their available resource counts decreased over time as these resources are extracted and stored in the building.  When the resource count of a tile reaches zero, it can no longer be mined.  Space debris slowly disappears as it is mined until it is completely gone as soon as the resource availability reaches zero.

The game provides the following minable resources:
 - Fuel (Fu)
 - Silicone (Si)
 - Metals (Mt)
 - Rare Elements (Re)

Fu, Si, Mt can be mined from ground resources.
Fu, Si, Mt, Re can be mined from space debris.

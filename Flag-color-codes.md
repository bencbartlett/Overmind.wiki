Overmind uses [`Directive`](https://github.com/bencbartlett/Overmind/blob/master/src/directives/Directive.ts)s as flexible wrappers for flags to serve as conditional attachment points for [`Overlord`](https://github.com/bencbartlett/Overmind/blob/master/src/overlords/Overlord.ts)s, which allow for contextual behavior changes. Directives are categorized by color codes, with the primary color indicating a category and a secondary color indicating the specific type.

This list may not always be kept up to date, but you can see a mapping between flag colors and directives in [this file](https://github.com/bencbartlett/Overmind/blob/master/src/directives/initializer.ts). 

Primary color | Secondary color | Description
------------- | --------------- | -----------
Purple | * | Colony directives: territory and colony operations
Purple | Purple | Outpost: reserve and harvest from a remote room
Purple | White | Incubate: claim a new room and spawn needed creeps from incubating colony (removed when RCL4 is reached)
Purple | Grey | Colonize: claim a new room and send a few pioneers to build the new spawn (removed when spawn is built)
Red | * | Military directives: offense and predictable defense
Red | Blue | Guard: defend against small invasion in an outpost
Red | Purple | GuardSwarm: experimental version of Guard optimized for many small hostile creeps
Red | Orange | Siege: spawns "peek-a-boo" dismantlers to assault a room
Red | Green | HealPoint: spawns a healer to sit in a room (usually neighboring a siege target) and heal injured creeps
Red | Cyan | Destroy: spawns attacker-healer pairs to assault a room
Orange | * | Situational directives: dealing with unexpected or emergency conditions
Orange | Orange | Bootstrap: recover from a colony-wide crash or initial spawn
Orange | Red | InvasionDefense: spawn archer defense creeps to deal with boosted or very large invasion in owned room
Yellow | * | Logistics directives: resource movement
Yellow | Blue| Haul: create dedicated haulers to bring back resources from a structure (experimental)
Yellow | Red| TerminalState_Evacuate: triggered upon failing room defenses; evacuates resources in room
Yellow | Orange | TerminalState_Emergency: maintains an emergency supply of boosts and resources in the room
Yellow | Orange | TerminalState_Rebuild: pushes resources elsewhere when relocating storage/terminal
Grey | * | Targeting directives: marks specific objects to be prioritized during military operations
Grey | Orange | TargetSiege: prioritize structures at this location for destruction (currently needs to be placed to drill through walls)
White | * | RoomPlanner directives: planning room layouts (only for manual or semiautomatic mode)
White | Red | RPBunker: place a bunker here 
White | Green | ~~RPHatchery: place a hatchery here~~ (deprecated; I recommend bunker layout)
White | Blue | ~~RPCommandCenter: place a commandCenter here~~ (deprecated; I recommend bunker layout)
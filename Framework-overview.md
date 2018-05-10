> Most of the content in this Wiki page is adapted from a longer [blog post](https://bencbartlett.wordpress.com/2018/01/15/screeps-1-overlord-overload/) I wrote about redesigning Overmind. Some of the links in this article point to specific points in past commits; content may have changed.

![[AI structural schematic](/assets/AIdiagram.png)](https://raw.githubusercontent.com/bencbartlett/Overmind/master/assets/img/AIdiagram.png)

## The Overmind heirarchy 

I’ll explain the main components of the AI in decreasing order of hierarchy, but first, a brief glossary:

- [Overmind](https://github.com/bencbartlett/Overmind/blob/master/src/Overmind.ts): the top-level object that contains and runs colonies and wraps all game objects
- [Colony](https://github.com/bencbartlett/Overmind/blob/master/src/Colony.ts): groups together rooms and their objects into a single unit and instantiates HiveClusters
- [HiveCluster](https://github.com/bencbartlett/Overmind/blob/master/src/hiveClusters/HiveCluster.ts), [(Wiki page)](https://github.com/bencbartlett/Overmind/wiki/Hive-clusters): groups together structures with related functionality and their logic
- [Directive](https://github.com/bencbartlett/Overmind/blob/master/src/directives/Directive.ts): a wrapper for a flag with contextual behavior changes
- [Overlord](https://github.com/bencbartlett/Overmind/blob/master/src/overlords/Overlord.ts): handles creep spawning and control for a specific goal; can be plopped on any of the above three objects
- [Overseer](https://github.com/bencbartlett/Overmind/blob/master/src/Overseer.ts): tracks directives and overlords as they are instantiated and runs them by priority; places new directives to respond to stimuli
- [Task](https://github.com/bencbartlett/Overmind/blob/master/src/tasks/Task.ts) [(Wiki page)](https://github.com/bencbartlett/Overmind/wiki/Tasks): a customizable object which you can hand to a creep with `creep.task = Tasks.X`; generalizes the notion of “do action X to thing Y until condition Z is met”
- [Zerg](https://github.com/bencbartlett/Overmind/blob/master/src/Zerg.ts): task- and overlord-contextualized wrapper for a creep

## Level 0: Overmind and the tick cycle
Excluding memory checking and sandbox code, there are three major phases in each tick:

1. `build()`: All caching and object instantiation is done in this phase. [Colonies and their overlords are instantiated](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/Overmind.ts#L31), then [colonies instantiate their hive clusters](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/Colony.ts#L149) and their overlords. Finally, [directives and their overlords are instantiated](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/Overmind.ts#L92). (See the Overlords Wiki page for more on this.)
2. `init()`: This phase handles all pre-state-changing actions, primarily various requests like [creep spawning requests](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/overlords/Overlord.ts#L106) and [transport and link requests](https://github.com/bencbartlett/Overmind/tree/dfcc17146de408112c1186b1a552d2be6572751c/src/resourceRequests).
3. `run()`: This is where the action happens. All state-changing actions happen here; most will require information that is populated in the init() phase. HiveClusters will look through their various requests to determine what actions should be taken ([spawning the highest priority creep(s)](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/hiveClusters/hiveCluster_hatchery.ts#L169) from the requests, [loading/unloading the storage link](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/overlords/overlord_commandCenter.ts#L78), etc.). Overlords will scan through their Zerg and assign new tasks through a decision tree to each one that [isIdle](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/Zerg.ts#L260), such as [maintaining a miningSite](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/overlords/overlord_mine.ts#L41), [determining which structures to supply](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/overlords/overlord_supply.ts#L38), or [hauling back energy from a remote source](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/overlords/overlord_haul.ts#L52). The Overseer examines each room to look for any anomalous conditions, such as an [invasion](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/Overseer.ts#L29) or a [colony crash](https://github.com/bencbartlett/Overmind/blob/dfcc17146de408112c1186b1a552d2be6572751c/src/Overseer.ts#L39), and responds by placing Directives accordingly.

## Level 1: Colonies, Hive Clusters, and Directives
The main idea behind colonies and hive clusters is to organize what belongs to what in a hierarchical manner based on what each object is instantiated by. Colonies are instantiated by an owned room and a list of outpost rooms (determined by directives) and organize these rooms into a single unit. HiveClusters are instantiated by a RoomObject belonging to a colony and group multiple structures and components together which share related functionality. Both Colonies and HiveClusters can have overlords put on them.

Directives are on the same hierarchical level as HiveClusters, but they are a little different, since the colony does not directly instantiate them. They are instantiated from flags by the Overmind and assigned to a colony based on their location. Directives don’t have much internal logic (some will remove themselves, but that’s about as complex as it gets right now) but their main function is to be a conditional attachment point for overlords. Directives are categorized by color codes, with the primary color indicating a category and a secondary color indicating the specific type. See the color codes wiki page for more detail.

## Level 2: Overlords and Overseers
An Overlord is a generalization of a set of related things that need to be done in a colony like mining from a site, bootstrapping a new colony, guarding against invaders, or building construction sites. Overlords handle spawning or obtaining suitable creeps to do these things and contain the actual implementation of doing them, replacing the messy `Objective` system in the older AI. If HiveClusters are the organs of a colony, Overlords are the biological processes which make those organs function.

One of the biggest (and hardest) design decisions I had to make with this rewrite was how to handle instantiation of Overlords. Initially, I was drawn toward using directives as the only instantiation method, such that every process in a colony would have its own flag. However, I decided against this idea for two reasons: (1) it seemed to be unnecessary and unintuitive to use directives for normal operation (HiveClusters would need to be changed to be instantiated from flags, which is against their design, or would have a split cluster-directive nature which I didn’t like) and (2) there is speculation that the flag cap may eventually be lowered from 10,000 to 100, so I don’t want to rely on flags too heavily.

Eventually, I decided that an overlord can be instantiated from anything that has the following properties:

- `name`: for generating unique Overlord references
- `room`: an Overlord handles operations which primarily take place in one room
- `pos`: Overlords must be instantiated from a physical object
- `colony`: for assigning which colony handles the spawn requests (I added a self-referencing Colony.colony property so that Colonies could instantiate Overlords as well)
- `memory`: Overlord memory is stored in `instantiator.memory.overlords[this.ref]`

This allows Overlords to be instantiated from a Colony, HiveCluster, or Directive, which makes them a very versatile control model. Colony overlords are for constant, colony-wide operations, like handling workers to build new things. HiveCluster overlords are more specialized but still always present, like spawning miners for a site or a dedicated Hatchery attendant. Directive overlords tend to be conditional, like guarding against NPC invaders or claiming a new room.

When an Overlord is instantiated with a specified priority, it automatically adds itself to a priority queue on the colony `Overseer`. The Overseer is responsible for running all Directives and Overlords, as well as placing new Directives to respond to various stimuli.
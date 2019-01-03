# Introduction

> At least a yellow,red flag(aka flag of Task.Base, check Tasks section below) is required to run main loop of LiveScreep. Otherwise main loop will be paused.

Inspired by [Behaviour-Action Pattern for Screeps Game](https://github.com/Kaiaphas/screeps.behaviour-action-pattern)

All creeps have a role, different role have different strategy on choosing next action.

Normally, roles have two action stack which imply what this role will do once fulfill the requirment of actions.(Currently inStack for acquire energy and outStack for consume energy)

And actions have their own targets set, it will move to target and do according action(Build, Repair, Withdraw etc.)

All setups is pair with role, all the things about body parts and initial memory goes there.

You can find all extension of prototype of game objects in extension.js.

You can create config.override module to override some default options, this feature is still under experiment. 

Other utilize function set goes util and service modules.

For convenience, all role/setup/action/util module will be assigned to global scope which is done in global.js.

# Getting started

1. Select a fine room
2. Place a task.base flag
3. Check output in console, if it said 'Can not find startPos for dissi flower', then you may need to check roomPlan section below and do some roomPlan manually.
4. If you want to add remote mining room, place a task.remoteMining flag at room is enough to notify AI to schedule it.(Currently AI won't decline these request, so you may exhaust the spawn and even the entire room for spawning too many creeps doing remote mining. Normally, 2 remote mining rooms is suitable for RCL2 and above, 4 for RCL7 and 6 for RCL8)
5. You can also place a task.outpost flag, AI will handle it when it reached RCL6. The result is AI will claim target room, build a spawn and turn it into another base room.
6. Observe and modify if you want!

# Feature
## Tasks

> Task add setup of chosen role to spawn queue of chosen room and that room will schedule to spawn it.
> How to activate these tasks? Please check 'Flag and task' section below.

* Base(combine mining,spawning,building and upgrading)
* Mining: enqueue harvesters and haulers
* Spawning: enqueue fillers if storage present
* Building: enqueue builders
* Upgrading: enqueue keepers and upgraders
* Defending: enqueue guardians
* RemoteMining: enqueue remoteGuardian, reserver, remoteHarvester and remoteHauler
* Outpost: enqueue scout, claimer and pioneer

## Roles

    ========================================
    harvest energy from source and haul it
    ========================================

    source ----------> container/ground --------> storage
            harvester                    hauler
                                        ----------------------> spawns/extensions
                                         hauler(if no storage)
                                         ----------------------> keeper
                                         hauler(if no storage)
                       link --------> spawns/extensions
                             filler
                            --------> StructureController
                             upgrader

    ========================================
    if storage present, do this pattern
    ========================================
    storage --------> structures
             builder
            --------> spawns/extensions ------------> Creeps
             filler                      spawnCreep
            --------> towers -------------> RoomObjects
             keeper           towerAction
            --------> controllerContainer/upgrader ---------> StructureController
             keeper                                 upgrader

    ========================================
    if no storage, fall back to this pattern
    ========================================

    keeper ----------> structures
             builder
           --------> towers -------------> RoomObjects
                              towerAction
           --------> controllerContainer/upgrader ---------> StructureController
                                                    upgrader

    so keeper redistribute energy from storage or self(if no storage yet, this creep will carry it directly) to towers/upgraders(its container if present)

## Actions

### Mining
* Harvest: mark source and harvest energy from source, if creep can't reach source, make it move towards source.
* Pickup: pickup energy on the ground, sorted by range.
* Drop: just drop energy on the ground.(drop-mining)
* Put: harvester try maintain source container first and then put energy to it(container-mining)
* PutToLink: harvester put energy to source link.(link-mining)
* Withdraw: hauler withdraw energy from non-empty source containers, filler/builder withdraw from storage, upgrader withdraw from nearby link or non-empty source containers(Will try to maintain it)
* Store: store resource in storage or keeper if storage isn't present.

### Spawning
* Fill: fill energy to spawns and extensions.

### Building
* Build: build construction sites on the ground.
* Dismantle: dismantle flagged structures, the flag associated is described in global.FlagUtil.
* Help: transfer energy to builder
* Maintain: maintain ramparts so it will not decay to nil.
* Repair: repair structures except rampart first, and then repair roads, and then repair ramparts

### Upgrading
* PutForUpgrade: put energy in controller container and it will be used by nearby upgrader. Or directly transfer energy to upgrader if according container isn't present
* Upgrade: upgrade controller of course.

### Defending
* Guard: attack hostile creep, sorted by ThreatValue and range.
* Fuel: fuel energy in towers.

### Multiroom control
* Travel: travel to destination.
* Back: back to home room.
* Reserve: reserve controller in target room.

### Special actions
* Recycle: go to spawn and let spawn recycle self.
* Heal: check if self is hurt, try heal self or set healing status to true(so remote creep will go back to homeRoom and get healed by tower)

### Not fully implemented
* Invade: attack nearest hostile creep, sorted by ThreatValue.

## Flag and task

### Outpost

> FlagUtil.output.describe() will output the color and secondary color of output flag

Place a outpost flag at target room, LiveScreep will handle it as outpost room.(NOTE: the spawn will be built at position of outpost flag)

Normally, send a scout first if no vision of that room. And then send a claimer to claim the controller. When the controller has been claimed, sent two pioneer to build up a spawn.

When spawn is built, convert task.outpost to task.base.

### Remote mining

> FlagUtil.remoteMining.describe() will output the color and secondary color of remoteMining flag

Place a remoteMining flag at target room, LiveScreep will handle it as remote-mining room.

Normally, send a guardian first if no vision of that room. Then send reserver if reservation.tickToEnd is lower than 1000.

A pair of harvester-hauler will be sent for per source in target room.

## Room planner

Basically, all related 'plan' is stored under Memory.rooms['roomName'].layout.

Layout data format is like:

```
layout = {};
layout[STRUCTURE_EXTENSION] = [];
layout[STRUCTURE_TOWER] = [];
// etc.
```

so the key of entry is structure type, the value of it is a array contains positions that should be placed when possible.

positions themselve is a array contain x and y coordinates, e.g [1,1] means x=1, y=1

### Manual plan

> By default, LiveScreep will try to use dissi flower layout automatically, but you can also manual plan some structures if it failed to find a suitable place or you want to try it yourself.

`Game.rooms['sim'].layout[STRUCTURE_EXTENSION].push([1,1])` will schedule a extension to place at 1,1 in room named 'sim'

Also you can check display related commands of room plan in next section.

## Commands

### Room plan

`cli('roomPlan on roomName')` will turn on room visual to render current room plan
`cli('roomPlan off roomName')` will turn off room visual to render current room plan
`cli('roomPlan reinit roomName')` will re-run Service.Construction.init();

### Reset

`cli('reset')` will delete all entry in Memory

# Todo List

## Room planner

- [X] implement Dissi Flower layout, which contains 60 extensions, 4 towers and 1 link
- [X] auto place links near sources
- [X] auto place link near controller
- [ ] auto place link near exit
- [ ] more flexible extension layout

## Optimize pathfinding and honour roads

- [X] optimize moveTo, like blindMoveTo(bonzAI): add options to ignoreCreeps and repath if stuck
- [ ] reduce move part and optimize pathfinding once roads are completed

## Optimize spawning process of creep

- [X] Skip executing role function if creep is still spawning
- [ ] add Role.Replacer which will move to target and inherit its memory and role, once replacer get those assets from target, the target will become Role.Recycler
- [ ] pre-spawn replacer of dying worker

## Tasks

- [X] implement flag based task system

### More efficiency remote ming

- [X] implement remote mining, include harvester, hauler and reserver
- [X] add guardian to remote mining task
- [X] send guardian team on demand
- [ ] introduce action.flee meanwhile
- [ ] add road builder to remote mining task
- [ ] remote hauler put energy to link near exit

### Automation
- [ ] implement room score system which tells how the room be suitable for mining, claiming and raiding

### New task.outpost
- [X] implement outpost system, which send claimer to claim the room and pioneer to help build room up to RCL 3. And spawn in outpost should renew pioneer.

## Base passive defense

- [ ] auto place walls and ramparts

## Active defense

- [X] guardian respect ramparts
- [ ] tower only attack hostile creeps if necessary, aka it should try to avoid being drained by hostile creep

## More robust room planner

- [X] check integrity of structures and rebuild if necessary

## Mineral processing

- [X] auto place extractor and nearby container
- [X] hauler should be aware of concrete type of resources now(mineral or energy), and related harvest action should be updated accordingly
- [ ] auto place labs
- [ ] mineral processing system (may include terminal service)

## Market

- [ ] make use of terminal

## Raiding party

- [ ] tower-draining for zombie room
- [ ] room-siege for other room

## Others

- [ ] Assign a role depends on its body part if role of creep is undefined
- [ ] Optimize Action.Pickup, only for source drop by harvester(let hauler do it) and by recycler(let ant do it), so the pos is fixed, make use of it.
- [X] Simplify logic in Action.Withdraw and Action.Put
- [ ] Make use of Creep.pull and Creep.accept, e.g remove MOVE part from Fixed Worker

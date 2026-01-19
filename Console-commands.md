# Commands with prefix `data.`

This is a list of all console commands with the prefix `data.`  (5 in total). 

> Generated using `copy-manual`. Not every command includes a description. A signature is provided for all entries (usage example including the arguments). If a command requires arguments, they will be listed separately alongside their datatype (e.g. whether a given argument expects a text string or a number). 

---
### `data.flush-analytics`

Signatures:
- `data.flush-analytics`

---
### data.generate-interface-manual

Generates a manual listing every class in the project that inherits from a specified interface

Signatures:
- `data.generate-interface-manual interfaceTypeName`

Arguments:
- `interfaceTypeName`: string

---
### data.list

Signatures:
- `data.list`

---
### data.load

Load a database of a given type from YAML files. The argument must be a database class name, such as DataMultiLinkerSubsystem. Use the `list` command to list all available database class names.

Signatures:
- `data.load typeName`

Arguments:
- `typeName`: string

---
### data.start-custom-game

Signatures:
- `data.start-custom-game startKey`

Arguments:
- `startKey`: string

---
# Commands with prefix `ow.`

This is a list of all console commands with the prefix `ow.`  (85 in total). 

> Generated using `copy-manual`. Not every command includes a description. A signature is provided for all entries (usage example including the arguments). If a command requires arguments, they will be listed separately alongside their datatype (e.g. whether a given argument expects a text string or a number). 

---
### ow.action-on-base

Spawns overworld actions owned by the mobile base. Overworld actions are special entities that are displayed in the top left corner of the screen and usually express a process going over time or an objective, such as `liberate the capital` or `building a weapon` etc. Actions must be parented to an overworld entity, hence the `on-base` qualfiier, specifying it's an action parented to player base.

Signatures:
- `ow.action-on-base actionKey`

Arguments:
- `actionKey`: string

---
### ow.action-on-base-to-selected

Spawns overworld actions owned by the mobile base targeting selected enemy. Overworld actions can target a second overworld entity aside from their owner. This is a very important feature for dozens of actions such as objectives or quest steps. A target might be used to enable a button letting you focus on a point on the map, or to create a certain side effect when a timer is elapsed, etc. This command makes an action parented to base but targeted at a selected overworld entity. Intended to be used similarly to combat entry commands, which require you to select an enemy on the map.

Signatures:
- `ow.action-on-base-to-selected actionKey`

Arguments:
- `actionKey`: string

---
### ow.action-on-selected

Create an overworld action owned by selected entity. Similar to ow.action-on-base, but creates an isolated action parented to selected overworld entity.

Signatures:
- `ow.action-on-selected actionKey`

Arguments:
- `actionKey`: string

---
### ow.action-on-selected-to-hovered

Create an overworld action owned by selected entity and targeting hovered entity. Similar to ow.action-on-base-to-selected, but this time, the action will be parent to selected entity, and will target a hovered entity, if any such entity exists. This is only needed to test exceptionally rare special actions that are not owned by a player and a targeting another non-player entity. The only one that comes to mind is an action where a special patrol is cancelling liberation of a player site.

Signatures:
- `ow.action-on-selected-to-hovered actionKey`

Arguments:
- `actionKey`: string

---
### ow.ai-reload

Reissue all AI orders

Signatures:
- `ow.ai-reload`

---
### ow.base-level-set

Set base province and workshop levels

Signatures:
- `ow.base-level-set value`

Arguments:
- `value`: int

---
### ow.base-overdrive-damage-bypass

If enabled, the base won't be damaged once overheated in overdrive mode.

Signatures:
- `ow.base-overdrive-damage-bypass enabled`

Arguments:
- `enabled`: bool

---
### ow.base-speed-multiplier

Multiply base speed by a set value

Signatures:
- `ow.base-speed-multiplier multiplier`

Arguments:
- `multiplier`: float

---
### ow.cloak-base

Toggle whether the player base is cloaked from enemies. Might interfere with events.

Signatures:
- `ow.cloak-base`
- `ow.cloak-base cloaked`

Arguments:
- `cloaked`: bool

---
### ow.cloud-evolution-speed-get

Returns the evolution speed of clouds as a multiplier of cloud speed (1 = no evolution

Signatures:
- `ow.cloud-evolution-speed-get`

---
### ow.cloud-evolution-speed-set

Adjusts the evolution speed of clouds as a multiplier of cloud speed (1 = no evolution

Signatures:
- `ow.cloud-evolution-speed-set speed`

Arguments:
- `speed`: float

---
### ow.cloud-speed-get

Returns the speed of the clouds as a multiplier of the wind speed

Signatures:
- `ow.cloud-speed-get`

---
### ow.cloud-speed-set

Adjusts the movement speed of the clouds as a multiplier of the wind speed

Signatures:
- `ow.cloud-speed-set speed`

Arguments:
- `speed`: float

---
### ow.codex-unlock

Unlock a codex article

Signatures:
- `ow.codex-unlock key`

Arguments:
- `key`: string

---
### ow.codex-unlock-all

Unlock all codex articles

Signatures:
- `ow.codex-unlock-all`

---
### ow.combat-escalation

Set specific escalation then reroll all combat description data.

Signatures:
- `ow.combat-escalation escalation`

Arguments:
- `escalation`: int

---
### ow.combat-reset

Reroll all combat description data. Equivalent to cr.scenario-reset

Signatures:
- `ow.combat-reset`

---
### ow.combat-skip

Initiate combat at selected entity (if it's combat capable) and automatically complete it

Signatures:
- `ow.combat-skip`

---
### ow.combat-skip-with-prog-increase

Initiate combat at selected entity (if it's combat capable) and automatically complete it

Signatures:
- `ow.combat-skip-with-prog-increase`

---
### ow.force-time-sky

Force specific time of day (will be overridden on next overworld update)

Signatures:
- `ow.force-time-sky value`

Arguments:
- `value`: float

---
### ow.force-travel-to-province

Move to specific province and trigger standard liberation quest in it. Only use for visual recording, do not use for campaign testing.

Signatures:
- `ow.force-travel-to-province provinceKey`

Arguments:
- `provinceKey`: string

---
### ow.hide-base

Toggle whether a base can be perceived by enemies.

Signatures:
- `ow.hide-base`
- `ow.hide-base hidden`

Arguments:
- `hidden`: bool

---
### ow.intr-exit

Exit current interaction

Signatures:
- `ow.intr-exit`

---
### ow.intr-start-checked

Start new interaction with the selected entity

Signatures:
- `ow.intr-start-checked key`

Arguments:
- `key`: string

---
### ow.intr-start-forced

Start new interaction with the selected entity

Signatures:
- `ow.intr-start-forced key`

Arguments:
- `key`: string

---
### ow.intr-start-review

Start new interaction in review mode (no effects, just text display)

Signatures:
- `ow.intr-start-review key`

Arguments:
- `key`: string

---
### ow.list-areas

Print a list of all areas.

Signatures:
- `ow.list-areas`

---
### ow.list-scenarios

Print a list of all scenarios.

Signatures:
- `ow.list-scenarios`

---
### ow.load-area

Launch to a specific area.

Signatures:
- `ow.load-area areaKey`

Arguments:
- `areaKey`: string

---
### ow.load-area-random

Launch to an area (with option to specify filter).

Signatures:
- `ow.load-area-random`
- `ow.load-area-random areaKeyFilter`

Arguments:
- `areaKeyFilter`: string

---
### ow.load-landscape

Load a specific landscape.

Signatures:
- `ow.load-landscape landscapeKey`

Arguments:
- `landscapeKey`: string

---
### ow.load-scenario

Launch a specific scenario (with option to specify area).

Signatures:
- `ow.load-scenario scenarioKey`
- `ow.load-scenario scenarioKey areaKey`
- `ow.load-scenario scenarioKey areaKey seed`

Arguments:
- `scenarioKey`: string
- `areaKey`: string
- `seed`: int

---
### ow.memory-get

Get memory key from entity id

Signatures:
- `ow.memory-get key`
- `ow.memory-get key idPersistent`

Arguments:
- `key`: string
- `idPersistent`: int

---
### ow.memory-list

List memory keys and values from persistent entity id

Signatures:
- `ow.memory-list`
- `ow.memory-list idPersistent`

Arguments:
- `idPersistent`: int

---
### ow.memory-offset

Offset float memory key on entity by id

Signatures:
- `ow.memory-offset key offset`
- `ow.memory-offset key offset idPersistent`

Arguments:
- `key`: string
- `offset`: float
- `idPersistent`: int

---
### ow.memory-remove

Remove memory key from entity by persistent id

Signatures:
- `ow.memory-remove key`
- `ow.memory-remove key idPersistent`

Arguments:
- `key`: string
- `idPersistent`: int

---
### ow.memory-set

Set float memory on entity by id

Signatures:
- `ow.memory-set key value`
- `ow.memory-set key value idPersistent`

Arguments:
- `key`: string
- `value`: float
- `idPersistent`: int

---
### ow.modify-pilots-hp

Cut a random assortment of parts down to specified normalized integrity and barrier

Signatures:
- `ow.modify-pilots-hp limit hp`

Arguments:
- `limit`: int
- `hp`: float

Parameter descriptions:
- `limit`: How many units can be affected
- `hp`: What the new HP would be (0-1)

---
### ow.modify-units-hp

Cut a random assortment of parts down to specified normalized integrity and barrier

Signatures:
- `ow.modify-units-hp units hp`

Arguments:
- `units`: int
- `hp`: float

Parameter descriptions:
- `units`: How many units can be affected
- `hp`: What the new HP would be (0-1)

---
### ow.pilot-add

Add a new pilot to the base

Signatures:
- `ow.pilot-add`
- `ow.pilot-add personality`

Arguments:
- `personality`: string

---
### ow.pilot-add-trait

Add trait

Signatures:
- `ow.pilot-add-trait traitKey`
- `ow.pilot-add-trait traitKey slotKey`

Arguments:
- `traitKey`: string
- `slotKey`: string

---
### ow.pilot-force-death

Force pilot death

Signatures:
- `ow.pilot-force-death cause`

Arguments:
- `cause`: string

---
### ow.pilot-hp-set

Set health of the selected pilot to a given raw value, within range of HP values pilot can use in this fight (between concussion threshold and starting health)

Signatures:
- `ow.pilot-hp-set health`
- `ow.pilot-hp-set health idOrName`

Arguments:
- `health`: float
- `idOrName`: string

Parameter descriptions:
- `idOrName`: Internal name or persistent ID of the pilot

---
### ow.pilot-hp-set-normalized

Set health of the selected pilot to a given normalized value (0-1), within range of HP values pilot can use in this fight (between concussion threshold and starting health)

Signatures:
- `ow.pilot-hp-set-normalized health`
- `ow.pilot-hp-set-normalized health idOrName`

Arguments:
- `health`: float
- `idOrName`: string

Parameter descriptions:
- `idOrName`: Internal name or persistent ID of the pilot

---
### ow.pilot-list

List all pilot ids

Signatures:
- `ow.pilot-list`

---
### ow.pilot-personality-set

Set health of the selected pilot to a given raw value, within range of HP values pilot can use in this fight (between concussion threshold and starting health)

Signatures:
- `ow.pilot-personality-set personalityKey`
- `ow.pilot-personality-set personalityKey idOrName`

Arguments:
- `personalityKey`: string
- `idOrName`: string

Parameter descriptions:
- `idOrName`: Internal name or persistent ID of the pilot

---
### ow.pilot-recruits-reset

Reset available pilot recruits

Signatures:
- `ow.pilot-recruits-reset`

---
### ow.pilot-reset-traits

Reset traits

Signatures:
- `ow.pilot-reset-traits`

---
### ow.pilot-reset-traits-with-type

Reset traits with specific pilot type (class) and starter trait

Signatures:
- `ow.pilot-reset-traits-with-type typeKey`

Arguments:
- `typeKey`: string

---
### ow.pilot-reset-traits-with-type-and-starter

Reset traits with class and starter trait

Signatures:
- `ow.pilot-reset-traits-with-type-and-starter typeKey traitKeyStarter`

Arguments:
- `typeKey`: string
- `traitKeyStarter`: string

---
### ow.pilot-spawn

Create a randomized additional pilot and add them to player inventory

Signatures:
- `ow.pilot-spawn`

---
### ow.pilot-stat-limit

Set limit for a given pilot stat

Signatures:
- `ow.pilot-stat-limit key value`

Arguments:
- `key`: string
- `value`: float

---
### ow.pilot-stat-set

Set pilot stat to a given value

Signatures:
- `ow.pilot-stat-set key value`

Arguments:
- `key`: string
- `value`: float

---
### ow.pilot-trauma

Add trauma to a pilot

Signatures:
- `ow.pilot-trauma`
- `ow.pilot-trauma count idOrName`

Arguments:
- `count`: int
- `idOrName`: string

Parameter descriptions:
- `idOrName`: Internal name or persistent ID of the pilot

---
### ow.pilot-xp-add

Add XP to selected pilot

Signatures:
- `ow.pilot-xp-add xp`

Arguments:
- `xp`: int

---
### ow.poi-destroy-selected

Destroy selected overworld entity.

Signatures:
- `ow.poi-destroy-selected`

---
### ow.poi-generate

Generate POI automatically

Signatures:
- `ow.poi-generate`
- `ow.poi-generate presetKey`

Arguments:
- `presetKey`: string

---
### ow.poi-generate-batch

Generate POI batch automatically

Signatures:
- `ow.poi-generate-batch`

---
### ow.poi-spawn

Spawn POI from a preset

Signatures:
- `ow.poi-spawn presetKey`
- `ow.poi-spawn presetKey friendly`
- `ow.poi-spawn presetKey friendly concealed`

Arguments:
- `presetKey`: string
- `friendly`: bool
- `concealed`: bool

---
### ow.poi-toggle-visibility

Toggle visibility of all overworld 3d views (base, cities, missions, etc.). Doesn't affect UI markers.

Signatures:
- `ow.poi-toggle-visibility`

---
### ow.province-active

Set the current province

Signatures:
- `ow.province-active provinceKey`

Arguments:
- `provinceKey`: string

---
### ow.province-active-instant

Set the current province

Signatures:
- `ow.province-active-instant provinceKey`

Arguments:
- `provinceKey`: string

---
### ow.province-capture

Capture a province for the player

Signatures:
- `ow.province-capture nameInternal`

Arguments:
- `nameInternal`: string

---
### ow.province-capture-at-base

Capture a province for the player

Signatures:
- `ow.province-capture-at-base`

---
### ow.province-capture-at-cursor

Capture a province for the player

Signatures:
- `ow.province-capture-at-cursor`

---
### ow.province-list

List all province ids

Signatures:
- `ow.province-list`

---
### ow.province-modifier-add

Add province modifier

Signatures:
- `ow.province-modifier-add key`

Arguments:
- `key`: string

---
### ow.province-modifier-remove

Remove province modifier

Signatures:
- `ow.province-modifier-remove key`

Arguments:
- `key`: string

---
### ow.quest-progress

Force quest progression

Signatures:
- `ow.quest-progress questKey effectOnExit effectOnEntry`

Arguments:
- `questKey`: string
- `effectOnExit`: bool
- `effectOnEntry`: bool

---
### ow.quest-remove

Remove ongoing quest

Signatures:
- `ow.quest-remove questKey effectOnExit`

Arguments:
- `questKey`: string
- `effectOnExit`: bool

---
### ow.quest-start

Start new quest

Signatures:
- `ow.quest-start questKey`
- `ow.quest-start questKey provinceKeyOverride`

Arguments:
- `questKey`: string
- `provinceKeyOverride`: string

---
### ow.see-all

See all units, regardless of range

Signatures:
- `ow.see-all`
- `ow.see-all setting`

Arguments:
- `setting`: bool

---
### ow.set-reset-timer

Sets countdown until enemy mission reset

Signatures:
- `ow.set-reset-timer duration`

Arguments:
- `duration`: float

---
### ow.set-timescale

Sets the simulation time scale in the overworld. Equivalent to clicking one of time scale buttons in the top right corner. Valid inputs are 0, 1, 2, 3.

Signatures:
- `ow.set-timescale timeScale`

Arguments:
- `timeScale`: float

---
### ow.sim-lock

Create a randomized additional pilot and add them to player inventory

Signatures:
- `ow.sim-lock duration cause`

Arguments:
- `duration`: float
- `cause`: string

---
### ow.target-set-objective

Sets whether target is considered an objective, with an optional argument for whether it is a key confronation

Signatures:
- `ow.target-set-objective objective`
- `ow.target-set-objective objective critical`

Arguments:
- `objective`: bool
- `critical`: bool

---
### ow.target-set-view

Changes 3D asset of a selected overworld object. You can find valid asset names in the Resources/Content/Overworld folder.

Signatures:
- `ow.target-set-view assetKey`

Arguments:
- `assetKey`: string

---
### ow.teleport

Teleport to cursor.

Signatures:
- `ow.teleport`

---
### ow.toggle-feature-checks

Toggle feature checking

Signatures:
- `ow.toggle-feature-checks`

---
### ow.tutorial-end

End any active tutorial

Signatures:
- `ow.tutorial-end`

---
### ow.tutorial-start

Start new tutorial

Signatures:
- `ow.tutorial-start key`

Arguments:
- `key`: string

---
### ow.unit-sel-frame-defect

...

Signatures:
- `ow.unit-sel-frame-defect value`

Arguments:
- `value`: int

---
### ow.unit-sel-frame-hp

...

Signatures:
- `ow.unit-sel-frame-hp value`

Arguments:
- `value`: float

---
### ow.vfx-create-on-selection

Attach pooled effect to selected entity

Signatures:
- `ow.vfx-create-on-selection assetKey`

Arguments:
- `assetKey`: string

---
### ow.vfx-list

Print a list of all pooled assets (VFX)

Signatures:
- `ow.vfx-list`
- `ow.vfx-list filter`

Arguments:
- `filter`: string
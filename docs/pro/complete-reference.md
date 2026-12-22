# Complete Reference

InstancedDungeons is a Paper plugin for creating isolated dungeon runs from template worlds. Each party gets a copied instance world, independent mobs, loot, objectives, stages, timers, protection rules, and cleanup after the run ends.

## Table of Contents

- Requirements
- Installation
- Core Concepts
- Quick Start
- Commands
- Permissions
- Dungeon Config
- Boss Objectives
- Trigger Objectives
- Towers
- Spawners
- Loot Chests
- Boss Rewards
- Entry Costs
- Parties and Instances
- Lives and Death Behavior
- Stages and Gates
- Stage Missions
- Event Commands
- Messages and Placeholders
- Validation
- Feature Limits
- Compatibility Notes
- Troubleshooting

## Requirements

| Minecraft / Paper target | Java | World Management |
| --- | --- | --- |
| Paper 1.21.x | Java 21+ | Built-in (/dg world and Admin GUI) |
| Paper 26.1.x / 26.2.x / 26.3.x | Java 25+ | Built-in (/dg world and Admin GUI) |

One universal plugin JAR supports both Paper 1.21.x and Paper 26.1.x / 26.2.x / 26.3.x.

Optional integrations:

- WorldGuard for copying template world regions and flags into dungeon instances.
- MythicMobs 5.0+ for custom mobs and bosses.
- MythicMobs item support through `MYTHIC_ITEM` entries.
- ItemsAdder 3.0+ for custom items.
- Oraxen custom item support.
- Nexo custom item support.
- Vault plus an economy plugin for money entry costs and stage money missions.

## Installation

1. Stop the server.
2. Install the required Multiverse-Core version.
3. Place `InstancedDungeons.jar` in `plugins/`.
4. Start the server once so configs are generated.
5. Configure dungeons in `plugins/InstancedDungeons/dungeons/`.
6. Use `/dungeon reload` after YAML edits.

## Core Concepts

Template world: the original world that admins build in. It is copied for every run.

Instance world: the temporary copied world used by one active party.

Dungeon ID: folder name under `dungeons/<id>`. This is used by commands, permissions, towers, and event commands.

Party: players open or join a party before entering. Parties stay tracked while the run is active and close only after completion, failure, or abandonment cleanup.

Objective: the condition that completes a dungeon. Supported objective types are `BOSS` and `TRIGGER`.

Stage: an optional progression gate inside a dungeon. A stage can require missions before its gate opens.

Tower: a chain of dungeons, from `FIRST -> LAST` to longer `FIRST -> MIDDLE -> ... -> LAST` routes.

## Quick Start

Create a boss dungeon:

```text
/dg world create dragon_template void
/dungeon create dragon_lair dragon_template boss
/dungeon edit dragon_lair
/dungeon setspawn
/dungeon setexit
/dungeon setboss
/dungeon save
/dungeon reload
```

Create a trigger dungeon:

```text
/dungeon create puzzle_room puzzle_template trigger
/dungeon edit puzzle_room
/dungeon setspawn
/dungeon setexit
/dungeon settrigger STONE_BUTTON
/dungeon save
/dungeon reload
```

Start as a player:

```text
/dungeon open dragon_lair
/dungeon join <code>
/dungeon start
```

## Commands

Player commands:

| Command | Description |
| --- | --- |
| `/dungeon help` | Shows player and admin help. |
| `/dungeon list` | Lists available dungeons. Tower middle/last stage dungeons are hidden. |
| `/dungeon open <id>` | Creates a party for a dungeon. Only standalone dungeons and tower `FIRST` stages are suggested/openable directly. |
| `/dungeon join <code>` | Joins an open party. |
| `/dungeon leave` | Leaves an open party. |
| `/dungeon start` | Starts the party dungeon as the leader. |
| `/dungeon exit` | Leaves the current dungeon instance. |
| `/dungeon spectate <leader>` | Spectates the active dungeon led by that party leader. |
| `/dungeon spectator exit` | Leaves external spectator mode and restores inventory/gamemode. |

Admin commands:

| Command | Description |
| --- | --- |
| `/dungeon create <id> <template-world> <boss\|trigger>` | Creates a dungeon using the current config format. |
| `/dungeon edit <id>` | Enters editor mode. Template teleport is controlled by `editor.teleport-to-template-on-edit` in `config.yml`. |
| `/dungeon save` | Exits editor mode. |
| `/dungeon setspawn` | Sets the dungeon spawn in editor mode. |
| `/dungeon setexit` | Sets the exit location. |
| `/dungeon setboss` | Sets the boss spawn for boss-objective dungeons. |
| `/dungeon boss reward edit` | Opens the boss reward editor GUI. |
| `/dungeon settrigger <button\|pressure_plate>` | Gives the trigger block item for trigger-objective dungeons. |
| `/dungeon trigger reward edit` | Opens the trigger reward editor GUI. |
| `/dungeon addspawner <id>` | Creates a spawner config at the admin location. |
| `/dungeon addlootchest <id>` | Creates a loot chest config. |
| `/dungeon lootchest give <id>` | Gives a placeable loot chest item. |
| `/dungeon lootchest loot <id> add` | Adds the item in your main hand to the loot chest config. Works only in editor mode. |
| `/dungeon addcost` | Opens the entry cost editor. |
| `/dungeon validate <id>` | Validates one dungeon and prints a summary. |
| `/dungeon validate all` | Validates every dungeon. |
| `/dungeon reload` | Reloads configs and validation. |
| `/dungeon instances` | Shows active parties and instances. |
| `/dg status` | Shows supported integration plugins, detected versions, and economy hook status. |
| `/dungeon gui` | Opens the admin GUI. |
| `/dungeon mythicmob [mobId]` | Lists or checks MythicMobs mob IDs. |
| `/dungeon mythicitem [itemId]` | Lists or checks MythicMobs item IDs for `MYTHIC_ITEM` config entries. |
| `/dungeon itemsadder [itemId]` | Lists or checks ItemsAdder IDs. |
| `/dungeon oraxen [itemId]` | Lists or checks Oraxen IDs. |
| `/dungeon nexo [itemId]` | Lists or checks Nexo IDs. |
| `/dungeon delete <id>` | Deletes a dungeon after confirmation. |

Stage commands:

| Command | Description |
| --- | --- |
| `/dungeon stage create <stage_id>` | Creates a stage file. |
| `/dungeon stage list` | Lists stages in the current editor dungeon with order, gate block count, and mission count. |
| `/dungeon stage <stage_id> order <number>` | Moves a stage to another order. Multiple stages may share the same order and run in parallel. |
| `/dungeon stage <stage_id> delete` | Deletes a stage after confirmation, including its missions, hologram config, gate blocks, and active gate edit session. |
| `/dungeon stage <stage_id> gate create` | Starts gate block creation mode. |
| `/dungeon stage <stage_id> gate edit` | Edits existing gate blocks. |
| `/dungeon stage <stage_id> gate delete` | Deletes a gate after confirmation. |
| `/dungeon stage <stage_id> gate stick` | Gives a gate edit stick during gate create/edit mode. Left-click adds one existing block, right-click removes one selected gate block, and sneak-click affects connected same-material blocks. |
| `/dungeon gate save` | Saves the active gate edit session. |
| `/dungeon stage <stage_id> gate hologram create` | Adds a stage hologram at your location in the dungeon template world. |
| `/dungeon stage <stage_id> gate hologram delete` | Removes the nearest hologram for that stage within 3 blocks. |
| `/dg stage <stage_id> mission region` | Creates the mission and shows the corner-selection commands. |
| `/dg stage <stage_id> mission region pos1` | Saves your current template-world block as corner 1. |
| `/dg stage <stage_id> mission region pos2` | Saves your current template-world block as corner 2. |
| `/dg stage <stage_id> mission region delete` | Removes the region mission. |
| `/dg skip <stage_id> mission <all\|mission>` | Completes selected missions in an unlocked, unfinished stage. |
| `/dungeon stage <stage_id> mission lever` | Gives a mission lever. |
| `/dungeon stage <stage_id> mission button <material>` | Gives a mission button. |
| `/dungeon stage <stage_id> mission pressure_plate <material>` | Gives a mission pressure plate. |

Loot chest IDs, dungeon IDs, stage IDs, trigger materials, mission materials, and validation targets are completed where the command supports them. `/dungeon open` completion hides tower middle/last stage dungeon IDs because those stages are entered only through tower progression.

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `instanceddungeons.admin` | op | Admin/editor commands and admin-only warnings. |
| `instanceddungeons.skip.mission` | op | Allows skipping missions in the active stage without full admin access. |
| `instanceddungeons.open` | true | Allows `/dungeon open`. |
| `instanceddungeons.join` | true | Allows `/dungeon join`. |
| `instanceddungeons.open.<dungeon_id>` | true | Allows opening a specific dungeon. |
| `instanceddungeons.join.<dungeon_id>` | true | Allows joining a specific dungeon. |
| `instanceddungeons.spectate` | true | Allows spectator commands. |
| `instanceddungeons.bypass.cost` | op | Bypasses item and money entry costs. |
| `instanceddungeons.bypass.limit` | op | Bypasses normal active-instance start checks. |

Both global and dungeon-specific open/join permissions must allow the action.

## Global Config

Main file:

```text
plugins/InstancedDungeons/config.yml
```

Useful global options:

```yaml
debug: false

editor:
  teleport-to-template-on-edit: false

instances:
  max-active-global: 0

template-worlds:
  freeze-ticks: true
  freeze-time: true
  freeze-weather: true
  natural-mob-spawning: false
```

`debug` enables additional console logging, including gate block add/remove messages while an admin is building gates.

`editor.teleport-to-template-on-edit` controls `/dungeon edit <id>` teleport behavior. When `true`, the admin is teleported to the dungeon spawn if it is configured, otherwise to the template world's spawn. When `false`, editor mode starts without moving the admin.

`instances.max-active-global: 0` disables the global instance limit. Positive values set the maximum number of active instances.

Tower transitions reserve the current global instance slot while the next tower stage is being prepared. This prevents another party from taking the slot during the short handoff between tower stages.

Instance world cleanup:

- Every dungeon run creates a temporary instance world copied from the template world.
- Normal completion, failure, abandon, and shutdown paths unload and delete the temporary world.
- The plugin marks the instance worlds it creates so cleanup can identify them.
- Automatic cleanup checks for leftover instance worlds in the background.
- Automatic cleanup deletes only worlds identified by an instance marker or an exact plugin world registration.
- Unmarked legacy folders are not automatically deleted.
- Worlds with players inside are skipped.

## Dungeon Config

Main file:

```text
plugins/InstancedDungeons/dungeons/<id>/config.yml
```

Important top-level fields:

```yaml
v: 2.0
dungeon-type: single
tower-stage-type: first
next-dungeon: ""
completion-objective: BOSS
display-name: "dragon_lair"
template-world: "dragon_template"
max-players: 5
min-players: 1
time-limit: 1800
max-instances: 3
difficulty: NORMAL
```

`dungeon-type` can be `single` or `tower`.

`tower-stage-type` can be `first`, `middle`, or `last`. `MIDDLE` is an intermediate tower stage.

`completion-objective` can be `BOSS` or `TRIGGER`.

Protection:

```yaml
allow-block-break: false
allow-block-place: false
allow-fluid-place: false
allow-fluid-take: false
allow-interactions: true
allow-party-pvp: true
allow-fly: false
fire-spread: false
tnt-mode: VANILLA
```

Allowing block breaking, block placement, or fluid placement does not remove protection from dungeon-owned gameplay blocks. Gates, mission blocks, completion/checkpoint triggers, loot chests, and emergency-return plates cannot be broken or replaced, and fluid flow is cancelled before reaching them.

`allow-fly: true` leaves flight already granted by a game mode, permission, or another plugin untouched. It never grants flight by itself. `false` forces flight off for active Survival and Adventure dungeon players and restores their previous flight state when they leave the dungeon. Creative and Spectator modes are exempt. This setting is also available under **Gameplay Rules** in the admin GUI.

`tnt-mode` options:

- `VANILLA`: normal TNT behavior.
- `ONLY_DMG`: TNT deals damage but does not break blocks.
- `DISABLED`: TNT is blocked.

`fire-spread: false` disables fire spreading in the template world and copied instances. Set it to `true` to allow spreading. Older 1.21.x uses `doFireTick`; from 1.21.11 the plugin uses `minecraft:fire_spread_radius_around_player`, with zero to disable spreading. The same toggle is available under **Settings → World Rules** in the admin GUI.

Item restrictions:

```yaml
item-restrictions:
  block-elytra: false
  block-ender-pearls: false
  block-chorus-fruit: false
  block-enchanted-golden-apples: false
  block-wind-charges: false
  block-firework-rockets: false
  block-mace: false
  block-trident: false
```

All values default to `false`. Set a value to `true` to block that item or action while players are inside this dungeon's active instance. The same settings are available in the dungeon settings GUI under **Item Restrictions**.

Existing dungeon configs do not need manual migration. Missing restriction values load as `false`, and changing a restriction in the GUI writes only this section without resetting unrelated dungeon settings.

Timer:

```yaml
timer-bossbar:
  enabled: true
  color: GREEN
  style: SOLID
  show-time-left: true

timer-alerts:
  10-minutes:
    enabled: true
    sound: BLOCK_NOTE_BLOCK_PLING
  5-minutes:
    enabled: true
    sound: BLOCK_NOTE_BLOCK_PLING
  1-minute:
    enabled: true
    sound: ENTITY_EXPERIENCE_ORB_PICKUP
```

Validation warnings:

```yaml
validation-warnings:
  chat: true
```

Console validation warnings are always logged. Chat validation warnings are sent only to admins and can be disabled per dungeon.

## Boss Objectives

Boss dungeons are created with:

```text
/dungeon create <id> <template-world> boss
```

Use `/dungeon setboss` to create or update `boss.yml` at your location.

Boss completion behavior:

```yaml
boss:
  must-die-to-complete: true
  countdown-after-death: 30
```

`must-die-to-complete` defaults to `true` in new configs.

Boss reward editing:

```text
/dungeon boss reward edit
```

The GUI stores every slot as an independent reward entry. For example, 4 diamonds in one slot and 2 diamonds in another slot become two separate rewards and can have different chances in config.

### Boss Stage Requirement

New `boss.yml` files include:

```yaml
stage-requirement:
  mode: DISABLED
  stage-id: ''
```

| Mode | Requirement |
| --- | --- |
| `DISABLED` | Uses the normal boss trigger without a stage requirement. This is also the default for existing files. |
| `STAGE` | Requires the stage named by `stage-id` to be completed. |
| `ALL` | Requires every stage in the current dungeon to be completed. With no stages configured, there is nothing to wait for. |

A stage is completed when all its missions are finished and its gate opens. Unlocking a stage does not complete it. Closing its gate later does not reset its completion.

For example, require the `courtyard` stage before allowing the proximity trigger:

```yaml
trigger: ON_PLAYER_NEAR
trigger-distance: 20
trigger-time: 0
stage-requirement:
  mode: STAGE
  stage-id: courtyard
```

The stage requirement is an additional condition for every boss trigger:

- `ON_START`: waits until the stage requirement is met.
- `ON_DELAY`: starts its `trigger-time` delay after the requirement is met.
- `ON_PLAYER_NEAR`: requires an alive party member within range and the stage requirement to be met.
- `ON_PLAYER_NEAR_ON_DELAY`: starts its delay only once both conditions are met.

If a player is already in range, the boss can activate as soon as the stage requirement is met. Spectators cannot trigger the boss. An invalid mode or missing stage ID in `STAGE` mode blocks spawning; `/dg validate <id>` reports the configuration error.

In the admin GUI, open **Boss & Trigger**. **Boss Stage Requirement** cycles the mode; **Required Stage ID** accepts an existing stage only while `STAGE` mode is selected; it is inactive in `DISABLED` and `ALL`. Both settings are saved to `boss.yml`. Moving the boss spawn preserves them. **Test Boss Spawn** previews the boss without applying stage requirements.

## Trigger Objectives

Trigger dungeons are created with:

```text
/dungeon create <id> <template-world> trigger
```

Trigger dungeons do not generate a boss file. Instead, they use:

```text
dungeons/<id>/trigger.yml
```

The trigger is placed with:

```text
/dungeon settrigger <material>
```

Supported trigger materials are Minecraft buttons and pressure plates. The trigger ignores dungeon interaction blocking so it can complete the run even when normal interactions are disabled.

Only one trigger can exist per dungeon. Placing a new trigger replaces the previous one. After activation, the trigger is completed and further clicks do not run completion again.

Trigger reward editing:

```text
/dungeon trigger reward edit
```

Trigger rewards are saved in `trigger.yml` under `rewards`.

### Trigger Stage Requirement

Trigger objectives support the same completed-stage requirements as bosses. Add this to `trigger.yml`, or use **Trigger Stage Requirement** in the admin GUI:

```yaml
stage-requirement:
  mode: STAGE
  stage-id: entrance
```

- `DISABLED`: no stage requirement. This is the default for new and existing trigger configs.
- `STAGE`: the named stage must be completed.
- `ALL`: every configured stage must be completed. With no stages configured, this requirement is satisfied.

Before the requirement is met, interacting with the trigger does not complete the dungeon or give rewards. Use it again after completing the required stages. Unknown modes or missing stage IDs do not bypass the requirement; the validator reports configuration errors.

The **Boss & Trigger** editor entry opens only the controls matching the dungeon's completion objective. **Required Stage ID** accepts input only in `STAGE` mode, for both objectives. Switching to `DISABLED` or `ALL` preserves the saved ID but ignores it.

## Towers

Tower dungeons chain multiple dungeon templates.

```yaml
dungeon-type: tower
tower-stage-type: first
next-dungeon: "tower_final"
```

Stage types:

- `first`: entry point. Can be opened by command and may have entry costs.
- `middle`: intermediate chain stage between the first and last dungeon.
- `last`: final tower dungeon. Completing it finishes the tower.

Tower chains:

- `FIRST -> LAST`
- `FIRST -> MIDDLE -> LAST`
- `FIRST -> MIDDLE -> MIDDLE -> ... -> LAST`
- `FIRST` and every `MIDDLE` stage must define `next-dungeon`.
- `LAST` completes the tower and ignores `next-dungeon`.

Tower behavior:

- Completing `FIRST` teleports the same party to `next-dungeon`.
- `FIRST` and `MIDDLE` use tower transition messages, not normal dungeon completion messages.
- Global tower completion/failure announcements use the `announce-*` settings from the tower entry dungeon (`FIRST`) only. `announce-complete` is broadcast only after the final tower stage completes, and the announcement uses the final stage dungeon name.
- Dungeon players who became spectators through death or sacrifice stay spectators when the party moves to the next tower stage.
- Entry costs are allowed only on `FIRST`.
- Failure in any tower stage fails the whole tower and teleports players to that stage's exit.

## Spawners

Spawner files live in:

```text
dungeons/<id>/spawners/<spawner_id>.yml
```

Example:

```yaml
location:
  world: dragon_template
  x: 100.5
  y: 64.0
  z: 200.5

trigger: ON_PLAYER_NEAR
trigger-distance: 20
trigger-time: 5
lifetime-behavior: PERSIST
lifetime-seconds: 0

mob-pools:
  - type: VANILLA
    mob-id: ZOMBIE
    count: 5
    chance: 100.0
    drop-vanilla-loot: false
  - type: MYTHIC
    mob-id: SkeletonKing
    count: 1
    chance: 35.0
```

Trigger modes:

- `ON_START`: spawn when the instance starts. This mode is not recommended for regular spawners because it can spawn every configured mob immediately at dungeon startup; prefer `ON_PLAYER_NEAR` for normal gameplay.
- `ON_PLAYER_NEAR`: spawn when a player enters `trigger-distance`.
- `ON_DELAY`: spawn after `trigger-time`.
- `ON_PLAYER_NEAR_ON_DELAY`: start `trigger-time` after a player enters `trigger-distance`.

Spawners default to `ON_PLAYER_NEAR` with `trigger-distance: 20`. The selected trigger determines whether `trigger-distance`, `trigger-time`, or both apply.

Mob pools can mix vanilla and MythicMobs entries in one spawner.

`drop-vanilla-loot: false` removes normal drops from spawned vanilla mobs, such as bones, arrows, rotten flesh, and evoker totems. If the same pool has configured equipment, armor and tool drop chances from the `equipment` section still work.

To keep mobs such as piglins or hoglins from transforming into zombified variants outside their native dimension, manually add `prevent-zombification: true` to that mob pool:

```yaml
mob-pools:
  - type: VANILLA
    mob-id: PIGLIN
    count: 1
    chance: 100.0
    drop-vanilla-loot: false
    prevent-zombification: true
```

To stop baby variants from spawning from a pool, manually add `prevent-baby-spawns: true`:

```yaml
mob-pools:
  - type: VANILLA
    mob-id: PIGLIN
    count: 3
    chance: 100.0
    drop-vanilla-loot: false
    prevent-zombification: true
    prevent-baby-spawns: true
```

This forces supported ageable mobs into adult form, such as piglins, zombies, zombified piglins, and hoglins.

Vanilla mob equipment:

```yaml
mob-pools:
  - type: VANILLA
    mob-id: SKELETON
    count: 1
    chance: 100.0
    equipment:
      helmet:
        item: IRON_HELMET
        drop-chance: 10.0
      chestplate:
        item: IRON_CHESTPLATE
        drop-chance: 10.0
      leggings:
        item: IRON_LEGGINGS
        drop-chance: 10.0
      boots:
        item: IRON_BOOTS
        drop-chance: 10.0
      main-hand:
        item: IRON_SWORD
        drop-chance: 5.0
        enchants:
          SHARPNESS: 1
      off-hand:
        item: SHIELD
        drop-chance: 0.0
```

Supported vanilla equipment mobs include zombies, zombie villagers, husks, drowned, skeletons, strays, wither skeletons, bogged, piglins, piglin brutes, zombified piglins, vindicators, pillagers, evokers, and illusioners. Unsupported mobs spawn without configured equipment and validation warns admins.

### Mob Lifetime

```yaml
lifetime-behavior: PERSIST
lifetime-seconds: 0
```

`PERSIST` and `PERSIST_UNTIL_DUNGEON_END` prevent natural distance despawning during the instance. This also applies to `ON_START` mobs spawned far from players. Entities are saved across chunk unloading and reloading. Both modes still remove mobs when the instance is cleaned up or its world is deleted; neither keeps an instance running after it ends.

`DESPAWN_AFTER_TIME` removes the mob after a positive `lifetime-seconds` duration. Its deadline is retained through chunk unloading and mob transformations. Keep `lifetime-seconds` positive when using this mode. These settings cover Vanilla and MythicMobs spawned by the dungeon. Another plugin that explicitly removes an entity can still remove it.

## Loot Chests

Loot chest files live in:

```text
dungeons/<id>/loot-chests/<loot_id>.yml
```

Use:

```text
/dungeon addlootchest treasure_room
/dungeon lootchest give treasure_room
/dungeon lootchest loot treasure_room add
```

`/dungeon lootchest loot <id> add` adds the item in your main hand to the loot table. It detects vanilla items, supported custom item providers, potions, tipped arrows, and enchanted books. The new entry uses `min-amount: 1`, `max-amount: 1`, and `chance: 100.0`.

Example:

```yaml
min-items-per-drop: 2
max-items-per-drop: 4

loot-table:
  - type: VANILLA
    item: DIAMOND
    min-amount: 1
    max-amount: 3
    chance: 75.0
  - type: ITEMSADDER
    item: coins:bronze_coin
    min-amount: 1
    max-amount: 3
    chance: 25.0
```

Supported item providers:

- `VANILLA`
- `ITEMSADDER`
- `ORAXEN`
- `NEXO`
- `MYTHIC_ITEM`
- `MISSION`, for stage keys

Mission key loot entry:

```yaml
# - type: MISSION
#   item: KEY
#   stage: "stage_1"
#   quantity: 1
#   lore:
#     - "&7A key used to unlock a dungeon stage."
```

Set `stage` to the target stage's `stage-id` (from its stage file), not `stage-order`. `MISSION KEY` entries are guaranteed key supply entries, not random loot rolls. They ignore `chance` and do not count toward `min-items-per-drop` or `max-items-per-drop`.

`quantity` means how many keys this loot chest definition should provide per dungeon instance. When an instance starts, the plugin chooses random physical loot chests of that loot chest ID and assigns the keys to those chests. If chunks are not loaded yet, the assignment is refreshed shortly after start and can fall back to the opened chest of the matching loot chest ID. If `quantity` is higher than the number of physical chests of that ID, selected chests can contain more than one key.

Example: if a `REQUIRED_KEY` mission needs 3 keys, configure the stage mission with `required: 3`, then put `quantity: 2` in the Bronze loot chest config and `quantity: 1` in the Silver loot chest config.

Mission key loot entries should normally be in loot chests reachable before the related gate. Mission keys are bound to the instance where they dropped and are removed when the player leaves that instance.

## Boss Rewards

Boss rewards are configured per dungeon and support custom items from the same providers as loot where available.

Reward entries are independent. Stacked items in separate GUI slots stay separate reward entries and can have separate chance values in the config.

`reward-logic` controls whether rolled boss rewards go to inventories or form a public pile at the boss spawn. Recipient and delivery combinations are validated before the dungeon can open. See [Loot and Rewards](loot-and-rewards.md#boss-rewards).

Edit boss rewards while editing a boss-objective dungeon:

```text
/dungeon boss reward edit
```

Common fields:

```yaml
boss-rewards:
  enabled: true
  rewards:
    - type: VANILLA
      item: DIAMOND
      amount: 4
      chance: 100.0
```

## Trigger Rewards

Trigger rewards are configured in `dungeons/<id>/trigger.yml` and are distributed according to its `reward-logic` when the trigger completes the dungeon.

Edit trigger rewards while editing a trigger-objective dungeon:

```text
/dungeon trigger reward edit
```

The trigger reward GUI follows the same independent-entry behavior as boss rewards: separate inventory slots become separate reward entries with separate chances in config.

## Entry Costs

Entry costs are stored in the dungeon config:

```yaml
costs:
  money: 1000
  items:
    - type: VANILLA
      item: DIAMOND
      amount: 2
```

If `require-all-players-pay` is `false`, the leader pays. If it is `true`, every party member must meet the cost.

Tower rule: only `FIRST` tower dungeons may have entry costs.

### Player Cooldowns

Configure this section in each **dungeon's** `config.yml`, or open **Settings → Player Cooldown** in the admin GUI:

```yaml
player-cooldown:
  trigger: START
  recipients: LEADER
  dungeon-seconds: 0
  global-seconds: 0
  block-joining: false
```

| Field | Values and behavior |
| --- | --- |
| `trigger` | `START`: successful run start; `END`: success or failure; `WIN`: success only. |
| `recipients` | `LEADER`: leader captured at run start; `PARTY`: all party members captured at run start. |
| `dungeon-seconds` | Blocks new entry to this dungeon ID for this many seconds. `0` grants no new dungeon cooldown. |
| `global-seconds` | Blocks new entry to every dungeon for this many seconds. `0` grants no new global cooldown. |
| `block-joining` | `false`: restricts creating/starting a new run as leader; `true`: also restricts joining another party. |

The default durations are zero, so existing dungeons gain no restrictions after updating. Creating a party or failing to prepare a world does not grant a cooldown. Pending starts are checked before charges and preparation. Durations are wall-clock seconds, not server ticks. A join blocked by cooldown shows only the cooldown message and remaining seconds.

Cooldowns belong to player UUIDs and survive relogging, reloads and server restarts in `plugins/InstancedDungeons/data/player-cooldowns.dat`. Back up that file when moving the server. A global cooldown also applies when the target dungeon has zero configured durations. When both an existing dungeon-specific and global deadline apply, entry stays blocked until both expire.

#### Towers and Replacement

Every tower floor may grant its own cooldown using its own config and trigger. Successfully clearing a non-final floor counts as that floor's success for `END` and `WIN`. Automatic transfer to the next floor bypasses entry checks, including global cooldowns.

New deadlines **replace** old deadlines of the same scope; they are never added or compared to keep the maximum. For example, a new global cooldown of 800 seconds replaces an entry-floor global cooldown of 600 seconds. If 700 seconds remain and the next floor grants 300 seconds, 300 seconds remain from that new event. Dungeon-specific cooldowns remain separate by dungeon ID. A duration of zero grants no new cooldown and does not clear an already active one.

## Special Vanilla Item IDs

Special vanilla item IDs work in loot chests, entry costs, stage item payment missions, boss rewards, and trigger rewards. They can also be captured automatically from the cost editor GUI, reward editor GUI, and `/dungeon lootchest loot <id> add`.

Potions, splash potions, lingering potions, and tipped arrows use:

```yaml
- type: VANILLA
  item: POTION_LONG_POISON
  min-amount: 1
  max-amount: 3
  chance: 100.0
```

The first part is one of:

- `POTION`
- `SPLASH_POTION`
- `LINGERING_POTION`
- `TIPPED_ARROW`

The effect part is one of:

`LONG_` variants use Minecraft's extended-duration potion type. `STRONG_` variants use Minecraft's upgraded stronger potion type where vanilla provides one.

```text
NIGHT_VISION
LONG_NIGHT_VISION
INVISIBILITY
LONG_INVISIBILITY
LEAPING
LONG_LEAPING
STRONG_LEAPING
FIRE_RESISTANCE
LONG_FIRE_RESISTANCE
SWIFTNESS
LONG_SWIFTNESS
STRONG_SWIFTNESS
SLOWNESS
LONG_SLOWNESS
STRONG_SLOWNESS
WATER_BREATHING
LONG_WATER_BREATHING
HEALING
STRONG_HEALING
HARMING
STRONG_HARMING
POISON
LONG_POISON
STRONG_POISON
REGENERATION
LONG_REGENERATION
STRONG_REGENERATION
STRENGTH
LONG_STRENGTH
STRONG_STRENGTH
WEAKNESS
LONG_WEAKNESS
LUCK
SLOW_FALLING
LONG_SLOW_FALLING
TURTLE_MASTER
LONG_TURTLE_MASTER
STRONG_TURTLE_MASTER
INFESTED
OOZING
WEAVING
WIND_CHARGED
```

Examples:

```yaml
- type: VANILLA
  item: SPLASH_POTION_STRONG_HEALING
  min-amount: 1
  max-amount: 1
  chance: 100.0

- type: VANILLA
  item: TIPPED_ARROW_SLOW_FALLING
  min-amount: 4
  max-amount: 8
  chance: 50.0
```

Enchanted books use:

```text
ENCHANTED_BOOK_<ENCHANTMENT>_<LEVEL>
```

Example:

```yaml
- type: VANILLA
  item: ENCHANTED_BOOK_SHARPNESS_4
  min-amount: 1
  max-amount: 1
  chance: 100.0
```

The level cannot be higher than the vanilla max level of that enchantment. For example, `ENCHANTED_BOOK_SHARPNESS_5` is valid, but `ENCHANTED_BOOK_SHARPNESS_6` is rejected by validation.

Common enchanted book IDs:

```text
ENCHANTED_BOOK_SHARPNESS_5
ENCHANTED_BOOK_PROTECTION_4
ENCHANTED_BOOK_EFFICIENCY_5
ENCHANTED_BOOK_UNBREAKING_3
ENCHANTED_BOOK_MENDING_1
ENCHANTED_BOOK_FORTUNE_3
ENCHANTED_BOOK_LOOTING_3
ENCHANTED_BOOK_POWER_5
ENCHANTED_BOOK_PIERCING_4
ENCHANTED_BOOK_DENSITY_5
```

Supported enchantment names are taken from the server enchantment registry. On the Paper 26.x build line this includes:

```text
PROTECTION
FIRE_PROTECTION
FEATHER_FALLING
BLAST_PROTECTION
PROJECTILE_PROTECTION
RESPIRATION
AQUA_AFFINITY
THORNS
DEPTH_STRIDER
FROST_WALKER
BINDING_CURSE
SHARPNESS
SMITE
BANE_OF_ARTHROPODS
KNOCKBACK
FIRE_ASPECT
LOOTING
SWEEPING_EDGE
EFFICIENCY
SILK_TOUCH
UNBREAKING
FORTUNE
POWER
PUNCH
FLAME
INFINITY
LUCK_OF_THE_SEA
LURE
LOYALTY
IMPALING
RIPTIDE
CHANNELING
MULTISHOT
QUICK_CHARGE
PIERCING
DENSITY
BREACH
WIND_BURST
MENDING
VANISHING_CURSE
SOUL_SPEED
SWIFT_SNEAK
LUNGE
```

Special vanilla drops follow their vanilla stack limits. Potions, splash potions, lingering potions, and enchanted books are split into one-item stacks, while tipped arrows can stack normally up to their item stack limit.

The plugin stores enchanted armor, tools, and weapons as vanilla items with an `enchants` map. The same format works in loot chests, boss rewards, trigger rewards, entry costs, item payment missions, and mob equipment.

```yaml
- type: VANILLA
  item: DIAMOND_CHESTPLATE
  amount: 1
  enchants:
    PROTECTION: 4
    UNBREAKING: 3
```

## Parties and Instances

Party states in 2.0:

- `OPEN`: players can join and the leader can start.
- `PREPARING_START`: instance world is being prepared and countdown is running.
- `IN_DUNGEON`: players are inside an active run.
- `COMPLETED`: run completed and party is closing.
- `ABANDONED`: run failed or was abandoned and party is closing.

Parties close when the run ends, the party times out or disbands, or the server shuts down.

Players who are not part of the active instance are removed if they enter an instance world through external plugins, vehicles, teleports, or other non-dungeon mechanics.

### Remove a Party Member

`/dg kick <player>` removes a member from the leader's open party. Tab completion suggests only other members of that party. The leader cannot kick themselves, players outside the party, or anyone after dungeon preparation has begun. The removed player and the remaining party receive configurable messages. No extra permission is required beyond being that party's leader.

Kicking removes the current membership; it does not ban the player from joining an open party again.

## Lives and Death Behavior

Lives config:

```yaml
lives:
  scope: PLAYER
  amount: 0
```

`amount: 0` means unlimited lives.

`scope: PLAYER` means each player has their own death counter.

`scope: TEAM` means deaths are shared by the whole party.

Death behavior:

- `INFINITE_RESPAWN`: respawn at the dungeon start when lives are unlimited.
- `ELIMINATE_AS_SPECTATOR`: after the configured player/team lives run out, eliminated players become dungeon spectators.
- `ELIMINATE_TO_EXIT`: after the configured player/team lives run out, eliminated players are sent to the dungeon exit.

Legacy values `ONE_LIFE_SPECTATOR` and `ONE_LIFE_KICK` are still read for compatibility, but current configs should use the names above.

Death announcements follow the configured lives scope. With `scope: PLAYER`, the party sees the dead player's remaining lives. With `scope: TEAM`, the party sees the remaining shared team lives. When lives reach zero, the message also reflects whether the player became a spectator or was sent to the exit.

Death spectators and external spectators are different systems:

- Death spectators are still dungeon participants, but they are marked as eliminated and are excluded from alive-player checks and sacrifice mission target lists.
- If all real dungeon players are eliminated and `fail-if-all-players-dead: true`, the dungeon or tower fails.
- Death spectators keep items only when the dungeon or world death rules preserve their inventory. Items lost on death are not restored at the end of the run.
- Death spectators and sacrificed players who were original dungeon players are sent to the dungeon exit when they leave the run or when the run ends.
- External spectators who joined with `/dungeon spectate <leader>` are not participants, cannot progress missions, and receive their saved inventory/gamemode back when they exit or the run ends.

## Stages and Gates

Stages live in:

```text
dungeons/<id>/stages/<stage_id>.yml
dungeons/<id>/stages/<stage_id>-hologram.yml
```

Every stage has an order:

```yaml
stage-id: entrance
stage-order: 1
gate:
  disappear-seconds: 6

missions:
  - type: LEVER
    required: 1

# Saved at the bottom because large gates can contain many coordinates.
gate-blocks:
  - x: 10
    y: 64
    z: 20
```

Stage orders are progression priorities. Order `1` is the lowest and unlocks first. Multiple stages may share the same order, which means they can be progressed in parallel. Higher order stages unlock only after every lower-order stage has opened. Used order groups must still be continuous: `1`, `2`, `3`, and so on. For example, using orders `1` and `3` without any order `2` is invalid.

Use the stage file ID in admin commands, even when several stages share an order. For example:

```text
/dungeon stage entrance gate create
```

Use `/dungeon stage list` in editor mode to see the current order. New stages get the next order automatically based on creation order. To change order without editing YAML, use:

```text
/dungeon stage <stage_id> order <number>
```

If the target order is already used, the moved stage joins that order group instead of swapping. Stages with the same order can be completed in any order, but every stage in that order must open before the next order unlocks.

Gate editing:

```text
/dungeon stage entrance gate create
place gate blocks
/dungeon gate save
```

While gate edit mode is active, the action bar turns purple and selected gate blocks show subtle purple dust particles to admins editing that dungeon. Multiple admins can join the same stage gate edit session and work on the same gate together.

During an active gate create/edit session, `/dungeon stage <stage_id> gate stick` gives an enchanted gate edit stick. Left-click adds the clicked existing block to the active gate without placing a new block. Right-click removes the clicked block from the active gate selection without breaking it. Sneak-left-click adds connected same-material blocks, and sneak-right-click removes connected same-material blocks from the selection. Split large connected-block selections into smaller operations. The final selection is still saved with `/dungeon gate save`.

Manual block placement and breaking are tracked immediately. WorldEdit `//set` is also supported during active gate create/edit mode: after the command runs, the plugin reads the admin's current WorldEdit selection and adds every non-air block in that selection to the active gate selection. Split large WorldEdit selections into smaller operations. Changes made with vanilla `/setblock` and `/fill` near the gate are also detected. Replacing existing blocks with the same material through commands is still best handled by WorldEdit `//set` selection sync or the gate stick.

Gate holograms:

```text
/dungeon stage entrance gate hologram create
```

The hologram shows live mission progress. Completed missions turn green and receive the configured completed prefix. Clickable missions such as `SACRIFICE`, `MONEY_PAYMENT`, and `ITEM_PAYMENT` add an instruction line that explains who should right-click a gate block, for example `Leader must right-click a gate block for Sacrifice.` or per-mission action lines when multiple clickable missions are active.
You can create multiple holograms for the same stage by running the create command again at another location. The delete command removes the nearest hologram for that stage within 3 blocks. Locked higher-order holograms show the missing previous stage names, for example `Complete Entrance first.`

The create command must be run while standing in the dungeon template world. If editor mode is configured not to teleport admins automatically, move to the template world first before creating stage holograms. The hologram appears above your position.

In editor mode, stage holograms are also visible in the template world. Previews show the title and configured missions, and refresh after hologram or mission changes. If the stage has no missions yet, only the hologram title is shown.

## Stage Missions

Configure stage order, missions, key requirements, and payment items in each stage file.

Mission levers belonging to locked future stages cannot be pulled. They become available when their stage unlocks.

Mission types:

| Mission | Description |
| --- | --- |
| `REGION` | Enter or remain in a selected cuboid, individually or as a party. |
| `KILL_MOBS` | Party must kill a configured number of mobs. |
| `LEVER` | Party must pull all placed mission levers. |
| `BUTTON` | Party must press all mission buttons at the same time. |
| `PRESSURE_PLATE` | Party must activate all mission plates at the same time. |
| `REQUIRED_KEY` | Players must submit mission keys by right-clicking any block of the gate with the key in hand. `required` is the number of keys needed to unlock the gate. |
| `TIME` | Waits a configured number of seconds after the active stage starts. |
| `SACRIFICE` | Requires selecting players to eliminate through the mission GUI. Open it by right-clicking any block of the stage gate. `sacrifice-outcome` controls whether the sacrificed player becomes a spectator or is kicked out of the dungeon, independently from dungeon death behavior. `sacrifice-drop-items: false` keeps the player's inventory; `true` drops storage, armor, and offhand items on the ground. |
| `MONEY_PAYMENT` | Requires a Vault money payment. Open it by right-clicking any block of the stage gate. Cannot be added unless Vault and an economy provider are detected. |
| `ITEM_PAYMENT` | Requires configured items. Open it by right-clicking any block of the stage gate during a run. Configure required items with `/dungeon stage <stage_id> mission item_payment`, which opens an editor GUI and saves the inserted supported items into the stage config. |

Mission creation commands:

```text
/dg stage <stage_id> mission region
/dg stage <stage_id> mission region pos1
/dg stage <stage_id> mission region pos2
/dg stage <stage_id> mission region delete
/dungeon stage <stage_id> mission kill_mobs <amount>
/dungeon stage <stage_id> mission lever
/dungeon stage <stage_id> mission button <button_material>
/dungeon stage <stage_id> mission pressure_plate <plate_material>
/dungeon stage <stage_id> mission required_key <amount>
/dungeon stage <stage_id> mission time <seconds>
/dungeon stage <stage_id> mission sacrifice [LEADER_SELECTS|PARTY_VOTE|FIRST_PLAYER_DECISION] [drop_items]
/dungeon stage <stage_id> mission money_payment <amount> [ANY_PLAYER|LEADER_ONLY]
/dungeon stage <stage_id> mission item_payment
/dungeon stage <stage_id> mission <type> delete
```

The `ITEM_PAYMENT` command opens a 27-slot item editor. Add vanilla, ItemsAdder, Oraxen, Nexo, or MythicMobs items, then close it to save. Run the command again to edit the saved items. Set `payment-mode` to `ANY_PLAYER` or `LEADER_ONLY` in the stage config.

Mission lever/button/pressure-plate blocks can be moved while in editor mode. Break the mission block to remove it from the stage, then place a new mission block where you want it. If the last block for that mission is removed, the mission is removed from the stage file too.

Mission YAML is saved with only the fields that apply to that mission type:

| Mission | Saved fields |
| --- | --- |
| `REGION` | `type`, `region`, optional `lore` |
| `KILL_MOBS` | `type`, `required`, `only-dungeon-spawner-mobs`, `count-baby-variants` |
| `LEVER` | `type`, `required`, `blocks` |
| `BUTTON` | `type`, `required`, `blocks` |
| `PRESSURE_PLATE` | `type`, `required`, `blocks` |
| `REQUIRED_KEY` | `type`, `required` |
| `TIME` | `type`, `duration-seconds` |
| `SACRIFICE` | `type`, `required`, `sacrifice-mode`, `sacrifice-outcome`, `sacrifice-drop-items`, optional `lore` |
| `MONEY_PAYMENT` | `type`, `payment-mode`, `money-amount`, optional `lore` |
| `ITEM_PAYMENT` | `type`, `payment-mode`, `items`, optional `lore` |

Mission GUI:

- Mission items cannot be moved.
- Sacrifice selection opens a second GUI with player heads.
- Sacrifice announces the chosen player. If the sacrificed player is the current leader, a random alive dungeon player becomes the new leader and the party is notified. The same leader reassignment is used when the leader loses all lives.
- Player-facing mission names come from `messages.yml` under `mission-names`. Config files and commands still use internal mission IDs such as `REQUIRED_KEY`.
- Each mission can define custom GUI icon lore with a `lore:` list in the stage file.
- Mission lore placeholders: `%mission%`, `%current%`, `%required%`, `%money%`, `%items%`.
- For `REQUIRED_KEY`, configure how many keys must be found in each loot chest type with `MISSION KEY` entries in the related loot chest configs, setting `stage` to the stage's `stage-id`.

Example mission lore:

```yaml
missions:
  - type: MONEY_PAYMENT
    required: 1
    payment-mode: ANY_PLAYER
    money-amount: 500
    lore:
      - "&7Pay &6500 &7coins to unlock the gate."
      - "&8Progress: %current%/%required%"
```

Stage progress isolation:

- Only unlocked stages receive kill/time/payment progress.
- Stages with the same order can receive progress at the same time.
- Later stage holograms stay locked until every lower-order stage opens and show the missing previous stage names.
- If a player bypasses a gate, later holograms show the locked previous-stage message.

### Region Missions

A REGION mission uses a cuboid selected by two opposite block corners in the dungeon template. The corner blocks are included, and either selection order is accepted. Progress starts only after the stage unlocks.

```text
/dg edit <dungeon_id>
/dg stage <stage_id> mission region
/dg stage <stage_id> mission region pos1
# move to the opposite corner in the template world
/dg stage <stage_id> mission region pos2
```

Run `/dg stage <stage_id> mission region` first to add the mission. The confirmation shows the two commands for selecting its corners. Then stand at each corner in the template world and run `pos1` or `pos2`; each command saves your current block as that corner. Running the creation command again preserves the existing corners and settings. Do not use the generated instance world name in the stage config.

In editor mode, cyan particles mark `pos1` and pink particles mark `pos2`. Markers are visible only to the editing admin within 50 blocks of a corner. Toggle **Region Corners** under **Admin Settings** to show or hide them independently of other mission particles.

```yaml
missions:
  - type: REGION
    region:
      mode: ENTER_ONCE
      whole-party: false
      pos1: {x: 10, y: 60, z: 10}
      pos2: {x: 20, y: 70, z: 20}
```

| Mode | `whole-party: false` | `whole-party: true` |
| --- | --- | --- |
| `ENTER_ONCE` | Any participant enters once. | Each required participant enters once; their visits may happen at different times. |
| `STAY_UNTIL_COMPLETE` | At least one participant is currently inside until all stage missions complete. | All required participants are inside at the same time until all stage missions complete. |

Spectators do not count. A dead or offline participant does not count as currently inside. For the stay mode, the same player does not have to remain throughout: the configured number of participants must currently satisfy the condition. Leaving before the gate opens makes the stay condition incomplete again. Opening the gate finishes the stage permanently.

With `whole-party: true`, the requirement uses the actual participants in the run, not the dungeon's maximum capacity. A solo run in a dungeon configured for 1–5 players requires only that solo player.

In `STAY_UNTIL_COMPLETE`, the hologram shows the region as complete while the required participants are inside and returns to pending if they leave before the stage opens. The mission completion message and sound occur only when all stage missions are satisfied and the gate opens. In `ENTER_ONCE`, completion is announced as soon as the required visits are recorded and stays complete after players leave.

Set `region.mode` and `region.whole-party` in the stage YAML or use the Region Mission submenu in the admin GUI. These settings have no command variants. Use `/dg stage <stage_id> mission region delete` to remove the mission. Validation rejects missing corners or invalid settings.

One REGION mission is supported per stage, with no per-dungeon limit.

### Kill Mobs Filters

New `KILL_MOBS` missions include both options:

```yaml
missions:
  - type: KILL_MOBS
    required: 20
    only-dungeon-spawner-mobs: true
    count-baby-variants: true
```

`only-dungeon-spawner-mobs` counts only mobs spawned by this dungeon instance's configured spawners, including vanilla and MythicMobs pools. Friendly summons from enchantments or other plugins, natural mobs, and mobs already stored in the template do not count. Bosses remain excluded from stage kill missions. Dungeon-spawned mobs still count after transformations, such as a zombie becoming a drowned.

Set `only-dungeon-spawner-mobs: false` to count mobs from other sources inside the instance. Kills must be credited to a player. Mobs summoned separately by a Mythic skill are not automatically treated as dungeon spawner mobs.

`count-baby-variants` includes baby versions of eligible mobs, including zombies, drowned, piglins, and other ageable mobs. Set it to `false` to exclude babies. The spawner-source filter still applies. To control which variants spawn, use the spawner settings.

Both options default to `true` when omitted, including in existing missions. Changing the required amount through a command or the editor preserves these filters. Save the mission to write the fields, or add them manually and reload.

Both switches are available in the dedicated **Kill Mobs Mission** settings menu.

### Specific Kill Mobs Targets

Open **Stages > stage > Missions > Kill Mobs Mission** to reach the mission settings. The menu contains the required amount, **Dungeon Spawner Mobs Only**, and **Count Baby Variants**. Click **Required Amount** to enter the mob count in chat.

Click **Specific Mob Targets** to add a one-Zombie example when the mission has no targets and show the configuration path in chat:
`plugins/InstancedDungeons/dungeons/<dungeon-id>/stages/<stage-id>.yml`.
Edit `mob-targets` inside that file's `KILL_MOBS` entry, then reload the dungeon configuration before starting a new instance:

```yaml
missions:
  - type: KILL_MOBS
    required: 10
    only-dungeon-spawner-mobs: true
    count-baby-variants: true
    mob-targets:
      - type: VANILLA
        mob-id: ZOMBIE
        count: 6
      - type: VANILLA
        mob-id: PIG
        count: 2
      - type: MYTHIC
        mob-id: Kings
        count: 1
      - type: MYTHIC
        mob-id: Barbarian
        count: 1
```

With targets configured, the mission requires every listed count. Their sum replaces `required`; extra zombies cannot replace a missing pig or MythicMob. Use Bukkit entity names for vanilla targets and exact, case-sensitive MythicMobs internal IDs for Mythic targets. A Mythic zombie counts toward its Mythic ID, not the vanilla `ZOMBIE` target. Both source and baby filters still apply.

The hologram shows each target's progress and remaining count. Invalid target definitions block progress and are reported by validation and in the server log. Omit `mob-targets` to use the ordinary total-count mission. The amount button is disabled while specific targets control the total; editing the filters preserves those targets.

### Skipping Missions

```text
/dg skip <stage_id> mission all
/dg skip <stage_id> mission <mission_type>
```

Requires `instanceddungeons.admin` or `instanceddungeons.skip.mission`. The player must be a participant in an active dungeon run, not a spectator. There is no skip button in the GUI.

Stage tab completion lists only unlocked, unfinished stages in the player's current instance, including parallel stages with the same order. Mission tab completion lists that stage's mission types and `all`.

Skipping marks the selected missions complete without charging payment costs or performing sacrifice. Skipping `KILL_MOBS` also fills every configured mob target on the hologram, such as `SKELETON: 2/2` and `ZOMBIE: 2/2`, with zero remaining. When every mission is satisfied, normal gate opening, stage events and checkpoint behavior continue. A skipped REGION stay condition cannot block the stage again. `all` affects only the named stage; it never skips a newly unlocked stage.

## Event Commands

Event commands let server owners run commands when dungeon events happen. They are per dungeon and disabled by default.

Admins configure them in each dungeon's command file:

```text
plugins/InstancedDungeons/dungeons/<dungeon_id>/commands.yml
```

Default file:

```yaml
enabled: false
default-executor: CONSOLE
commands:
  # - event: on-player-death-command
  #   executor: CONSOLE
  #   audience: NONE
  #   run:
  #     - "say <player> died in <dungeon_name>"
  #
  # - event: on-player-death-command
  #   executor: CONSOLE
  #   audience: PARTY
  #   run:
  #     - "tell <target> <player> died in <dungeon_name>"
  #
  # - event: on-player-death-command
  #   executor: CONSOLE
  #   audience: ALIVE_PARTY
  #   run:
  #     - "msg <target> <player> has died."
  #
  # - event: on-party-complete-dungeon-command
  #   executor: CONSOLE
  #   audience: NONE
  #   run:
  #     - "broadcast <party_leader>'s party completed <dungeon_name>"
```

Set `enabled: true` and uncomment the entries you want to run.

Executor:

- `CONSOLE`: runs command as console.
- `PLAYER`: runs command as the event player. Party events use the online party leader when available.

Audience:

- `NONE`: no plugin targeting. The command runs once. Example: `executor: CONSOLE`, `audience: NONE`, and `say ...` broadcasts globally because Minecraft's `say` command is global.
- `PLAYER`: targets the event player and fills `<target>` with that player.
- `PARTY`: runs once per online dungeon party member and fills `<target>` for each member. External spectators are not included.
- `ALIVE_PARTY`: runs once per online non-eliminated dungeon player.
- `DEAD_PARTY`: runs once per online eliminated death spectator.
- `LEADER`: targets the party leader.

Command format:

- Leading `/` is optional.
- Commands are skipped when the event is not configured.
- Run `/dungeon reload` after editing event commands.
- The `commands:` list may contain the same `event` more than once. This is the recommended way to run separate command groups or run the same trigger with different executor/audience combinations.
- Each entry can use its own `executor`; otherwise it uses `default-executor`.
- If `audience` is omitted, it defaults to `NONE`.
- If an audience other than `NONE` has no online targets, that command entry is skipped.
- Audience does not change how Minecraft commands behave. `say` is still global. Use commands such as `msg <target> ...` or `tell <target> ...` when you want only the selected audience to see a message.

Player event keys:

| Event key | When it runs |
| --- | --- |
| `on-player-create-party-command` | Once for the player who creates a party with `/dungeon open <id>`. |
| `on-player-join-party-command` | Once for the player who joins a party with `/dungeon join <code>`. |
| `on-player-start-dungeon-command` | For each dungeon player when the instance starts and players enter the dungeon. |
| `on-player-complete-dungeon-command` | For each active dungeon player when a single dungeon completes, or when the last tower dungeon completes. |
| `on-player-abandon-dungeon-command` | For a player who leaves through an external/abandon flow before completion. |
| `on-player-exit-dungeon-command` | When a player exits with `/dungeon exit`. |
| `on-player-death-command` | When a dungeon player dies inside an active instance. |
| `on-player-kill-mob-command` | When a dungeon player kills a regular dungeon mob. |
| `on-player-kill-boss-command` | When a dungeon player kills the boss and Bukkit can resolve the killer. |
| `on-player-complete-stage-command` | For each active dungeon player when the active stage is completed. |
| `on-player-open-gate-command` | For each active dungeon player when a stage gate opens. |
| `on-player-fail-dungeon-command` | For each active dungeon player when the dungeon or tower fails. |

Party event keys:

| Event key | When it runs |
| --- | --- |
| `on-party-create-command` | Once when a party is created. |
| `on-party-player-join-command` | Once when any player joins the party. Use this for party-wide scripts. |
| `on-party-start-dungeon-command` | Once when the party enters the dungeon instance. |
| `on-party-complete-dungeon-command` | Once when a single dungeon completes. In towers, this runs on the final dungeon only. |
| `on-party-abandon-dungeon-command` | Reserved for full-party abandon flows before completion. |
| `on-party-fail-dungeon-command` | Once when the dungeon or whole tower fails. |
| `on-party-complete-stage-command` | Once when a stage is completed. |
| `on-party-open-gate-command` | Once when a stage gate opens. |
| `on-party-enter-tower-stage-command` | Once when the party enters the next tower dungeon after a transition. |
| `on-party-complete-tower-command` | Once when the final tower dungeon completes. |

Event placeholder reference:

| Placeholder | Meaning |
| --- | --- |
| `<player>` | Event player name. |
| `<player_uuid>` | Event player UUID. |
| `<executor>` | Configured command executor, `CONSOLE` or `PLAYER`. |
| `<executor_player>` | Player executing the command when using `PLAYER`. |
| `<executor_uuid>` | Executor player UUID when using `PLAYER`. |
| `<audience>` | Configured audience. |
| `<target>` | Current audience target player name. Empty when `audience: NONE`. |
| `<target_uuid>` | Current audience target player UUID. Empty when `audience: NONE`. |
| `<party_leader>` | Party leader name. |
| `<party_code>` | Party code. |
| `<party_size>` | Number of players in the party or active instance. |
| `<dungeon_id>` | Dungeon folder ID. |
| `<dungeon_name>` | Dungeon display name. |
| `<template_id>` | Template world name. |
| `<stage_id>` | Stage ID when the event is stage-related. |
| `<stage_order>` | Stage order when available. |
| `<tower_id>` | Tower context ID. |
| `<mob_id>` | Killed mob type or ID when available. |
| `<boss_id>` | Boss ID placeholder when available. |
| `<world>` | Event player's current world. |
| `<instance_world>` | Active instance world name when available. |
| `<x>`, `<y>`, `<z>` | Event player's block coordinates. |

Duplicate rules:

- Player events run once per affected player.
- Party events run once per party/run.
- `/dungeon exit` fires the exit event, not the abandon event.
- External teleports/leaves can fire abandon events.
- Stage gate open and stage complete are separate hooks so admins can script either moment.

## Messages and Placeholders

Main messages file:

```text
plugins/InstancedDungeons/messages.yml
```

Important placeholder styles:

- Messages use `%placeholder%`.
- Event commands use `<placeholder>`.

The `mission-names` section controls player-facing mission labels used in mission completion messages, mission GUI names, hologram mission hints, and mission lore placeholders. Keep using mission IDs such as `KILL_MOBS` in configs and commands.

New installations receive messages grouped by purpose, such as dungeon, instance and editor messages. Updates append missing new messages to existing files under:

```yaml
# Messages added by plugin updates will appear below. Existing messages are never overwritten.
```

Existing messages, comments, order, and translations are preserved.

Admin menu titles, button labels, icon descriptions and the Region/Cooldown settings input prompts use fixed English text. `messages.yml` controls chat messages and player-facing mission labels, including the existing `mission-names` section.

`item-use-blocked-in-dungeon` uses `%item%` for the blocked item name.

`messages.yml` also includes a placeholder reference comment at the bottom.

## Validation

Use:

```text
/dungeon validate <id>
/dungeon validate all
/dungeon reload
```

Validation checks include:

- Config version compatibility.
- Missing spawn/exit locations.
- Invalid objective files.
- Invalid tower chain setup.
- Unsupported costs on middle/last tower stages.
- Invalid spawner locations.
- Unknown mob IDs where they can be resolved.
- Unknown or unavailable custom item provider entries.
- Stage ordering and feature validation warnings.
- Loot chest and boss reward item definitions.
- `commands.yml` syntax, event keys, executors, audiences, command lists, and risky audience/global command combinations.

Validation output:

- Console always receives validation output.
- Online admins receive chat validation warnings unless disabled per dungeon.
- Normal players do not receive validation warnings.
- If chat output is shortened, check the console because it may contain more validation details.

## Feature Limits

| Area | Behavior |
| --- | --- |
| Global active instances | `0` disables the global active-instance ceiling. Positive values set the exact maximum. |
| Tower length | Supports `FIRST -> LAST` and longer `FIRST -> MIDDLE -> ... -> LAST` chains. |
| Tower middle stage | Fully supported. |
| Stages per dungeon | Uses all configured stages. |
| Missions per stage | Uses all configured missions. |
| Lever mission blocks | Uses all configured blocks. |
| Button mission blocks | Uses all configured blocks. |
| Pressure plate mission blocks | Uses all configured blocks. |
| Required keys | Uses the configured `required` amount. |
| Sacrifice missions | Multiple sacrifice mission entries are supported. |
| Money payment missions | Multiple money payment mission entries are supported. |
| Item payment missions | Multiple item payment mission entries are supported. |
| Item payment item types | Multiple item payment item types are supported. |
| Region missions | One per stage, with no per-dungeon limit. |

## Admin GUI and RAM Analysis

The admin GUI provides dungeon settings, gate and mission editing, checkpoints, reward previews and test rolls, and sound previews. **Boss & Trigger** shows the controls for the selected objective. **After-Open Logic** and **Emergency Return** configure gate teleports and return plates. See [Event Commands](event-commands.md) for checkpoint and gate actions.

`/dungeon ram analysis` toggles memory reports and requires `instanceddungeons.admin`. Reports estimate plugin and active-instance memory. See [RAM Analysis](ram-analysis.md) for settings and report fields.

## Compatibility Notes

- One universal JAR supports both Paper 1.21.x and Paper 26.1 / 26.2 / 26.3.
- Template world gamerules, WorldBorder settings, and WorldGuard regions/flags copy automatically to each dungeon instance.
- No update checker is included in this build.

- Recreate dungeons that use the 1.x config format before using them with 2.x.

## Troubleshooting

Mobs do not spawn:

- Run `/dungeon validate <id>`.
- Check spawner location and trigger.
- Verify MythicMobs IDs if using `MYTHIC`.
- Ensure the template world is loaded.

Loot chests are empty:

- Check `min-items-per-drop` and `max-items-per-drop`.
- Verify item provider and item IDs.
- Check chance values.
- Run `/dungeon reload` after edits.

Dungeon will not start:

- Run `/dungeon validate <id>`.
- Check `v: 2.0`.
- Check spawn and exit locations.
- Check max instance limits.
- Check party size and offline members.

Tower does not transition:

- Confirm `dungeon-type: tower`.
- Confirm `tower-stage-type`.
- Confirm `next-dungeon` points to a loaded dungeon.
- `FIRST` can point to `MIDDLE`, and `MIDDLE` can point to another `MIDDLE` or `LAST`.

Stage gate does not open:

- Confirm stage order is valid.
- Confirm all missions are complete.
- Confirm the hologram belongs to the same stage.
- Check that the gate was saved with `/dungeon gate save`.

Custom items fail validation:

- Confirm the provider plugin is installed and enabled.
- Confirm the item ID exactly matches the provider ID.
- For potions and enchanted books, confirm the ID follows the special vanilla formats above.

# PlaceholderAPI

When **PlaceholderAPI** is installed, InstancedDungeons automatically registers the `instanceddungeons` expansion. No extra setup is required.

All duration placeholders come in two formats:

- Standard: `HH:MM:SS` (for example `00:05:12`, or `00:00:00` when inactive).
- Raw seconds: append `_seconds` (for example `312`, or `0` when inactive).

## Active Run

| Placeholder | Output |
| --- | --- |
| `%instanceddungeons_in_dungeon%` | `true` or `false` (includes spectators). |
| `%instanceddungeons_is_spectator%` | `true` or `false`. |
| `%instanceddungeons_dungeon%` | Current dungeon ID, or empty when outside a run. |
| `%instanceddungeons_dungeon_display%` | Current dungeon display name. |
| `%instanceddungeons_time_remaining%` | Remaining time in `HH:MM:SS`. |
| `%instanceddungeons_time_remaining_seconds%` | Remaining time in seconds. |
| `%instanceddungeons_lives%` | Remaining lives (player or team scope), `Unlimited`, or empty outside a run. |
| `%instanceddungeons_lives_max%` | Configured max lives, `Unlimited`, or empty outside a run. |
| `%instanceddungeons_alive_players%` | Alive players in the current instance. |
| `%instanceddungeons_dead_players%` | Dead players in the current instance. |
| `%instanceddungeons_player_deaths%` | This player's death count in the current instance. |
| `%instanceddungeons_boss_defeated%` | `true` or `false`. |
| `%instanceddungeons_stage%` | Active stage ID, or empty. |
| `%instanceddungeons_stage_number%` | 1-based index of the active stage (`0` if none). |
| `%instanceddungeons_stages_total%` | Total configured stages in the current dungeon. |
| `%instanceddungeons_stage_missions_completed%` | Completed or skipped missions in the active stage. |
| `%instanceddungeons_stage_missions_total%` | Total missions in the active stage. |
| `%instanceddungeons_checkpoint%` | Active checkpoint ID, or empty. |
| `%instanceddungeons_tower_floor%` | Current 1-based floor in a tower chain (`0` if not in a tower). |
| `%instanceddungeons_tower_total%` | Total floors in the current tower chain (`0` if not in a tower). |

## Party

| Placeholder | Output |
| --- | --- |
| `%instanceddungeons_in_party%` | `true` or `false`. |
| `%instanceddungeons_is_party_leader%` | `true` or `false`. |
| `%instanceddungeons_party_leader%` | Party leader name, or empty. |
| `%instanceddungeons_party_dungeon%` | Dungeon ID the party is opened for. |
| `%instanceddungeons_party_size%` | Current number of party members. |
| `%instanceddungeons_party_max%` | Maximum party size for the party's dungeon. |

## Cooldowns

Cooldown placeholders also work for **offline players**. Dungeon-specific placeholders return the effective remaining time (taking any active global cooldown into account).

| Placeholder | Output |
| --- | --- |
| `%instanceddungeons_cooldown_global%` | Remaining global cooldown in `HH:MM:SS`. |
| `%instanceddungeons_cooldown_global_seconds%` | Remaining global cooldown in seconds. |
| `%instanceddungeons_on_cooldown_global%` | `true` or `false`. |
| `%instanceddungeons_cooldown_<dungeon_id>%` | Effective remaining cooldown for `<dungeon_id>` in `HH:MM:SS`. |
| `%instanceddungeons_cooldown_<dungeon_id>_seconds%` | Effective remaining cooldown for `<dungeon_id>` in seconds. |
| `%instanceddungeons_on_cooldown_<dungeon_id>%` | `true` or `false`. |

## Server and Dungeon Status

| Placeholder | Output |
| --- | --- |
| `%instanceddungeons_active_instances%` | Total active instances across the server. |
| `%instanceddungeons_max_instances%` | Configured global instance limit (`0` = unlimited). |
| `%instanceddungeons_players_total%` | Total active players across all instances. |
| `%instanceddungeons_instances_<dungeon_id>%` | Active instances for `<dungeon_id>`. |
| `%instanceddungeons_max_instances_<dungeon_id>%` | Configured max instances for `<dungeon_id>`. |
| `%instanceddungeons_players_<dungeon_id>%` | Active players currently inside `<dungeon_id>`. |
| `%instanceddungeons_can_enter_<dungeon_id>%` | `true` when instance limits allow entry and the player is not blocked by cooldown (respects `instanceddungeons.bypass.cooldown` for online players). |
| `%instanceddungeons_min_players_<dungeon_id>%` | Minimum players configured for `<dungeon_id>`. |
| `%instanceddungeons_max_players_<dungeon_id>%` | Maximum players configured for `<dungeon_id>`. |
| `%instanceddungeons_cost_money_<dungeon_id>%` | Vault money entry cost (`0` if none). |
| `%instanceddungeons_time_limit_<dungeon_id>%` | Configured time limit in `HH:MM:SS`. |
| `%instanceddungeons_time_limit_<dungeon_id>_seconds%` | Configured time limit in seconds. |

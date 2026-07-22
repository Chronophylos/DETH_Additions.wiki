# Statistics Reference

Server/host-only telemetry from the `statistics` addon. Pure clients do not collect or emit data.

Each measurement is raised as a CBA server event whose argument is:

```sqf
[
    [ /* tags: key/value pairs (dimensions) */ ],
    [ /* fields: key/value pairs (values) */ ]
]
```

Event names use the `dta_statistics_` prefix (from `QGVAR(...)`).

| CBA event | Cadence / trigger | Notes |
| --- | --- | --- |
| `dta_statistics_session` | Every ~10s (PFH) | Heartbeat for the mission session |
| `dta_statistics_connection` | Player connect / disconnect | Shared event; see `status` field |
| `dta_statistics_chat` | `HandleChatMessage` | Empty / invalid messages skipped |
| `dta_statistics_score` | Every ~10s (PFH) | One event per connected player |
| `dta_statistics_cps` | ~1s | Server script cycles-per-second estimate |
| `dta_statistics_killed` | Unit killed (XEH) | Only when killer is a player |
| `dta_statistics_respawned` | Player respawn (XEH) | Players only |
| `dta_statistics_unconscious` | `ace_unconscious` | Players only |
| `dta_statistics_antistasiServer` | Every ~10s (PFH) | Only if Antistasi Ultimate is loaded and startup completed |

## Common tags

Most events include:

| Tag | Type | Description |
| --- | --- | --- |
| `session_id` | Number | `hashValue systemTime` set once at server postInit |
| `player_name` | String | Player display name (when applicable) |
| `player_uid` | String | Steam / player UID (when applicable) |

---

## Active measurements

### `dta_statistics_session`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Field | `running` | Bool | Always `true` while the PFH runs |

### `dta_statistics_connection`

Emitted on both connect and disconnect.

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Connecting / disconnecting player |
| Tag | `player_uid` | String | Player UID |
| Tag | `jip` | Bool | Join-in-progress flag from the mission EH |
| Field | `status` | String | `"connected"` or `"disconnected"` |

Server pseudo-connect (`__SERVER__`) is ignored on connect.

### `dta_statistics_chat`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Speaker name if `isPlayer`, else `""` |
| Tag | `player_uid` | String | Speaker UID if player, else `""` |
| Tag | `name` | String | Channel / name from chat EH |
| Tag | `from` | String | From field from chat EH |
| Tag | `channel` | Number / Any | Chat channel id |
| Field | `message` | String | Message text |

### `dta_statistics_score`

From `getPlayerScores` for each player returned by `CBA_fnc_players`.

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Player name |
| Tag | `player_uid` | String | Player UID |
| Field | `infantry` | Number | Infantry kills |
| Field | `vehicles` | Number | Soft vehicle kills |
| Field | `armor` | Number | Armor kills |
| Field | `air` | Number | Air kills |
| Field | `deaths` | Number | Deaths |
| Field | `total` | Number | Total score |

Skipped when `getPlayerScores` returns an empty array.

### `dta_statistics_cps`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `profile_name` | String | Server `profileName` |
| Field | `cps` | Number | Estimated cycles per second (1 / avg delay) |
| Field | `sample_count` | Number | Samples in the rolling ~1s window |

### `dta_statistics_killed`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Killer name |
| Tag | `player_uid` | String | Killer UID |
| Tag | `target_name` | String | Victim name |
| Tag | `target_uid` | String | Victim UID, or `"unknown"` for AI |
| Tag | `isPVP` | Bool | Victim is a player |
| Tag | `isSuicide` | Bool | Killer is the victim |
| Tag | `isTeamKill` | Bool | Same side as victim |
| Field | `count` | Number | Always `1` |
| Field | `position_x` | Number | Victim world X |
| Field | `position_y` | Number | Victim world Y |
| Field | `position_z` | Number | Victim world Z |

### `dta_statistics_respawned`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Respawned player |
| Tag | `player_uid` | String | Player UID |
| Field | `count` | Number | Always `1` |

### `dta_statistics_unconscious`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Player name |
| Tag | `player_uid` | String | Player UID |
| Field | `unconscious` | Bool | New unconscious state |
| Field | `position_x` | Number | Unit world X |
| Field | `position_y` | Number | Unit world Y |
| Field | `position_z` | Number | Unit world Z |

### `dta_statistics_antistasiServer`

Only when Antistasi Ultimate (`A3A_ultimate`) is present and `A3A_startupState == "completed"`.

Tags and fields are included only when the corresponding Antistasi globals exist.

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `rebel_name` | String | Rebel faction name |
| Tag | `rivals_name` | String | Rivals faction name |
| Tag | `occupiers_name` | String | Occupier faction name |
| Tag | `invaders_name` | String | Invader faction name |
| Tag | `civilian_name` | String | Civilian faction name |
| Field | `hr` | Number | Human resources (`server` var `hr`) |
| Field | `money` | Number | FIA resources (`resourcesFIA`) |
| Field | `commander` | String | `theBoss` name |
| Field | `rally_point_deployed` | Bool | Rally point placed |
| Field | `war_level` | Number | `tierWar` |
| Field | `rivals_level` | Number | `inactivityLevelRivals` |
| Field | `rivals_enabled` | Bool | Rivals enabled |
| Field | `rivals_discovered` | Bool | Rivals discovered |
| Field | `rivals_defeated` | Bool | Rivals defeated |
| Field | `occupiers_aggression_level` | Number | Occupier aggression level |
| Field | `occupiers_aggression_value` | Any | Occupier aggression value |
| Field | `occupiers_defeated` | Bool | Occupiers defeated |
| Field | `invaders_aggression_level` | Number | Invader aggression level |
| Field | `invaders_aggression_value` | Any | Invader aggression value |
| Field | `invaders_defeated` | Bool | Invaders defeated |

---

## Defined but not currently emitted

These handlers still exist and raise the events below, but they are **not registered** in postInit (client ACE paths were removed for server/host-only collection). Nothing emits them unless something else calls the functions.

### `dta_statistics_fired`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Shooter |
| Tag | `player_uid` | String | Shooter UID |
| Tag | `weapon` | String | Weapon classname |
| Tag | `muzzle` | String | Muzzle |
| Tag | `mode` | String | Fire mode |
| Tag | `ammo` | String | Ammo classname |
| Tag | `magazine` | String | Magazine classname |
| Field | `count` | Number | Always `1` |
| Field | `muzzle_velocity_x/y/z` | Number | Projectile velocity components |
| Field | `position_x/y/z` | Number | Shooter world position |

### `dta_statistics_firedVehicle`

Same numeric fields as `fired`, plus:

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `vehicle` | String | Vehicle classname |
| Tag | `turret` | Array | Turret path |
| Tag | (weapon/muzzle/mode/ammo/magazine) | String | As in `fired`, for the gunner |

Position is the **vehicle** position; player tags are the **gunner**.

### `dta_statistics_treated`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Caller (medic) |
| Tag | `player_uid` | String | Caller UID |
| Tag | `target_name` | String | Patient name |
| Tag | `target_uid` | String | Patient UID, or `"unknown"` |
| Tag | `body_part` | String | Treated body part |
| Field | `treatment` | String | Treatment id |
| Field | `used_item` | String | Item used |

### `dta_statistics_fingered`

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Pointing unit |
| Tag | `player_uid` | String | Unit UID |
| Field | `count` | Number | Always `1` |
| Field | `position_x/y/z` | Number | Pointed position (ASL from ACE) |

---

## Consuming events

Listen with CBA on the server:

```sqf
["dta_statistics_score", {
    params ["_tags", "_fields"];
    // _tags / _fields are arrays of [key, value]
}] call CBA_fnc_addEventHandler;
```

Connect / disconnect share `dta_statistics_connection`; branch on the `status` field.

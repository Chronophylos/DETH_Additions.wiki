# Statistics Reference

Telemetry from the `statistics` addon. Events are collected where they occur (clients for local ACE actions, server/host for mission and periodic metrics), then raised as CBA **server** events so a server-side bridge can store them.

## Pipeline

```
Client (ACE: fire / treat / point / Antistasi player)
  → build [tags, fields] payload (+ session_id)
  → CBA_fnc_serverEvent

Server / listen-host (connect, chat, score, CPS, session, kill, …)
  → build [tags, fields] payload (+ session_id)
  → CBA_fnc_serverEvent

[IFXMetrics](https://github.com/Chronophylos/IFXMetrics) on the server/host
  → cbaEventHandlers config maps each event → InfluxDB measurement
```

DETH Additions does **not** write to a database itself. It only emits CBA events in the IFXMetrics payload shape.

### IFXMetrics

[IFXMetrics](https://github.com/Chronophylos/IFXMetrics) is an Arma 3 addon + extension that listens for configured CBA server events and writes them to InfluxDB (for Grafana, etc.).

Each DETH statistics event argument is:

```sqf
[
    [ /* tags: key/value pairs (dimensions) */ ],
    [ /* fields: key/value pairs (values) */ ]
]
```

Map events in `ifxmetrics.config.json` under `cbaEventHandlers`. Example for one measurement:

```json
"cbaEventHandlers": {
  "dta_statistics_score": {
    "eventName": "dta_statistics_score",
    "description": "Per-player score snapshot",
    "enabled": true,
    "bucket": "deth_statistics",
    "measurement": "score"
  }
}
```

Repeat an entry per `dta_statistics_*` event you want stored. See the [IFXMetrics README](https://github.com/Chronophylos/IFXMetrics) for Influx setup and the full config schema.

Event names use the `dta_statistics_` prefix (from `QGVAR(...)`).

| CBA event | Where collected | Cadence / trigger | Notes |
| --- | --- | --- | --- |
| `dta_statistics_session` | Server/host | Every ~10s (PFH) | Heartbeat for the mission session |
| `dta_statistics_connection` | Server/host | Player connect / disconnect | Shared event; see `status` field |
| `dta_statistics_chat` | Server/host | `HandleChatMessage` | Empty / invalid messages skipped |
| `dta_statistics_score` | Server/host | Every ~10s (PFH) | One event per connected player |
| `dta_statistics_cps` | Server/host | ~1s | Server script cycles-per-second estimate |
| `dta_statistics_killed` | Server/host | Unit killed (XEH) | Only when killer is a player |
| `dta_statistics_respawned` | Server/host | Player respawn (XEH) | Players only |
| `dta_statistics_unconscious` | Server/host | `ace_unconscious` | Players only |
| `dta_statistics_antistasiServer` | Server/host | Every ~10s (PFH) | Only if Antistasi Ultimate is loaded and startup completed |
| `dta_statistics_antistasiPlayer` | Clients (`hasInterface`) | Every ~10s (PFH) | Local player only; Antistasi Ultimate required |
| `dta_statistics_fired` | Clients (`hasInterface`) | `ace_firedPlayer` | Local player weapon fire |
| `dta_statistics_firedVehicle` | Clients (`hasInterface`) | `ace_firedPlayerVehicle` | Local player vehicle/turret fire |
| `dta_statistics_treated` | Clients (`hasInterface`) | `ace_treatmentSucceded` | Local medic treatments |
| `dta_statistics_fingered` | Clients (`hasInterface`) | `ace_finger_fingered` | Local ACE pointing |

## Common tags

Most events include:

| Tag | Type | Description |
| --- | --- | --- |
| `session_id` | Number | `hashValue systemTime` created on server/host at postInit and `publicVariable`d to clients |
| `campaign_id` | String | Antistasi campaign ID (`A3A_saveTarget` index 1). Stable across save/load, so sessions of the same campaign share it |
| `campaign_name` | String | Name the Antistasi save was created with (`A3A_saveData get "name"`) |
| `player_name` | String | Player display name (when applicable) |
| `player_uid` | String | Steam / player UID (when applicable) |

`session_id` identifies one run of the mission; `campaign_id` identifies the campaign
across runs. Both campaign tags are resolved on the server once Antistasi startup
completes and `publicVariable`d to clients. They are **omitted entirely** when empty —
without Antistasi loaded, or when the save was created without a name — rather than
sent as blank tags.

---

## Active measurements

Every measurement carries the common tags above. The tables repeat `session_id` for
readability but leave out `campaign_id` / `campaign_name`, which are added to all of them
whenever they are known.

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

Skipped when `getPlayerScores` returns an empty array (other players still emit).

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

### `dta_statistics_antistasiPlayer`

Only when Antistasi Ultimate is present and startup completed. Each client samples **local** `ACE_player` (money / AFK vars are not assumed global).

| Kind | Key | Type | Description |
| --- | --- | --- | --- |
| Tag | `session_id` | Number | Current session |
| Tag | `player_name` | String | Local player |
| Tag | `player_uid` | String | Player UID |
| Field | `rank_name` | String | Unit rank |
| Field | `rank_index` | Number | From `A3A_fnc_numericRank` |
| Field | `is_undercover` | Bool | Captive and not incapacitated |
| Field | `money` | Number | `moneyX` when present |
| Field | `is_afk` | Bool | `isAFK` when present |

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

## Consuming without IFXMetrics

You can also listen with CBA on the server:

```sqf
["dta_statistics_score", {
    params ["_tags", "_fields"];
    // _tags / _fields are arrays of [key, value]
}] call CBA_fnc_addEventHandler;
```

Connect / disconnect share `dta_statistics_connection`; branch on the `status` field.

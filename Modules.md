# Modules Reference

Eden Editor modules provided by DETH Additions.

## Loadout

| Module | Purpose |
| --- | --- |
| Create Loadout | Capture a preset unit's loadout (`getUnitLoadout`) |
| Apply Loadout | Apply a synced Create Loadout to synced units on mission start / respawn |

See [Loadout System](Loadout.md) for setup steps.

## Utils

| Module | Purpose |
| --- | --- |
| Oneway Teleporter | ACE self-interaction teleport from a source to a synced target |

Place a source and target, sync source → target. Players use ACE self-interaction near the source.

## Spawner

| Module | Purpose |
| --- | --- |
| Spawn Enemy | Wrapper around `BIS_fnc_spawnEnemy` with wave interval, size, side, and init code |

Configure attributes on the module in Eden, then place it where enemies should spawn.

## Related (non-module)

These addons are not Eden modules:

- **Flags** — ACE vehicle interaction for flags and textures (CBA settings)
- **Uncon Chat** — chat behavior while unconscious
- **Statistics** — telemetry events for [IFXMetrics](https://github.com/Chronophylos/IFXMetrics) / InfluxDB (clients collect ACE actions; server/host collects mission metrics). See [Statistics Reference](Statistics.md).

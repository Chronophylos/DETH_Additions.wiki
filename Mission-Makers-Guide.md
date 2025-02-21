# Mission Maker's Guide

This guide will help you understand and utilize all the features of DETH Additions in your missions.

## 🎯 Mission Setup Features

### Loadout System

The loadout system allows you to create and apply predefined loadouts to units in your mission.

#### Quick Start

1. Create a unit and customize its equipment as desired
2. Place the "Create Loadout" module
3. Sync the unit to the module
4. Place an "Apply Loadout" module
5. Sync it to the "Create Loadout" module
6. Sync any units that should receive this loadout to the "Apply Loadout" module

For detailed information, see the [Loadout System Documentation](Loadout.md).

### Oneway Teleporter

Perfect for mission staging areas, this feature allows quick unit transportation.

#### Setup Steps

1. Place a "DETH Teleporter Source" module where units will teleport from
2. Place a "DETH Teleporter Target" module at the destination
3. Sync the source to the target module
4. Players can now use ACE self-interaction to teleport

## 🎲 Enemy Spawning System

The enemy spawning system provides an enhanced wrapper for BIS_fnc_spawnEnemy with additional features.

### Usage

1. Place the "DETH Spawn Enemy" module
2. Configure the following parameters:
   - Unit Type (e.g., "O_Soldier_F")
   - Spawn Position
   - Behavior Settings
   - Group Size
3. The module will handle spawning and AI behavior

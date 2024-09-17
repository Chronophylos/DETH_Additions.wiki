# Loadout Addon

The **Loadout** Addon adds Modules for creating and applying loadouts to players.

## CONTENT

1. MODULES
    1. Create Loadout
    2. Apply Loadout

## MODULES

Explanation and description of all Modules in the Loadout Addon.

### Create Loadout

Load the synched Units Loadout and remove the Unit.

The Modules uses `getUnitLoadout` to get the Loadout from the 'preset' Unit.

> [!NOTE]  
> If you synch more Units only the first Unit placed will get used.

#### USAGE

1. Create a Unit and dress it up how you like
2. Place the *Create Loadout* Module
3. Synch the Unit to the Module

### Apply Loadout

Apply the Loadout from a synched *Create Loadout* Module to any number of Units.

The Module uses `setUnitLoadout` to apply the loadout at *Init* and when a synched Unit respawns.

#### USAGE

1. Place and Setup a *Create Loadout* Module
2. Place the *Apply Loadout* Module
3. Synch the *Apply Loadout* Module to the *Create Loadout*
4. Place one or more Units and synch them to the *Apply Loadout* Module

#### EXAMPLE

```mermaid
graph LR;
    preset[Preset Unit]
    player1[Player 1]
    player2[Player 2]
    createLoadout[Create Loadout]
    applyLoadout[Apply Loadout]
    preset --- createLoadout
    createLoadout --- applyLoadout
    applyLoadout --- player1
    applyLoadout --- player2
```
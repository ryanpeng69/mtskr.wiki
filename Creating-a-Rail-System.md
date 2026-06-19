# Creating a Rail System

## Rail Nodes

Rail nodes are used to connect rails. 

Unlike other items and blocks, **Rail Node** is a normal stone button with name and lore, you may get it directly from the creative tab or from MTskR items GUI.

For the rail system to function properly, the stone button **must be placed facing up**.

Once your rail nodes are placed, you can begin using rail connectors to link them.

## Rail Types

Before connecting your nodes, you should understand the different types of rail connectors and plan your route.

Currently, there are 4 types of rails: normal, siding, platform, and turnback.

### Normal Rails

Normal rails are used to move trains between sidings and platforms. They can be created using `one-way` or `double-way` rail connectors.

#### One-Way Rail Connectors

The one-way rail connector creates a directional rail from the first selected location to the second.

* **Example:** If you select a rail node at `0,0,0` as the first location and a node at `0,0,5` as the second, a normal rail is created running from `0,0,0` to `0,0,5`. Trains can only travel in one direction.

This rail is useful for controlling traffic flow, preventing head-on train collisions, and setting up parallel track systems.
While you can manually create a two-way track by stacking two one-way connectors in opposite directions, using a double-way rail connector is much faster.

#### Double-Way Rail Connectors

The main difference between a double-way rail connector and a one-way connector is that it automatically creates normal tracks for both directions.

* **Example:** Using the same nodes at `0,0,0` and `0,0,5`, this connector will create a track from `0,0,0` to `0,0,5` and a track from `0,0,5` to `0,0,0`.

This connector is useful when you want a train to travel back and forth along the exact same route.

### Siding Rails

Siding rails are used to spawn and start trains.

#### Siding Rail Connectors
When connecting siding rail, it will create a siding rail from loc1 to loc2 and a normal rail from loc2 to loc1. The normal rail will be useful when your trains go out and back at the same side of a siding.

#### Siding Configuration
Once a siding rail is placed, sneak right click the start node (loc1) of the siding with a **brush** to edit it:
* **Train Model:** Choose the train for the siding.
* **Route:** Select a route made with a route creator.
* **Takeoff Interval (Schedule):** The delay for how often a train will depart from the siding along its route. The train will not start if this value is 0.

### Platform Rails

Platforms rails are the place for your trains to stop and pickup passengers.

#### Platform Rail Connectors

The platform rail connector will create a one-way platform from loc1 to loc2. 

#### Platform Configuration
Using the same method as editing sidings, platforms have the following configuration:

* **Station Name:** Sets the display name for the station platform.
* **Station Color:** Sets the hex color code of the station, will be used on name.
* **Stop Time:** Configures how long a train will hold its doors open at this platform before continuing its route. This value must be between 5 and 60 seconds.

### Turnback Rails

Turnback rails allow trains to travel in both directions like normal rails or turn their direction and go back.

* **Example:** If you connect the rail node at `0,0,0` to the node at `0,0,5`, the train can move from `0,0,0` to `0,0,5`, or from `0,0,5` to `0,0,0`. It can also change the train's direction (`0,0,0` → `0,0,5` → `0,0,0` or `0,0,5` → `0,0,0` → `0,0,5`).

This connector is useful for terminal platforms or other places where train needs to change its direction of travel without a "U".
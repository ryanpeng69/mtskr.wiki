# Creating a Rail System

## Rail Nodes

Rail nodes are used to connect rails and are essential for building any rail system. 

Unlike other items and blocks, a **Rail Node** is a normal stone button with name and lore, you may get it directly from the creative tab or from MTskR items GUI . However, for the rail system to function properly, the stone button **must be placed facing up**.

Once your rail nodes are placed, you can begin using rail connectors to link them.

## Rail Types

Before connecting your nodes, you should understand the different types of rail connectors to plan your route effectively. 

Currently, there are 4 types of rails: normal, siding, platform, and turnback.

### Normal Rails

Normal rails are used to move trains between sidings and platforms. They can be created using `one-way` or `double-way` rail connectors.

#### One-Way Rail Connectors

The one-way rail connector creates a directional rail from the first selected location to the second.

* **Example:** If you select a rail node at `0,0,0` as the first location and a node at `0,0,5` as the second, a normal rail is created running from `0,0,0` to `0,0,5`. Trains can only travel in one direction.

This tool is useful for controlling traffic flow, preventing head-on train collisions, and setting up parallel track systems. While you can manually create a two-way track by stacking two one-way connectors in opposite directions, using a double-way rail connector is much faster.

#### Double-Way Rail Connectors

The main difference between a double-way rail connector and a one-way connector is that it automatically creates normal tracks for both directions.

* **Example:** Using the same nodes at `0,0,0` and `0,0,5`, this connector will create a track from `0,0,0` to `0,0,5` and a track from `0,0,5` to `0,0,0`.

This connector is useful when you want a train to travel back and forth along the exact same route.

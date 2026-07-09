# A. Learning about items

## Rail Nodes

`Rail nodes` are used to connect rails.

Unlike other items and blocks, `Rail Node` is just a normal stone button with name and lore, you may get it directly from the creative tab or from `MTskR items GUI`.

For the rail system to function properly, `rail nodes` **must be placed facing up**.

Once your `rail nodes` are placed, you can begin using `rail connectors` to link them.

## Rail Types

Before connecting your nodes, you should understand the different types of `rail connectors` and plan your route.

Currently, there are 4 types of rails: `normal`, `siding`, `platform`, and `turnback`.

### Normal Rails

`Normal rails` are used to move trains between `sidings` and `platforms`. They can be created using `one-way` or `double-way` rail connectors.

#### One-Way Rail Connectors

The `one-way rail connector` creates a directional rail from the first selected location to the second.

* **Example:** If you select a rail node at `0,0,0` as the first location and a node at `0,0,5` as the second, a `normal rail` is created running from `0,0,0` to `0,0,5`. Trains can only travel in one direction.

This rail is useful for controlling traffic flow, preventing head-on train collisions, and setting up parallel track systems.
While you can manually create a double-way track by stacking two `one-way connectors` in opposite directions, using a `double-way rail connector` is more efficient.

#### Double-Way Rail Connectors

The main difference between a `double-way rail connector` and a `one-way connector` is that it automatically creates normal tracks for both directions.

* **Example:** Using the same nodes at `0,0,0` and `0,0,5`, this connector will create a track from `0,0,0` to `0,0,5` and a track from `0,0,5` to `0,0,0`.

This connector is useful when you want a train to travel back and forth along the exact same route.

### Siding Rails

`Siding rails` are used to spawn and start trains.

#### Siding Rail Connectors

When connecting siding rail, it will create a `siding rail` from loc1 to loc2 and a `normal rail` from loc2 to loc1, allowing the train to enter from both directions.

#### Siding Configuration

Once the `siding` is placed, sneak right click the start node (loc1) of the siding with a `brush` to edit it:

* **Train Model:** Choose the train for the siding.
* **Route:** Select a route made with a route creator.
* **Depature Interval (Schedule):** The delay for how often a train will depart from the siding along its route. The train will not start if this value is 0.

### Platform Rails

`Platforms rails` are the place for your trains to stop and pickup passengers.

#### Platform Rail Connectors

The `platform rail connector` will create a **one-way** platform from loc1 to loc2.

#### Platform Configuration

Using the same method as editing `sidings`, `platforms` have the following configuration:

* **Platform Name:** The name used to identify the platform. This does not affect the system, however, it should be informative. This will be used for terminals.
* **Stop Time:** Configures how long a train will hold its doors open at this platform before continuing its route. This value must be **between 5 and 60 seconds**.

### Turnback Rails

`Turnback rails` allow trains to travel in both directions like normal rails or turn their direction and go back.

* **Example:** If you connect the `rail node` at `0,0,0` to the one at `0,0,5`, the train can move from `0,0,0` to `0,0,5`, or from `0,0,5` to `0,0,0`. It can also change the train's direction (`0,0,0` → `0,0,5` → `0,0,0` or `0,0,5` → `0,0,0` → `0,0,5`).

This connector is useful for terminal platforms or other places where train needs to change its direction without a "U".

# B. Creating a Rail System

## 1. Create Sidings

1. Place a rail node.

2. Place another one on the same x or z. Make sure the length is not smaller than the train length. Recommend more than 10 blocks.

3. Connect these 2 nodes with a `Siding Rail Connector`. The train will move away the siding from the second node you clicked, meaning the directions of the siding is the direction of the train.

## 2. Create Platforms

1. Choose a place you want the train to stop at.

2. Create a `platform rail` using a `Platform Rail Connector` just as creating sidings. Platforms are **one direction**, you have to stack the rail from another direction to allow trains from another side.

3. Add as much platforms around the world as you want.

## 3. Connecting Rails

1. Use the normal rail connectors to connect your sidings to the platforms. Make sure the rail can lead the train back to the siding.

2. Take out a `Route Creator`.

3. Click on must have nodes of `out bound` route for your train, the trains for this route will pass these nodes. More nodes will be calculated when the route is loaded by a siding. You don't have to select every nodes, but it will improve the calculation when you have a complex system.

4. Sneak right click with the same route creator, it will open a dialog to create route.

5. Write a name that ends with `||out` or `.out`, this specify the bound.

6. Click `Create`.

7. Run `/mtskr route` to view created routes and memorize the id of the route you just created. It should be `1` if it is your first route.

8. Select the must have nodes of `in bound` route for your train.

9. Create another route using the name `#<id>||in` or `#<id>.in`. Replace `<id>` with the one you got from step 7.

## 4. Modifing Sidings

1. Take a `MTskR Brush`.

2. Sneak click on the first node of the siding to open dialog. (The node that you clicked first to create the siding.)

3. The schedule decides how many seconds the train will depart again. You can modify it if you want, click `update' when you are done editing the name or schedule.

4. Select the train for the siding. If you don't have any trains, do `/mtskr model download` or visit [the web](https://mtskr.up.railway.app/models) to download one.

5. Select the route you just created in `Select Route`.

6. Click on `Refresh Route`, it will calculate the path passing all mentioned nodes and back to the siding. Trains will start moving.

Enjoy your journey, have fun! _- RyanPeng69 2026/7/9_

Ask for more help in [Discord](https://discord.gg/kSSmEyVSRR).
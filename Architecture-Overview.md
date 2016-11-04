Using an example game setup, let's discuss the primary pieces of Legend of the Green Dragon, Daenerys Edition's core code. 

## An Example Realm

For the purposes of this overview, let's talk about a realm (or world) centered around a simplified [Lonely Mountain](https://en.wikipedia.org/wiki/Lonely_Mountain) from JRR Tolkien's The Hobbit. See the diagram below representing the places, or Scenes as we call them, where the user can go in this world:

![Lonely Mountain Scenes](https://github.com/lotgd/design/blob/master/wiki/lonely-mountain.png)

Some notes about gameplay in this realm:

* In the Forges, the user can buy weapons and armor for her battles in the forest.
* The traveling elves are not always visiting the throne room, and so may not be available every time the user visits.
* In Mirkwood, the user can find and fight beasts, for experience and gold.

Realms have scenes. Each scene has a description and a set of actions the user can take from that scene. Read more about Scenes.

## The Game Object

Throughout the code, you'll frequently encounter the [`Game`](https://github.com/lotgd/core/blob/master/src/Game.php) object.

## Scenes and Navigation

To the user, a scene has a description and a navigation menu. For example, the Lonely Mountain scene might have the following data:

* Description: "A cavernous interior opens before your eyes, filled with massive pillars of stone. You hear distant hammering and dwarves scurry this way and that."
* Navigation Menu
  * (T)hrone Room
  * (F)orges
  * Exit to (M)irkwood

While the user sees these two parts of a scene, the database representation has, among other things, connections to other scenes, in a parent/child relationship.

## Core and Crate

The core contains the main game loop, and basic classes required for a functioning game, like `Character` and `Scene`.

The crate provides for how the game is presented to the world. Responsible for showing the scenes to the user, collecting their navigation actions and passing that to the core's game loop.
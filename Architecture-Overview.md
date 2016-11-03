## An Example Realm

For the purposes of this overview, let's talk about a realm (or world) centered around a simplified [Lonely Mountain](https://en.wikipedia.org/wiki/Lonely_Mountain) from JRR Tolkien's The Hobbit. See the diagram below representing the places, or Scenes as we call them, where the user can go in this world:

![Lonely Mountain Scenes](https://github.com/lotgd/design/blob/master/wiki/lonely-mountain.png)

Some notes about gameplay in this realm:

* In the Forges, the user can buy weapons and armor for her battles in the forest.
* The traveling elves are not always visiting the throne room, and so may not be available every time the user visits.
* In Mirkwood, the user can find and fight beasts, for experience and gold.

Realms have scenes. Each scene has a description and a set of actions the user can take from that scene. Read more about Scenes.

## Core and Crate

The core contains the main game loop, and basic classes required for a functioning game, like `Character` and `Scene`.

The crate provides for how the game is presented to the world. Responsible for showing the scenes to the user, collecting their navigation actions and passing that to the core's game loop.
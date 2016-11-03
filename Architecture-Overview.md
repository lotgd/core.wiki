# The Realm

Realms have scenes. Each scene has a description and a set of actions the user can take from that scene. Read more about Scenes.

# Core and Crate

The core contains the main game loop, and basic classes required for a functioning game, like `Character` and `Scene`.

The crate provides for how the game is presented to the world. Responsible for showing the scenes to the user, collecting their navigation actions and passing that to the core's game loop.
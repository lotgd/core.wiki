Using an example game setup, let's discuss the primary pieces of Legend of the Green Dragon, Daenerys Edition's core code. 

## Key Concepts

First, let's cover some concepts you'll encounter as you read through this documentation.

### Core and Crate

A full, playable installation of a Daenerys game has a number of parts. The _core_ contains the main game loop, basic classes required for a functioning game, like `Character` and `Scene`, and module management code. Unlike the original LotGD codebase, it contains no module code. It also has no UI, so no way to actually play the game; it is strictly an API for developers to build upon. The code in this repo is the core code, hence the name :)

In conjunction with the core code, a Daenerys install has a _crate_, which wraps the core code and is responsible for how the game is presented to the world, that is showing the game scenes to the user, collecting their navigation actions and passing that to the core's game loop. A simple crate might be a command line app that prints scene descriptions to the console and collects keyboard input, or a web app which presents HTML pages.

In practice, there might be additional layers. For example, the official Daenerys server wraps the core in a GraphQL API crate, but that is still not a playable UI. Our setup then relies on a _client_ that reads/writes to the GraphQL interface. We have web and native mobile client implementations cooking.

We chose this separation of responsibilities to provide more flexibility in how LotGD apps can be built and to support many different UI paradigms, from command line to web to native mobile. This design also helps insulate the infrequently changing core code from rapidly evolving (and possibly diverging) UI code.

### The Game Object

Throughout the code, you'll frequently encounter the [`Game`](https://github.com/lotgd/core/blob/master/src/Game.php) class, often with instance called `$g`. `Game` provides access to the database, instances of controllers, and support for the game loop. Pretty much all operations go through the `Game` instance.

## An Example Realm

For the purposes of this overview, let's talk about a realm (or world) centered around a simplified representation of the [Lonely Mountain](https://en.wikipedia.org/wiki/Lonely_Mountain) from JRR Tolkien's The Hobbit. See the diagram below representing the places, or _scenes_ as we call them, where the user can go in this world:

![Lonely Mountain Scenes](https://github.com/lotgd/design/blob/master/wiki/lonely-mountain.png)

Some notes about gameplay in this realm:

* In the Forges, the user can buy weapons and armor for her battles in the forest.
* The traveling elves are not always visiting the throne room, and so may not be available every time the user visits.
* In Mirkwood, the user can find and fight beasts, for experience and gold.

## Scenes and Navigation

Every location the user can visit in the game, and even every "screen" displayed, has a corresponding [`Scene`](https://github.com/lotgd/core/blob/master/src/Models/Scene.php) model in the database. The basic data about a scene is stored in this model, like a description to display to the user and the connections to nearby scenes. We chose this data-driven approach to organizing scene data to allow game administrators to create, move and modify scenes in their realm without making code modifications. Imagine a module that provides a generic "Inn" scene. Once installed, the game admin can create any number of instances of this Inn scene by making copies and connecting copies to each one of their villages, making appropriate text changes along the way.

Note that when we say every "screen" needs a corresponding `Scene` model, we mean not only physical locations, like the Forges, but also "logical" locations, like the buying or selling screens within the Forges. Again, storing the text inside the database allows for easy customization of these scenes without code modifications.

To the user, a scene has a description and a navigation menu. For example, the Lonely Mountain scene might have the following:

* Description: "A cavernous interior opens before your eyes, filled with massive pillars of stone. You hear distant hammering and dwarves scurry this way and that."
* Navigation Menu:
  * (T)hrone Room
  * (F)orges
  * Exit to (M)irkwood

While the user sees these parts of a scene, the database representation has additional items, like connections to other scenes in parent/child relationships.

### Constructing a Viewpoint

When a user visits a location in the game, the corresponding `Scene` object's description, list of children and parents, etc. are fetched from the database. The navigation menu is then generated from the list of children and parents. The resulting data is stored in the database as a `Viewpoint`, representing one user's visit to a scene. Module code can modify this description or navigation menu (or any other part of the `Viewpoint`) when the `Scene` is created (see how we implement the Visiting Elves below). However, once generated, the `Viewpoint` is fixed for that user's visit to the scene. Get the current user's viewpoint via `$g->getViewpoint()`.

### Navigation

Items in the navigation menu are called `Action`s and are grouped into `ActionGroup`s. Every `Viewpoint` has an `ActionGroup` with the ID `ActionGroup::DefaultGroup`.

## Dynamic Game Elements and Modules


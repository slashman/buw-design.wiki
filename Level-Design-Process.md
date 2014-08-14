This document is currently a DRAFT, please feel free to suggest changes.

This document is evolving constantly, based in our experiences developing the project.

We are working with the first dungeon, [Covetous](Dungeon Themes, Covetous), to polish the process.

## Team Structure
Several roles are involved in the level design process:

* [General Designer](General Designer)
* [Main Programmer](Main Programmer)
* Level Designer
* Pixel Artist

The details for the responsibilities for each role are defined in the following sections.

## Phase 1 - Dungeon layout
Before diving into the details of designing the level layout, high level definitions are made to define the subtheme for each level, and how the different levels interact.

The [general themes for each dungeon](Dungeon Themes) are derived from the description of the original dungeons of Ultima IV, and detailed by the general designer with contributions from the level designers.

The dungeon layout includes:
* The subtheme for each one of the 8 levels of the dungeon
* The base list of enemies available for each level
* The base list of terrains, walls and ceilings, available for the detailed level designs.

The level designers build upon these definitions to design each individual level.

## Phase 2 - Level Ideation
A level should play along its subtheme, as defined in the dungeon layout it belongs to. Modifications to the level theme are completely possible and should be discussed with the general designer.

The ideation phase consists on defining the layout of the level, as well as the environments it will contain. It also includes wrapping the physical map around the quests, placing advancement barriers where required.

Levels maps are a maximum of 192x192 meters long. 

Special features/traps for the level are welcome and should be discussed with the general designer and the programmer, to define if they fit the player experience and if they are doable technically.

Since the layout will later be mapped to a 64x64 tiles grid with certain constraints, you might want to keep these in mind in order to avoid designing levels that are too hard to fit into the engine. (Check Phase 3 section).

Level ideation delivers a freeform map of the level including the description of its environments as well as the locations for enemies and items, and the description of its special features and puzzles.

## Phase 3 - Technical Design
In this phase, the Level Designer proceeds to transform the level ideation into assets that can be readily used by the main programmer.

The main task consists on mapping the dungeon layout as a three layers 64x64 tiles map. For this we are going to be using [Tiled](www.mapeditor.org). The layers are:
* Ground layer
* Walls layer
* Ceiling layer

A special tileset is used to define the map layers; it consists on:
* Wall tiles: 8 different colors including diagonal variations; each color is mapped to a wall type, as defined on the level ideation.
* Ground tiles: 8 different colors, marked as G
* Ceiling tiles: 4 different colors, marked as C

There's a maximum of 8 different kinds of terrain, 8 wall types and 4 ceiling types that can be used for each level; this includes terrains from the base list as well as special terrains defined for the level. The level designer selects the tile combinations to represent the environments he ideated on Phase 2.

## Phase 4 - Assets creation
If there was a consensus for creating new terrain types, it will prompt work for the Pixel Artist to create them.

## Phase 5 - Integration
In this phase, the design assets are transformed into the engine format and fed into the current game. This is done using the development toolset.
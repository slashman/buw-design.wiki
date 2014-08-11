# General Parameters for Level Design

This document is currently a DRAFT, please feel free to suggest changes.

## Team Structure
Several roles are involved in the level design process:

* [General Designer](General Designer)
* [Main Programmer](Main Programmer)
* Level Designer
* Pixel Artist

The details for the responsibilities for each role are defined in the following sections.

## Phase 1 - Dungeon layout
Before diving into the details of designing the level layout, high level definitions are made to define the detailed theme for each level, and how the different levels interact.

The [general themes for each dungeon](Dungeon Themes) are derived from the description of the original dungeons of Ultima IV, and detailed by the general designer.

The dungeon layout includes:
* The subtheme for each one of the 8 levels of the dungeon
* The base list of enemies available for each level
* The base list of terrains, walls and ceilings, available for the detailed level designs.

## Phase 2 - Level Ideation
A level should play along its theme, as defined in the dungeon layout it belongs to. Modifications to the level theme are completely possible and should be discussed with the general designer.

Levels maps are a maximum of 192x192 meters long. 

When defining the map you can think on different ground terrains as well as different type of walls and ceiling. There's a maximum of 8 different kinds of terrain, 8 wall types and 4 ceiling types that can be used for each level; this includes terrains from the base list as well as special terrains defined for the level.

Special features of the level are welcome and should be discussed with the general designer and the programmer, to define if they fit the player experience and if they are doable technically.

Since the layout will later be mapped to a 64x64 tiles grid with certain constraints, you might want to keep these in mind in order to avoid designing levels that are too hard to fit into the engine.

Level ideation should include the following:
* The map of the level
* Locations for enemies and items
* Descriptions of the terrains 
* Descriptions of special features and puzzles

The results of the Phase 1 for a dungeon level is a freeform document, which should include a drawing for the dungeon layout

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


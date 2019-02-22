## Document Purpose
The purpose of this document is to outline the architecture of our project and specify all links between the various project systems. By doing this, we can figure out any system flaws and connection issues between the subsystems. This document will be updated throughout the semester as our design needs to be configured to meet project standards.
## Project Purpose
The aim of our project is to create a fast-paced, movement-oriented, first-person shooter. It will have a network supporting up to eight players playing simultaneously with minimal network lag. We will be building our own levels from scratch, each based on a different theme. We will provide different character loadouts, each with unique movement abilities. These allow players to choose and customize their gameplay experience. 
## System Architecture
![Image Not Found](https://github.com/t3collett/CS428UnrealFPS/blob/master/Content/Misc/Unreal%20FPS%20Architecture.png)
## Divisions
### Gameplay Team
* Responsible for character animations, visuals, movement, abilities, weapons, collisions, inputs
### Network Team
* Responsible for assigning player controllers to all clients, and multiplayer interaction
### Design and Level Team
* Responsible for designing and implementing the level
## Game Design Principles
Unreal FPS separates itself form the conventional first-person shooters by not being solely based on weapons and who sees each other first, but introduces a new dynamic by providing abilities which allow for many movement choices. This approach adds a new twist to an old classic, giving it a more fast-paced and chaotic experience.
## Technology Used
This project is entirely based in Unreal Engine 4. We will mainly be using blueprint design but will also use C++ classes when implementing gameplay.
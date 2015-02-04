**Team Name**: plastic-ocean

**Leader Name**: Keith Hamm

**Team Members**: Steven Warren, Benjamin Barnes, David Wenzel

**Game Name**: Gauntmore

**Project Description**:

Gauntmore will be a 2D, top down, hack-and-slash, real-time, roguelike, with procedural tile-based map generation, and permanent death. Gauntmore will sit firmly in the genre defined by classic games like Gauntlet. The player will move through a castle with randomly generated maze-like rooms full of monsters. Player characters and monsters will have basic stats like attack, defense, and hit points that are used in a real-time, hack-and-slash, button mashing combat system. Throughout the dungeon will be chests with healing potions or gold. Monsters will use a pathfinding system so they seek out and attempt to attack the player at every turn. When a monster is killed it will drop either a potion or more gold. Gold retrieved during play will be displayed on the screen. The ever increasing gold count, dropping health, waves of monsters, and the threat of permanent death should create an intense, but enjoyable game.

We will coordinate using online communication methods such as Hipchat, email, and with SMS. We will meet in person regularly to combine code and test. We will use Github for code hosting and to host our design documents.

**Timeline**:

_Week 1 (2/3-2/7)_: Learn the libraries, create the high level overview plan, decide classes, design the interfaces, and divide the tasks.

_Week 2 (2/8-2/14)_: Find sprites, move a sprite around a virtual space with collision detection, and basic room design. This will be the week we decide on a real-time vs turn-based game. Play testing will be conducted after every major update. If it looks like we can complete these tasks and still have more time we will pull tasks forward from Week 3.

_Week 3 (2/15-2/21)_: Add monsters and pathfinding. Add inanimate objects like chests, gold, and potions. Add the combat system and do more play testing. Begin work on integrating our existing maze generation code from Assignment 3 into the game.

_Week 4 (2/22-2/28)_: Finalize level design, monsters, inanimate objects, and begin discussion about the presentation. More play testing.

_Week 5/6 (3/1-3/11)_: More play testing, finalize and present the presentation. Do any final tweaking before the due date.

**Implementation approach**:

C++ and Oxygine, the 2D C++ game framework (http://oxygine.org/)

**Risk-management**:

Real-time may end up being too complicated to handle. The second week, after we better understand the game engine, we make the final decision. If real-time doesn't seem possible we’ll rework the code to be turn-based.

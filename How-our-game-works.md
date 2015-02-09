### entry_point

##### (entry_point) main
Calls run. 

##### (entry_point) run
Does several different jobs. It manages memory to prevent memory leaks. It initializes a variable called desc that is used to set the window size and is then passed into the oxygine-framework that actually creates the window. It creates the Stage on which the window looks. Once we make larger levels that don't fit in an a window (or in the full screen view once we implement that), our Stage will handle all of that. It calls gauntmore_preinit and gauntmore_init that creates an instance of our Game class. It holds the while loop that repeatedly calls the mainloop method. After the game is exited it destroys, releases, or frees all the objects the game has created, again managing memory.

##### (entry_point) mainloop
Calls gauntmore_update that can handle global updates to the game. It calls the update and render methods for all Actors (these actors are created in Unit::init). It checks for and handles exiting the game.


### gauntmore
This holds the global preinit, init, update, and destroy methods used by entry_point.


### Game
This class is the game.

##### Game::init
Stores a copy of the stage size. It renders the map and creates the tile 2D vector of rectangles used to detect collisions. It creates the Player and will also create all of our Creatures, Things, and any other Actors we decide to add. It creates the KeyboardInput.

##### Game::detectCollision
Detects collisions using rectangles.

##### Game::doUpdate
This is a virtual overwritten method of its parent class Actor. It is called during entry_point's mainloop. It runs through the list of units stored in Game, calls their update methods, and checks if they are dead.

##### Game::getMap, Game::getTiles, Game::getMove, Game::pushUnit
Getters and setters for protected variables.

##### Game::_renderMap, Game::_createTiles
Renders the map and creates the tiles 2D vector of rectangles described above.


### Unit
The is the parent class for everything in the game that is not the game itself or the input handler.

##### Unit::init
Takes a position and a pointer to the game. It creates a new Actor called _view, attaches it to the game, and sets it to the given position. It uses game's pushUnit to add itself to game's units list. Then it calls the overloaded _init method used by children of Unit to initialize their sprite and whatever else they do that is unique to their class.

##### Unit::setPosition, Unit::getPosition
Sets and gets the position of the unit.

##### Unit::update
This virtual method calls the overloaded _update method for all children passing the UpdateState they can use to get information about what is happening. This our games Visitor pattern implementation.


### Player, Creature, and eventually Thing
These classes extend Unit. Handling their own stats, initializing their sprite and attaching it to the game via their Unit's _view variable.


### KeyboardInput
Handles all keyboard input. Currently only works with w, a, s, d, and the arrow keys to handle movement.


### res
This connects our game to its resources using oxygine's xml-based system for organizing images. It is used by children of Unit to fetch the image when they initialize their sprite.


### tmx
This folder contains the source code for the two libraries (tinyxml2 and tmxparser) the game is using to parse the tmx files that are used to represent the map.
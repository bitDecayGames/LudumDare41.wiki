
# Vocab:

**Tick** = A single cycle of the game logic. One tick represents one sequence of players submitting their card selections and the game server calculating the result of each player's selection.

**Action** = a logical representation of an event in the game (the smallest unit of event that happens in game) which is marked as complete when the animation finishes

**Step** = a list of actions that are executed in parallel which is marked as completed when all of its actions are completed

**Step Sequence** = a list of steps that happen in a specific front to back order with a slight delay between each step and waits for each step to complete before moving to the next step

**Game State** = the complete state of the game at any given time (positions of players, game board, all other actors) a game state should never enter an invalid state (two players occupying the same space). A state must meet the qualifications of not requiring any other information to proceed with playing the game forward from that point. As in, storing the individual game states after each turn would allow you to start the game at any of those states and begin playing from that point forward (think chess board state)

**Sanitized Game State** = a subset of information of a Game State that is targeted at a specific user

**Valid Input** = a card that is allowed to be selected by the player

**Input** = a card that has been selected by the player

**Unprocessed Turn** = exists on server after inputs are received from all clients

**Processed Turn** = sent from server to client that contains a start state, an end state, a step sequence, and a list of valid inputs 

**Tile** = a single location on a game board that consists of a type and a set of location coordinates

**Game Board** = a width and a height and a list of Tiles, a game board should not be allowed to be in an invalid state (two tiles on the same coordinate)

**Card** = a single card in-game with a unique id, a type, a priority, and a description

**Card Set** = the set of cards used to construct a player's Deck

**Deck** = a player's instance of a Card Set with priorities

**Hand** = a group of five cards that the player has to choose from each turn, aka: Valid Inputs

**Update Stream** = the websocket that handles notifications to the client to trigger WebAPI calls

**Web API** = the set of REST endpoints available to the client from the server to serve up game data

# Behavior

Server sends/client requests a Processed Turn at the start of every turn to each client. 

The idea is that the client loops through the Step Sequence and then each Step’s list of Actions to create every visual effect in the game. An action has a set amount of time it takes to run the action. A step waits for all actions to complete before the step is complete. This will give the server control over the visual representation of the game while keeping the client’s main concern focused around 1: tracking state 2: running actions 3: handling input. Whereas the server contains all of the 1: game logic 2: state 3: user management. 

Sending start and end States gives a snapping starting point for all Step Sequences and gives a desired State at the end. We can use this to debug the client and server by comparing the end State for the client against the server end State for each turn. 

Even the start of the game could be broken down into a Processed Turn. The server could even send steps that defined a random entrance sequence for each tank. Like, one tank could just drive in and do a full 360 turn. One could spawn in as if it was just killed. One could drive in and do something... else. Anyways... that’s the idea. 

Main menu has Start New Game, Join Game, and possible Settings. Start or Join game asks for a Server url. It keeps track of all the urls you have entered and populated a drop down as well as filling in your last value. On enter, for start game it shows the lobby screen that gives you the option to pick your color and to ready up. Ready up is disabled until the minimum number of players has been reached. For Join game, there is one extra screen where you enter a game code and successful enter grants you access to the lobby for pre-started games and directly into the game screen for currently running games. 
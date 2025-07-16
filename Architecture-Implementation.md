# Architecture Implementation

* ```MKCards.Game``` contains basic interfaces, utility or generic classes
* ```MKCards.Service``` then references ```MKCards.Game``` has a new class, GameService, which contains a database connection and all GameHub methods for game state communication, such as StartGame etc.
* ```MKCards.[game name]``` references ```MKCards.Game``` and contains the implementation of basic interfaces by a game developer

Program.cs then register another singleton ```IGameService```, which needs to be aware of the concrete game implementation. How? TODO
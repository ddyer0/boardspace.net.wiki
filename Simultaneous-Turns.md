The game server maintains the canonical state of all games, and delivers that state to spectators, or to players who
reconnect.  It's essential that all players (and spectators) participating in a game share exactly the same state.

From the viewpoint of the game server, state of the game has no semantics. It treats the state as a blob of data, which can be replaced or added to.  It's up to the clients to act as trusted agents to update the state.

Most board games, and most Boardspace games, have a strict turn order for the players, and at any time exactly one player has permission to change the state of the game.  Under those circumstances, the one player whose turn it is also informs the
server of changes in the state.  The other clients, seeing the data stream, all independently make the same changes to 
their internal state and therefore stay in sync with each other and the server.

A few games have states where multiple players are allowed to move simultaneously, and there's no universal way
to guarantee that all players and the game server agree on the state.  The least satisfactory way is to 
change simultaneous play into synchronous play.   Examples from Boardspace games include
* the preliminary setup phases such as the "choose recruits" phase in Euphoria, the goal-setting phase in Blooms
* the simultaneous auction phase in Container and in Q.E.
* the continuous free-for-all of movement in HoneyComb and Sprint
* for all games, simultaneous control is expected when reviewing a completed game.



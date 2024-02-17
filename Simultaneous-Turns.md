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
* the alternating synchronous play and simultaneous auctions as in Container and in Q.E.
* the continuous free-for-all of movement in HoneyComb and Sprint
* for all games, simultaneous control is expected when reviewing a completed game.

Here are some different strategies, used in one or more games at Boardspace.

* Virtual Token.  
Under the hood, play is still synchronous, but changes are deferred until the turn 'comes around to a particular client.
* Ephemeral + Canonicalize.
Simultaneous moves are allowed, but are identified as "ephemeral".  At some point each client exits simultaneous mode, and
when all players have switched back to synchronous, the ephemeral changes are canonicalized to a particular order and made
permanent.  This can get pretty complex.
* Designated Recorder
One client is designated as the recorder, and by definition that client's state is the canonical state.  
* Explicit token
Control (and permission to make changes) is explicitly transferred among the clients.





The primary network for real-time games, and the real-time lobby, is an ordinary TCP connection to the game server.
The connection open for the duration of the game.  In case of disconnections, automatic reconnect is attempted.  
The traffic on the TCP channel is very low bandwidth.

When running in a browser (using https://cheerpj.com) websockets are used instead of ordinary TCP.  The server host 
at boardspace runs a proxy service that intermediates the websocket connection to the game server, which is expecting
ordinary TCP.

Http/Https transactions are used for several ancillary purposes, such as authenticating logins, loading archived games,
and scoring completed games.

On Android "game table" devices, the game client acts as a server for local "side screen" applications.  A UDP broadcast
beacon is used to help the table and side screens find each other, but the actual game connection is a direct TCP connection
between table and side screens.

Acting as a side screen, the client application sees the UDP beacon, and connects to the game table over the LAN using TCP.
At the present time, windows devices and android devices can act as a game table, but any kind of device can act as a side
screen.   The normal configuration is to use phones or tablets as side screens, communicating with android game tables.

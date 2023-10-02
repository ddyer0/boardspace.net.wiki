# General Guide to the features of Boardspace

## Game Server
A custom server, written in C, listens on a TCP socket and acts as a multiplexer among the game clients.  The communication protocols above the raw tcp socket levels are ad-hoc and do not conform to any particular standard.   The game server also serves as a nexus for logging errors and other activity, saving completed game records, and maintaining a restartable game state for all the active games.

## Networking
* Online play at Boardspace uses a custom server for the actual games, which uses TCP sockets.
* HTTP based services which handle ancillary tasks such as registration, login, scoring, tournaments, and leader boards.
* For companion app functionality in table based games, the the client itself acts as a TCP server, and copies of the client connect over the LAN using TCP.  This mode uses a UDP beacon to help the host and clients find one another.


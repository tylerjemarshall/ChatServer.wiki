ChatServer is an extension of SimpleChat

Things that were modified are:

* Clients are managed with two nested lists, Rooms, and RoomList.
* Rooms can be set to closed, and have a max size.
* When client joins a room that is full or closed, will push client to the default public room.
* Clients able to create a room/lobby to be able to play TicTacToe (GUI extending JFrame). 
* * The Game Lobby will have a Room Limit of 2, and not allow other connections.
* Have a set password for the admin of the room (optional)
* Reusable to be able to add more games in future.
* Login Dialog Box for client when connection to server (optional)
* Clients be able to change font name/size/style. (optional)
* Client be able to save their profile settings in a local text file for their font preferences.
* Server Authenticate the Login Dialog. 

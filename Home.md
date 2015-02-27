ChatServer is an extension of SimpleChat

Things that were modified are:

* Clients are managed with two nested lists, Rooms, and RoomList.

* Rooms can be set to closed, and have a max size.

* If a client joins a room that is full, will push client to the default public room.

* Clients will be able to create a room/lobby to be able to play TicTacToe. The Game Lobby will have a Room Limit of 2, and not allow other connections.

* Make code reusable to be able to add more games in future.
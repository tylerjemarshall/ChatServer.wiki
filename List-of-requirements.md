### Major list of requirements (In scope)

**Server Side**
* Clients are managed with two nested lists, Room, and RoomList.
* Rooms can be set to private, with password Authentication, and have a max size.
* Rooms can have an owner(admin) who will be able to have admin commands (kick, etc).
* When client joins a room that is private, request client for password.
* When client joins a full room, will be pushed to the default room (commons).

**Client Side**
* Login-Dialog Box for client when connection to server, and upon connection-lost
* Display a ComboBox for a list of rooms available (Selecting a room will change your room)
* ComboBox will provide a "Create Room" option, which will create a Dialog Box to create a new room.
* When joining a room that is marked private, create a dialog box to enter a password to send to server.
* Display a List for a list of other clients in the same room as you.
* Move port and host to the login dialog box.

**Mini-Games**
* Have a game with minor functionality to work online. (TicTacToe)

### Minor list of requirements (Out of scope)

**Server Side**
* Authentication for connecting clients with a registered Password and Username.

**Client Side**
* Profile class to allow client to save personal information, and will be imported/exported from a text file.
* Clients be able to change font name/size/style, and save this information in Profile

**Mini-Games**
* Improve TicTacToe
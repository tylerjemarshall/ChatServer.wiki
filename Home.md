ChatServer provides clients with a GUI for chatting with other users. Main focus of this project is the room implementation. A side feature is having mini games in each game lobby.

Included features are:

**Server Side**
* Clients are managed with two nested lists, Room, and RoomList.
* Rooms can be set to private, with password Authentication, and have a max size.
* When client joins a room that is private, will be prompted for a password.
* When client joins a full room, will be pushed to the default room. 
* Authentication for connecting clients with a registered Password and Username. (Not completed yet)

**Client Side**
* Login Dialog Box for client when connection to server, with password Authentication (Authentication part not done yet)
* Display a ComboBox for a list of rooms available (Selecting a room will change your room)
* ComboBox will provide a "Create Room" option, which will create a Dialog Box to create a new room.
* Display a List for a list of other clients in the same room as you.
* Client be able to save their profile settings in a local text file for their font preferences. (Saving not done)
* Clients be able to change font name/size/style. (Need to change JTextArea to JTextPane for more customization)

**Mini-Games!**
* So far only have TicTacToe working. Each move is echoed by the EchoServer. Not completed yet.
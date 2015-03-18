SERVER & CLIENT

* ChatIF(Interface) - Used by: ServerConsole, GUIConsole. Methods include display, and sendToUI
* RoomInfo(Class) - Used to package room values so client side room drop down list is populated
* ClientInfo(Class) - Owned by Connection to Client, used to store client info (username, ID, current Room)

SERVER

* ServerConsole(Class) - Runs Echoserver, implements ChatIF
* EchoServer(Class) - Extends AbstractServer
* AbstractServer(Abstract Class) - Creates Thread[]<ConnectionToClient> when receiving new connections from clients. 
* ConnectionToClient(Class) - Maintains the connection for a single client. Allows server to send and receive information from and to the client.
* Room(Class) - implements RoomInterface, Comparable.
* RoomInterface(Interface) - extends ArrayList<ConnectionToClient> An ArrayList of ConnectionToClient
* RoomList(Class) - implements RoomListInterface<Room>, Comparable
* RoomListInterface(Interface) - extends ArrayList<RoomList> An ArrayList of Room

CLIENT

* GUIConsole(Class) - Extends JFrame, Implements ChatIF so specific attributes are used in the GUI (roomList, users in what rooms). Provides a UI to ChatClient.
* ChatClient(Class) - Extends AbstractClient
* AbstractClient(Abstract Class) - Implements runnable. Connects to AbstractServer
* RoomDialogue(Class) - extends JDialog, builds a dialog box for the ‘create room’ function


* RoomAuthentication(Class) - extends JDialog, builds a dialog box for password authentication upon joining a private room
* RoomHandshake (Class) - server authentication request on the password for a room entry
* RoomValidation(Class) - validates the user-created credentials of the room (room name, room size, password)
* LoginDialog(Class) - extends JDialog. Allows user input for Host, Port, UserName and Password.
* Login(Class) - Authenticates user credentials (like RoomHandshake)
* Profile(Class) - Acts as user profile to hold account credentials and font preferences 

GAME

* TicTacToe(Class) extends JFrame uses GUIConsole (passed into the constructor) to be able to communicate with the client. This allows multiplayer games.
* GameButton(Class) extends JButton Holds game variables.

#Overview
We are using Unity 5 as the main platform (client / server) and we chose to stay with a standard server for the backoffice and database part (LAMP).

The web server (LAMP Linux Apache MySQL PHP) is in charge of the Spaces, the user accounts, the objects (with their initial state) but does not run the simulation. Its role is only to give the initial state of a Space to a server and give all the needed data (Asset Bundles to download).

The Unity server is in charge of running the chosen space simulation and synchronize this with connected clients.
The server runs the same “New Atlantis” app as the clients but in “server mode” instead of “client mode”.

##MySQL database : User, Asset, Space, Object
* User : account that belongs to a real human user.
* Asset : composite-audio-graphic-3d-interactive object created by a User (designer/artist/developer) in Unity and uploaded to a Space in the form of an Asset Bundle.
* Space : independent New Atlantis world. It is not necessarly related to the Bacon Sound Houses concept : several Sound Houses could exist in one Space, or one Sound House could be split in several Spaces. The absolute rule is that one Space is totally independent : nothing communicates, exits or enters with/to/from the outside.
* Object : Object referencing an Asset, put into a space.. You can have several objects referencing the same Asset. The Object has a position and rotation in the Space it belongs to.

##HTTP kind-of-REST web service : HTTP post, returns XML
Used by the app to communicate with the database.
Simple login/password authentication for now, could change for something better in the future.

##The Unity App
Works both as client and server (and standalone).
The data server holds the actual data and the initial state. Once a server is started it starts to simulate behavior of objects and their state start to evolve : a cube may fall or a ball might roll down the hill...
We are using the authoritative server scheme, meaning that basically the server is running the entire simulation and send the objects state to the clients, that are running the scene without the logic (only rendering).

##Master server, Facilitor and NAT punchthrough
Anybody should be able to start a New Atlantis server.
Thanks to the Unity « Master Server » and the « Facilitator server », we should not have to worry about NAT addresses, firewalls, ports forwarding and server publicity.
The clients could be able to ask for the current running servers (in the real world) and the servers could be able to register to this Master server (Hey ! I am running a server !).
We can use at start the default Unity Master server, located at 67.225.180.24, but source code is available and we will be able to setup our own in the future (Volunteers?).
Of course, in case of an event we could as well not use this and connect to an hard-coded IP.



#Entities

##Space
A space is a container for objects.
Space has nothing inside at start, and has an unlimited size. But the visitor is spawned at (0,0,-10) at start, looking at the origin.

##Object
An object is any Unity3D objet exported as an Asset Bundle, and put into a space at a given location/orientation. By default, objects are created at the origin, but can then be moved or rotated by the owner.

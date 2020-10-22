For the GPR5100 Computer Network module, the goal is to learn to implement network games. For this year, we decided to go with a different approach than simply playing with snapshot interpolation or state synchronization on Unity with Photon, by implementing a whole rollback engine and use it to create a simple game.

## Simulation vs Network
To be able to test our networking game in a controlled environment, we created two different communication interface: Simulation and Networking, both with Client and Server. The Simulation interface (used by comp_net_debug) will add packet delay and loss and can get parameterized through the Server window. The Network interface uses TCP and UDP sockets from the SFML API for the network to run on Linux and Windows.

## Comp Net applications
* **comp_net_debug** contains both Simulation Server with two Simulation Clients.
* **comp_net_debug_client** contains two Network Clients.
* **comp_net_server** contains one Network Server.
* **comp_net_client** contains one Network Client. 
### A note on maxPlayerNmb
The asteroid game has two players playing at once. To be able to play with more, you have to change the value in the _asteroid/game.h_ header (for example to have a 4-player game). For the simulation and network players, if you want 4 players with 4 screens, be sure to modify the Init and Render methods accordingly

## Rollback Manager
The RollbackManager class contains most of the game systems to be able to go back in time to resimulate the game state. For the Asteroid game, we created three ComponentManager:
* PlayerManager
* BulletManager
* PhysicsManager (containing the BodyManager and the BoxManager)

In the RollbackManager, the most important methods are:
* `void ValidateFrame(net::Frame newValidateFrame);`
This method is called directly when the server receives all inputs of the next frames or when the client receives the frame confirmation packet (through the ConfirmFrame method).
* `void SimulateToCurrentFrame();`
This method is exclusively called by the client to have the lastest game state to render (with extrapolation of inputs).
## Creating and Destroying entities with Rollback
The hardest problem to solve with Rollback is to create and destroy entity. Due to the network delay, there is a time window between the last validated (by the server) frame and the current frame on the client side. It means that creating and destroying entities in this time window must be reverted when going back in time (SimulateToCurrentFrame and ValidateFrame). Creating a new entity is easy to revert, we simply destroy the entity when going back in time and it will be created when simulating again. Destroying an entity is trickier, because we need to save the last validated state of the entity before destroying it to be able to recreating identically when going back in time.

## Player disconnection and end of game
When a player disconnects, the TCP socket on the server triggers a sf::Socket::Disconnect status, the server sends a winGamePacket with an invalid winner such that every other players can disconnect safely. The server will then exit.

When the server validates that a player has won, it will send a WinGamePacket with the winner PlayerNumber. The server will then exit successfully.
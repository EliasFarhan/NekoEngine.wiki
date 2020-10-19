For the GPR5100 Computer Network module, the 
## Simulation vs Network
To be able to test our networking game in a controlled environment, we created two different communication interface: Simulation and Networking, both with Client and Server. The Simulation interface (used by comp_net_debug) will add packet delay and loss and can get parameterized through the Server window. The Network interface uses TCP and UDP sockets from the SFML API for the network to run on Linux and Windows.
## Comp Net applications
* **comp_net_debug** contains both Simulation Server with two Simulation Clients.
* **comp_net_debug_client** contains two Network Clients.
* **comp_net_server** contains one Network Server.
* **comp_net_client** contains one Network Client. 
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
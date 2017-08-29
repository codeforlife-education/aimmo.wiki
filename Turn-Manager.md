The Turn Manger is a Daemon that runs in parallel with [Worker Manager](worker-manager). While the purpose of the worker manager is to supervise the game room, the turn manager handles the actual simulation of the game. It is the "game loop".

The Turn Manager runs as follows:
* pool each avatar for its decision
* update the environment using the [World Map](world-map)
* run a callback at the end of each turn (the callback registered in the [service](Flusk-Microservice) is sending the world updates through the socket)
* check if the level is complete (the MMO will probably not finish) 


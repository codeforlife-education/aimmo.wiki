The game worker is subordinated to the [game](game). The worker has two components: initialization and the service.

#### The initialization 

#### The service 

After the avatar code has been imported from the database, via the [game API](game-api) during initialization.

Each worker listens to POST requests for processing a turn. The data that the worker receives has the form of a **world map** and an **avatar state**. The simulation is different for the worker from the simulation of the game. 

For example, the **world map** object has a much smaller responsibility then [game's version](world-map). The idea behind this is that the worker has to handle only **a state of the world** at a time and decide an action for its avatar. 



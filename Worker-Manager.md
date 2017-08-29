The worker manager runs room loop responsible for updating the user's code, user arrival and departure. It is a daemon that runs as part of the [Game](Game) service.

The loop runs as follows:
* remove the users with different code
* add missing users
* delete extra users: i.e. users that have no code
* update main avatar -- obsolete, see [Flusk Microservice](flusk-microservice)

At each update the list of users is pooled from the Django game API, which retrieves the data from the database.

**Adding users**(function called spawn) is a central part of the work-flow. A user is added as follows:
* kill the old [Worker](worker)
* add a new Worker (with the new code)
* add the **avatar** back into the game 

Adding users is done in parallel, using a pool of [green threads](https://en.wikipedia.org/wiki/Green_threads). Notice there is a difference between an avatar and a worker. The worker is another micro-service that runs in another container and runs the user code, while the avatar is a model as part of the game simulation.

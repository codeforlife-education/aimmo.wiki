The generators are map creation services. The Django application is exposed to different map creation service classes. There is a map generation service as part of the Django application which uses the default map generator: the class Main in the map_generator file.

A map generator is a class that inherits from BaseGenerator and has to implement the `get_map` method. 

#### The Main Map Generator

The main map is supposed to be used for the generation of big words. The whole map is randomly generated, but the generation is regulated by the [World Map](world-map) settings.

Obstacles are filled according to the obstacle ratio. Once an obstacle is added we ensure that each habitable cell can reach each other, thus the map will be connected and each generated avatar can reach others. 

#### Implementation details

The `get_map` method 
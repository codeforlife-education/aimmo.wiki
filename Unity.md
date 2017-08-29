### The Client Communication

The Unity Client supported talks to the **Game** component directly using [WebSockets protocol](https://tools.ietf.org/html/rfc6455). The communication is supported though the [Socket IO API](https://socket.io/), the same communication used by the dummy game Raphael JS view. 

We use [specialized plugin](https://github.com/ocadotechnology/aimmo-unity/tree/master/UnityProject/Assets/Scripts/Plugins/UnitySocketIO) in the [AI:MMO Unity repository](https://github.com/ocadotechnology/aimmo-unity).

### Integration with Django

### Deployment and Miscellaneous
### The Client Communication

The Unity Client supported talks to the **Game** component directly using [WebSockets protocol](https://tools.ietf.org/html/rfc6455). The communication is supported though the [Socket IO API](https://socket.io/), the same communication used by the dummy game Raphael JS view. 

We use [specialized plugin](https://github.com/ocadotechnology/aimmo-unity/tree/master/UnityProject/Assets/Scripts/Plugins/UnitySocketIO) in the [AI:MMO Unity repository](https://github.com/ocadotechnology/aimmo-unity).

### Integration with Django and Javascript

The [AI:MMO Unity repository](https://github.com/ocadotechnology/aimmo-unity) deploys to WebGL. The Djnago server servers the deployed Unity client, but the communication script has to tweaked to reference a [socket.io](https://socket.io/) Javascipt implementation as the Unity build does not reference all the dependencies. 

The template should reference the right locations for the deployed files as below:

```html
<script type='text/javascript'>
var Module = {
  TOTAL_MEMORY: 1000000000,
  errorhandler: handler,  // arguments: err, url, line. This function must return 'true' if the error is handled, otherwise 'false'
  compatibilitycheck: null,
  backgroundColor: "#222C36",
  splashStyle: "Light",
  dataUrl: "/static/unity/Development/Build.data", // this locations should reference the path of the deployment in the project
  codeUrl: "/static/unity/Development/UnityEngine.js",
  asmUrl: "/static/unity/Development/UnityEngine.asm.js",
  memUrl: "/static/unity/Development/UnityEngine.mem",
  dynamicLibraries: ["/static/unity/Development/Build.js"],
};
</script>
<script src="/static/unity/Development/UnityLoader.js"></script> <!-- the loader script should be include after the Web Assembly module declaration -->
```

We need to supply the client with relevant paths for the **Game** and the identity of the current player. This variables should be retrieved using the Django template engine: 

```javascript
var GAME_URL_BASE = "{{ game_url_base }}";
var GAME_URL_PATH = "{{ game_url_path }}";
var VIEW_OWNER_ID = "{{ view_owener_id }}";
```

Finally, to communicate from Unity(WebGL deployment) to Javascript, we can reference Javascript functions from Unity. An example of such reference function is SendConnectAll, which is called from the called from WorldControlls class from [AI:MMO Unity repository](https://github.com/ocadotechnology/aimmo-unity). 

To communicate from Javascript to Unity, we use the function **SendMessage**. An important detail is that the whole Web Assembly module has to be loaded before the SendMessage function is called, thus we should communicate in order:
1. Unity to JS referencing Javacript functions from Unity
2. JS to Unity using SendMessage

```javascript
function SendAllConnect() {
  console.log("Sending Messages.");
  SendMessage("World Manager", "SetGameURL", host);
  SendMessage("World Manager", "SetGamePort", parseInt(port));
  SendMessage("World Manager", "SetUserId", parseInt(user_id))
  SendMessage("World Manager", "EstablishConnection");
}
```

An example of referencing JS functions from Unity is:

```C#
if (Application.platform == RuntimePlatform.WebGLPlayer) 
{
    Application.ExternalCall("SendAllConnect");
}
```

A working client can be found [here](https://github.com/ocadotechnology/aimmo/blob/9c04586992b4c618426676aafcbf02b0737b4035/players/templates/players/unity.html).

Another frequent problem that we encountered is that the Module loader is not aware of the fact that it is running at a different location, so it might request static resources from the wrong folder. A workaround is redirecting the requests from the urls.py:
```python
url(r'^watch/(?P<id>[0-9]+)/(?P<resource>.[0-9A-Za-z/.]+)$',
    RedirectView.as_view(url='/static/unity/%(resource)s', permanent=False)),
```
### Deployment and Miscellaneous

More information on deployment can be found inside the [AI:MMO Unity repository](https://github.com/ocadotechnology/aimmo-unity). The only CI platform we use in **aimmo-unity** is Travis. We store the final deployment inside Google Cloud Storage. The Package deployed should be compressed as the compressed size is around 10 times smaller. The build and download scripts are inside the Scripts folder.

### Useful links

Socket.IO:
* [Python Socket.IO Flusk Server](https://flask-socketio.readthedocs.io/en/latest/)
* [Javascript Socket.IO Client](https://github.com/socketio/socket.io-client)
* [WebSockets Protocol](https://tools.ietf.org/html/rfc6455)

WebGL Unity Deployment:
* [Web GL Manual Build](https://docs.unity3d.com/Manual/webgl-building.html)
* [Build Pipeline API](https://docs.unity3d.com/ScriptReference/BuildPipeline.html)
* [Web GL Linux CLI Build](https://github.com/ocadotechnology/aimmo-unity/blob/5c0110adf0b40b49df63041dba545947f4336c04/UnityProject/Assets/Editor/WebGLBuilder.cs)
* [Web Assembly](http://webassembly.org/)
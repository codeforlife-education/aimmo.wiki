The Unity client can be time consuming to work with in the back-end, thus we have a mock view that uses Raphael JS. The Raphael JS Client runs a [socket.io](https://socket.io/docs/#) client and subscribes to the game channel.

```javascript
        var socket = io.connect(GAME_URL_BASE, { path: GAME_URL_PATH });
        socket.on('world-init', function() {
            worldInit();
            socket.emit('client-ready', Number(VIEW_OWNER_ID));
        });

        socket.on('world-update', function(msg) {
            worldUpdate(msg);
        });
```

All the needed data from the Django server is passed through templating, in a similar way the [Unity](unity) connection is done.

```html
<script type="text/javascript">
    var GAME_URL_BASE = "{{ game_url_base }}";
    var GAME_URL_PATH = "{{ game_url_path }}";
    var VIEW_OWNER_ID = "{{ view_owener_id }}";
    [...]
</script>
```

Another feature that should be considered is having consistent front-end versioning. A useful trick for development code that ensures the current version of the script is the most recent one is appending the current date as part of the dynamic arguments when the script is loaded. [[here is a relevant question on this](https://stackoverflow.com/questions/11467873/how-to-append-timestamp-to-the-java-script-file-in-script-tag-url-to-avoid-cac)]

```html
<script>document.write("<script type='text/javascript' src='/static/js/watch/world-viewer.js?v=" + Date.now() + "'><\/script>");</script>
```
The whole game API is registered inside the `urls.py` file:

```python
    url(r'^api/code/(?P<id>[0-9]+)/$', views.code, name='aimmo/code'),
    url(r'^api/games/$', views.list_games, name='aimmo/games'),
    url(r'^api/games/(?P<id>[0-9]+)/$', views.get_game, name='aimmo/game_details'),
    url(r'^api/games/(?P<id>[0-9]+)/complete/$', views.mark_game_complete, name='aimmo/complete_game'),
```

The specific controller are found inside `view.py`.

#### Reverse proxy for Javascript

We use a JS reverse proxy exposed to the JS application, so we can easily access the resource URLs from Javascript.

```python
    url(r'^jsreverse/$', 'django_js_reverse.views.urls_js', name='aimmo/js_reverse'),  # TODO: Pull request to make django_js_reverse.urls 
```

An example of resource access from JS is:
```javascript
    $.ajax({
        url: Urls['aimmo/code'](id=GAME_ID),
        type: 'GET',
        [...]
    });
```

#### Nginx reverse proxy


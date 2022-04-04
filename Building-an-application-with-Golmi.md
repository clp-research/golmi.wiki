We provide the `pentomino` (`app/pentomino`) interface as an example and template for custom projects.

The pentomino experiment shows the basic expected structure of an experiment: 
```
pentomino
    +- static     
    |    +- css            (your custom CSS files to be loaded in your main html file)
    |       +- pentomino.css
    |    +- js             (your main JS files to be loaded in your main html file)
    |       +- pentomino.js
    |    +- resources      (additional resources you may need to load)
    |           +- config
    |               +- pentomino_config.json (the main config for your experiments)
    +- templates
    |    +- pentomino.html (your main html file)
    +- pentomino.py        (define global variables, the blueprint, custom endpoints and events)
```

You can reference your static files in your html using the following syntax:

```
<script src="{{ url_for('pentomino_bp.static', filename='js/pentomino.js') }}"></script>
```

If you want to reference sources from Golmi use the following syntax:

```
<script src="{{ url_for('static', filename='js/controller/LocalKeyController.js') }}"></script>
```

# Registering an experiment

For your experiment interface to be displayed on the starting page and get its own URL, you need to add it to `app/register_experiments.py`:

```
REGISTRY.append(
  Experiment(
    "MyExp",
    "/myexp/",
    myexp.myexp_bp,
    myexp.apply_config_to
  )
)
```

myexp_bp and apply_config_to need to be defined in your module. Refer to `app/pentomino/pentomino.py` for an example.

# Javascript to the interface
Refer to `app/pentomino/static/js/pentomino.js` for an example.

The .js file ties the pieces together - Model, View and Controller are connected.
You need to implement the following steps:
  * authenticate (via a password) and build a socket connection to a model
  * if applicable: make changes to the model's configuration
  * create one or more controller instance(s)
  * connect the controller to the model
  * create one or more view instance(s) (if applicable: point the instance to html elements it controls)
  * join a room

Other optional functionality:
  * take care of any functionality not covered elsewhere (e.g., functions for buttons in the interface)
  * build additional socket event listeners (e.g., log to the console upon connection for debugging purposes)

# Defining custom endpoints

You may define other endpoints than just the interface.
These endpoints could serve pages for users or implement internal functionality.

Example:
```
@cross_origin
@myexp_bp.route("/new_endpoint_name", methods=["POST"])
def new_endpoint_name():
    if not request.data or not request.is_json:
        abort(400)  # Response to invalid POST request: 400 BAD REQUEST
    do_stuff_with(request.data)
    return "0", 200  # Response to POST request: 200 OK
```

# Defining custom events

You can add new socket events to exchange between server-side model and client-side views / controllers.
Place the definition in `app/myexp/myexp.py` assuming myexp is the name of your experiment.

Example:
```
@socketio.on("new_event_name")
def on_new_event_name(event_data):
    do_stuff_with(event_data)
```

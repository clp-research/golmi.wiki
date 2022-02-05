In addition to the websocket communication between client and server, Golmi is 
still a Flask app processing http requests, which is used to serve interface 
pages and save log data to the server.

The following endpoints are served:

**/** 
* GET: index page, by default a welcome page linking available interfaces,
might be the main page for your project building on Golmi.

**/pentomino**
* GET: simple demo of a Pentomino interface featuring some objects, targets and
a gripper.

**/pentomino/save_log**
* POST: send json-formatted data to log. Data will be saved in the 
server-side directory `app/pentomino/static/resources/data_collection`. The date and time of logging is used for a file name.
### client --> server

| event name | source/trigger | data [optional] | action |
|---|---|---|---|
| connect | client connects to server | {"password": PASSWORD} | Perform Authentication. |
| disconnect | client disconnects from server | - | The model associated to the disconnecting client is deleted on the server to free the memory. |
| join | client | {["room_id": ROOM_NAME]} | Assign client to a room, emit *update_config* and *update_state* to client. If no room_id was given, assign a 'private' room using the client's session id. |
| load_state | client | state in json format | Initialize model in client's room with sent state. |
| reset_state | client | - | Resets the current state, i.e. deletes all objects and grippers. Leaves the config unchanged. |
| random_init | | | |
| load_config | client | any number of Config key-value pairs | Model in client's room loads the configuration. Overwrites the previous config. The sent config can be empty or a partial config, in this case the missing keys will be added using the default config set in app.config. |
| update_config | client | any number of Config key-value pairs | Updates the client's model with the given keys. Only overwrites the given keys, preserving previous changes to other keys. |
| add_gripper | client | optional: gripper id | Add gripper to model if it doesn't exist. If no id was sent, use the client's session id. Emit *attach_gripper* to client |
| remove_gripper | client | optional: gripper id | Delete gripper from model if it exists. If no id was sent, use the client's session id. |
| move | client | params: {"id": str, "dx": int, "dy": int \[, "loop": bool\]} | Start continuous movement or move once with the specified gripper (see *One-time vs. looped gripper actions*). dx and dy must be ints. dx is the x direction (negative = leftwards), dy the y direction (negative = upwards). |
| stop_move | client | params: {"id": str} | Stop continuous movement of the specified gripper. |
| rotate | client | params: {"id": str, "direction": int, \[, "loop": bool, "step_size": int/float\]} | Start continuous rotation or rotate once a gripped object of the specified gripper (see *One-time vs. looped gripper actions*). Negative direction for leftwards, positive direction for rightwards rotation. |
| stop_rotate | client | params: {"id": str} | Stop continuous rotation of the specified gripper. |
| flip | client | params: {"id": str, \[, "loop": bool\]} | Start continuously mirroring or one-time mirroring of a object gripped by the specified gripper (see *One-time vs. looped gripper actions*). Objects are *always flipped along the horizontal axis*. |
| stop_flip | client | params: {"id": str} | Stop continuous mirroring of the specified gripper. |
| grip | client | params: {"id": str \[, "loop": bool\]} | Start continuously gripping or grip once with the specified gripper (see *One-time vs. looped gripper actions*). |
| stop_grip | client | params: {"id": str} | Stop continuous gripping of the specified gripper. |

### server --> client

| event name | source/trigger | data | details / possible actions |
|---|---|---|---|
| update_config | server | configuration in json format | Client is informed about changes in the model configuration. E.g. a View module might want to re-render the interface. |
| update_state | server | state in json format | Client is informed about an entirely new model state. E.g. a View module might want to re-render the interface. |
| update_grippers | server | map: {gripper-id: gripper} in json format | Client is informed about gripper changes. A json dictionary of all grippers (not just the one associated to the client) is sent, including gripper properties (position etc.) and, if an object is gripped, a map {object-id: object}. |
| update_objs | server | map: {object-id: object} in json format | Client is informed about object changes. A json dictionary of all objects is sent, including relevant object properties (position etc.). |
| update_targets | server | | |
| attach_gripper | server | gripper id | E.g. used by Controller module to learn the id of a gripper it controls in some socket connection. The id is then used to send gripper changes (*move* etc.). |

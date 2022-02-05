### client --> server

| event name | source/trigger | data [optional] | action |
|---|---|---|---|
| connect | client connects to server | {"password": PASSWORD} | Perform Authentication. |
| disconnect | client disconnects from server | - | The model associated to the disconnecting client is deleted on the server to free the memory. |
| join | client | {["room_id": str/int]} | Assign client to a room, emit *update_config* and *update_state* to client. If no room_id was given, assign a 'private' room using the client's session id. |
| load_state | client | state in json format | Initialize model in client's room with sent state. |
| reset_state | client | - | Resets the current state, i.e. deletes all objects and grippers. Leaves the config unchanged. |
| random_init | client | {"n_objs": int, "n_grippers": int \[, "obj_area"=str, "target_area"=str, "random_gr_position"=bool\]} | Randomly generate and set a new state for the model. The parameters give more control over the generation, see [States](https://github.com/clp-research/golmi/wiki/States). |
| load_config | client | any number of Config key-value pairs | Model in client's room loads the configuration. Overwrites the previous config. The sent config can be empty or a partial config, in this case the missing keys will be added using the default config set in app.config. |
| update_config | client | any number of Config key-value pairs | Updates the client's model with the given keys. Only overwrites the given keys, preserving previous changes to other keys. |
| add_gripper | client | optional: gripper id | Add gripper to model if the specified identier does not yet exist. If no identifier was sent, use the client's session id. Emit *attach_gripper* to client. |
| remove_gripper | client | optional: gripper id | Delete gripper from model if the identifier exists. If no identifer was sent, use the client's session id. |
| move | client | params: {"id": str, "dx": int, "dy": int \[, "loop": bool\]} | Start continuous movement or move once with the specified gripper (see [Actions](https://github.com/clp-research/golmi/wiki/Actions)). dx is the x direction (negative = leftwards, positive = rightwards), dy the y direction (negative = upwards, positive = downwards). |
| stop_move | client | params: {"id": str} | Stop continuous movement of the specified gripper. |
| rotate | client | params: {"id": str, "direction": int, \[, "loop": bool, "step_size": int/float\]} | Start continuous rotation or rotate once a gripped object of the specified gripper (see [Actions](https://github.com/clp-research/golmi/wiki/Actions)). Negative direction for leftwards, positive direction for rightwards rotation. |
| stop_rotate | client | params: {"id": str} | Stop continuous rotation of the specified gripper. |
| flip | client | params: {"id": str, \[, "loop": bool\]} | Start continuously mirroring or one-time mirroring of a object gripped by the specified gripper (see [Actions](https://github.com/clp-research/golmi/wiki/Actions)). Objects are *always flipped along the horizontal axis*. |
| stop_flip | client | params: {"id": str} | Stop continuous mirroring of the specified gripper. |
| grip | client | params: {"id": str \[, "loop": bool\]} | Start continuously gripping or grip once with the specified gripper (see [Actions](https://github.com/clp-research/golmi/wiki/Actions)). |
| stop_grip | client | params: {"id": str} | Stop continuous gripping of the specified gripper. |

### server --> client

| event name | source/trigger | data | details / possible actions |
|---|---|---|---|
| update_config | server | configuration in json format | Client is informed about changes in the model configuration. E.g. a View module might want to re-render the interface. |
| update_state | server | state in json format | Client is informed about an entirely new model state. E.g. a View module might want to re-render the interface. |
| update_grippers | server | map: {gripper_id: gripper} in json format | Client is informed about gripper changes. A json dictionary of all grippers (not just the one associated to the client) is sent, including gripper properties (position etc.) and, if an object is gripped, a map {object-id: object}. |
| update_objs | server | map: {object_id: object} in json format | Client is informed about object changes. A json dictionary of all objects is sent, including relevant object properties (position etc.). |
| update_targets | server | map: {target_id: target} in json format | Similar to update_objs, but only target type objects are included. |
| attach_gripper | server | gripper id | Inform a client they are assigned to the specified gripper, i.e., expected to manipulate it. The event is used by Controller modules to learn the id of a gripper they control in some socket connection. The id is then used to send gripper changes (*move* etc.). |

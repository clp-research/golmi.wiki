# Configuration format

The following keys are used by a model's config:

| parameter | type | description | default |
|-|-|-|-|
| width | int | number of blocks in horizontal dimension of the game environment / board  | 20 | 
| height  | int | number of blocks in vertical dimension  | 20 |
| actions | list of str | types of manipulation allowed by the model  | \["move", "rotate", "flip", "grip"\] | 
| snap_to_grid  | bool  | true to make objects 'jump' to the nearest block at gripper release  | False  |
| prevent_overlap | bool  | true to prohibit any action that would lead to objects overlapping  | True |
| move_step | float | step size for gripper movement, must be higher than 0 and evenly divide the interval between 0 and 1 | 0.5 |
| rotation_step | int | angle change for a single rotation action, must be a multiple of 90 | 90 |
| action_interval | float | frequency of repeating looped actions in seconds, a smaller number smoothes movements but also increases network traffic  | 0.1  |
| verbose | bool | true to print additional (debug-) information to the server console after model changes, such as the object grid  | False  |
| lock_on_target | bool | true to lock objects once they align with a matching target object  | False  |
| colors  | list of str | available object colors, can be color names, e.g., "red", or hex codes, e.g., "#ff0000" | \["#ff0000", "#ffa500", "#ffff00", "#008000", "#0000ff", "#800080", "#8b4513", "#808080"\] |
| type_config | map: str -> list of lists | map that defines available object types (e.g. the twelve letters for Pentomino) to block matrices defining an object's shape. The matrices contain 0s and 1s, where a 1 signifies the presence of a block. Block matrices should be square to support rotation. Type names cannot start with an underscore. | No default! Example: `{"F": [ [0,0,0,0,0], [0,1,1,0,0], [0,0,1,1,0], [0,0,1,0,0], [0,0,0,0,0] ], "I": [ [0,0,1,0,0], [0,0,1,0,0], [0,0,1,0,0], [0,0,1,0,0], [0,0,1,0,0]]}` |

_A note on **colors**_: To Golmi, colors are just strings assigned to objects, but the default is using hex codes. 
The color attribute assigned to objects on the server side is the same as the attribute sent to clients upon
object updates. If a client-side component needs *color names* (and doesn't want to convert the codes itself),
there are easy ways to ensure Golmi is sending names:
  * when using random state initialization: send to Golmi a Config that uses color names
  * without random state initialization: use color names in the pre-generated states you send to Golmi

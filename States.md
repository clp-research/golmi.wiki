# Loading a state

There are several options to change the state of a model.

### "load_state"
Using the "load_state" event, a specific state can be loaded. Grippers and objects can be specified in their exact properties and locations.

### "random_init"
If some variation to the loaded state is desired, the generation can be randomized. The following parameters are possible:

| parameter | values | default | explanation |
| --- | --- | --- | --- |
| n_objects | int | | number of objects to generate |
| n_grippers | int | | number of grippers to generate |
| obj_area | str, one of ["all“, "top", "bottom", "left", "right"] | "all" |Area of the board to place objects in. Using "all", the objects have locations randomly selected from the whole board; using "top", only locations within the top half will we chosen, etc. |
| target_area | null/None or str, one of ["all“, "top", "bottom", "left", "right"] | "all" | If an area is given, a target will be generated for each object. Targets are special objects that may be used in experiments to mark an object's target position. Pass None to not generate any targets. |
| random_gr_position | bool | False | If set to true, generated grippers will receive random start positions on the board. If false, grippers always start in the center. | 
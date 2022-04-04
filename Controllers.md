Depending on the setup, changes to the model might be initiated from different sources: it could be a single player pressing keys in their interface, someone giving spoken instructions to an NLU system or an artificial agent following some algorithm. 
Each of these situations might require different controls, making the need for special *controllers*.

# Example: LocalKeyController
We provide `LocalKeyController.js` as an example. 
It may 'control' one gripper per model, but be connected to multiple models.
When a user presses a key on their keyboard, the LocalKeyController translates the key codes into gripper manipulation events and sends the events to the model. 

The assigned keys are listed below:

| key code | key | assigned function |
| --- | --- | --- |
| 13 | enter | grip |
| 32 | space bar | grip |
| 37 | arrow left | move left|
| 38 | arrow up | move up |
| 39 | arrow right | move right |
| 40 | arrow down | move down |
| 65 | A | rotate left|
| 68 | D | rotate right |
| 83 | S | flip |
| 87 | W | flip |

In order to associate the LocalKeyController to a model, its function `attachModel()` needs to be called (passing the model's socket object).
The model responds with an 'attach_gripper' event which provides a gripper id. The controller then uses this id
in subsequent action requests. 

If multiple models are connected to a controller instance, each is sent the same action-requesting events, simultaneously.
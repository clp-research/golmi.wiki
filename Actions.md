# *One-time* vs. *looped* gripper actions
For all gripper actions (move, rotate, flip, grip) there are two versions that can be used, determined by the event's `loop` parameter: firstly, for a *one-time* action, the model is requested to execute the action exactly once, e.g. move the gripper one unit or flip the gripped object. Secondly, a *looped* action will repeatedly attempt to execute the action until the appropriate *stop* (e.g. *stop_move*) event is sent. The loop interval is modified by the configuration.

What type of action to use depends on the setting. It is the job of the controller to send either type of action request.

For instance, in the use case of keyboard controls (as in our ```LocalKeyController```), there are two options: requesting a one-time action every time a key is pressed or starting a loop once a key is pressed down and stopping it once the key is released. Deciding between the two comes down to estimating user behavior and trying to reduce messages between controller and model accordingly.

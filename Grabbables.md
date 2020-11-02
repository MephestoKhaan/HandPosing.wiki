In the current code: `Grabber.cs` is the script added to the hand itself that informs the objects that they are going to be grabbed or released, while `Grabbable.cs` takes care of the logic to follow the hand.

The code contains two sample grabbables that can be used directly in your project. But soon we will create a compatibility layer so any external grabber can work with the system.


### Grabbable.cs

This is the simplest grabbable, it will attach itself to the hand following the position and rotation offset at the *GrabBegin* event to move its transform as if it was parented to the hand, without actually being parented.

### PhysicsGrabbable.cs

This grabbable attaches itself to the hand using a Joint. By default it will use a `FixedJoint` but it is possible to create any type of joint in the editor and set it as the `Custom Joint` variable, the grabbable will make sure to destroy and replicate such joint every time the *GrabBegins*. This is specially handy for grabbing objects with constraints, such as levers, or some weight like a heavy sword.

Good practices for joints:
- If you are using Joints to keep your object connected to other rigidbodies: make sure `pre-processor` is enabled in the Joint. This helps with stability when grabbing with a different Joint.
- In the grabbable joint, set as `Free` (using configurable joints) all the axis for translation and rotation that are not required.


The `PhysicsGrabbable` is specially interesting in pair with the *Hand Sliding* feature described in [Snapping Behaviours](https://github.com/MephestoKhaan/HandPosing/wiki/Snapping-Behaviours)


`BaseGrabber.cs` is the script added to the hand itself that informs the objects that they are going to be grabbed, released or moved, while `Grabbable.cs` takes care of the logic to follow the hand.

## Grabber 

The Grabber-Grabbable pair is mostly agnostic from the rest of the snapping code. For a custom implementation, one could inherit from `BaseGrabber`, but the only real requisite is that your grabber implements the interface `IGrabNotifier`.

## IGrabNotifier

This interface is the only connection between the snapping system and the grabber-grabbable. It comprehends some `Actions` indicating the current state of the grab, as well as some methods to indicate how close it is to a grabbable. Check the implementation in `BaseGrabber` to study how to use it.


### BaseGrabber.cs

This is an `abstract` class, which means you will need to inherit from it and implement the relevant methods in order for the grabber to be able to receive data from your current VR SDK.  The script `GrabbedHybridOVR.cs` provided is an example of this, using Oculus SDK to grab objects with either a controller or a hand, follow it as an example should you want to provide a grabber that works with SteamVR for example.



## Grabbables 
The code contains two sample grabbable that can be used directly in your project, but you could implement your own (together with an implementation for the Grabber):


### Grabbable.cs

This is the simplest grabbable, it will attach itself to the hand following the position and rotation offset at the *GrabBegin* event to move its transform as if it was parented to the hand, without actually being parented.

### PhysicsGrabbable.cs

This grabbable attaches itself to the hand using a Joint. By default it will use a `FixedJoint` but it is possible to create any type of joint in the editor and set it as the `Custom Joint` variable, the grabbable will make sure to replicate such joint every time the *GrabBegins*. This is specially handy for grabbing objects with constraints, such as levers, or some weight like a heavy sword.

Good practices for joints:
- If you are using Joints to keep your object connected to other rigidbodies: make sure `pre-processing` is enabled in the Joint. This helps with stability when grabbing with a different Joint. 
- On the other hand, disable `pre-processing` in the `Custom Joint` used to attach the object to the hand.
- The `Custom Joint` should be in a disabled GameObject (or even a Prefab). It is used just for reference and should not affect the real world.
- In the grabbable joint, set as `Free` (using configurable joints) all the axis for translation and rotation that are not required.


The `PhysicsGrabbable` is specially interesting in pair with the *Hand Sliding* feature described in [Snapping Behaviours](https://github.com/MephestoKhaan/HandPosing/wiki/Snapping-Behaviours)


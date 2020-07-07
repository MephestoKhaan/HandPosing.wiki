Once the snap poses are stored the tool uses the `Grabber`, `Grabbable`, `Snapping Hand` and `Snappable Object`.

When starting to grab an object, the `SnappingHand` will try to find the pose with the best score (position and rotation) and snap to that.

![ezgif-6-1ebc818a5ae2](https://user-images.githubusercontent.com/4976810/86817608-856e4080-c085-11ea-8210-d280904f5d00.gif)

If none is found, it will do the usual "on air" grab, but snap poses can specify a very long radious of action so the snap to them occurs when touching the object from any point if desired:

![ezgif-6-86c0334fb670](https://user-images.githubusercontent.com/4976810/86817594-81422300-c085-11ea-86bd-371937a52cab.gif)


## Grabbing Code
Both `Grabber` and `Grabbable` are heavily based on the Oculus equivalents `OVRGrabber` and `OVRGrabbable`, as the aim of this tool is not to offer a lot of advanced grabbing solutions. 

It is possible to modify the code of these two scripts, bearing in mind:

Modify the `usings` in the scripts to use the created ones.
```
using Grabber = Interaction.Grabber;
using Grabbable = Interaction.Grabbable;
```

The `Grabber` must implement the callbacks
```
        public Action<Grabbable> OnGrabStarted;
        public Action<Grabbable, float> OnGrabAttemp;
        public Action<Grabbable> OnGrabEnded;
```

In the `Grabbable`, avoid parenting the object to the hand, use offsets (as implemented) instead.

## Grabbing behaviours

Grabbing behaviours are specified in each `Grabbable`. These should typically have a rigidbody and colliders to detect the collisions. 

### CanMove
Indicates that the grabbable can move or stays completely in place. Uncheck it for elements that do not move (like hand rails).

### Physics Move
If checked uses the rigidbody for movement, enable it for elements that need to update their physics while moving. 
Unchecked (default) behaves like if it became a hand's child (although it does not move in the hierarchy, see above).

![ezgif-6-5d2d16c23678](https://user-images.githubusercontent.com/4976810/86817570-7be4d880-c085-11ea-98b8-e0b776a4cefd.gif)

### Hand Snaps Back
If checked the hand moves to the snapping point, grabs and then moves back to its tracked position.
Unchecked the hand stays in the snap position after grabbing, it might be offset from the tracked one.

![ezgif-6-06718a4d47e3](https://user-images.githubusercontent.com/4976810/86814734-18a57700-c082-11ea-934d-642b4d43c105.gif)


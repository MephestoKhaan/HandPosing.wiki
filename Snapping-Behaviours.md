Once the snap poses are stored the tool uses the `BaseGrabber`, `Grabbable`, `Snapper` and `Snappable`.

When starting to grab an object, the `Snapper` will try to find the pose with the best score (position and rotation) and snap to that.

![ezgif-6-1ebc818a5ae2](https://user-images.githubusercontent.com/4976810/86817608-856e4080-c085-11ea-8210-d280904f5d00.gif)

If none is found, it will do the usual "on air" grab, but snap poses can specify a very long radious of action so the snap to them occurs when touching the object from any point if desired:

![ezgif-6-86c0334fb670](https://user-images.githubusercontent.com/4976810/86817594-81422300-c085-11ea-86bd-371937a52cab.gif)


## Grabbing Code
Both `BaseGrabber` and `Grabbable` are heavily based on the Oculus equivalents `OVRGrabber` and `OVRGrabbable`, as the aim of this tool is not to offer a lot of advanced grabbing solutions. 

It is possible to modify the code of these two scripts, bearing in mind:

The `Grabber` must implement IGragNotifier
```
        public Action<Grabbable> OnGrabStarted;
        public Action<Grabbable, float> OnGrabAttemp;
        public Action<Grabbable> OnGrabEnded;
```

In the `Grabbable`, avoid parenting the object to the hand, use offsets (as implemented) instead.

## Grabbing behaviours

Grabbing behaviours are specified in each `Grabbable`. These should typically have a rigidbody and colliders to detect the collisions. 

### Unmovable
Indicates that the grabbable cannot move and stays completely in place. Check it for elements that do not move (like handrails).

![ezgif-6-5d2d16c23678](https://user-images.githubusercontent.com/4976810/86817570-7be4d880-c085-11ea-98b8-e0b776a4cefd.gif)

## Snapping behaviours

Some behaviours can be specific per `SnapPoint` and are defined there.

### Snaps Back
If checked the hand moves to the snapping point, grabs and then moves back to its tracked position.
Unchecked the hand stays in the snap position after grabbing, it might be offset from the tracked one.

![ezgif-6-06718a4d47e3](https://user-images.githubusercontent.com/4976810/86814734-18a57700-c082-11ea-934d-642b4d43c105.gif)

### Slide Thresold

The hand can slide in the surface while grabbing the object at this surface. This allows for example having a hand rotate around a lever while it is being pushed, or pushing a physical object against a surface and sliding the hand in the push direction instead of a firm grasp.

The `Slide Threshold` indicates when the grasp will start sliding, a value of 1 will always slide, a value of 0 will never slide, 0.5 will slide only when the user lets go the grasp half-way.

![ezgif-6-8aa17cc28be5](https://user-images.githubusercontent.com/4976810/97859536-0ae6c200-1d01-11eb-8c3c-902286489ba7.gif)


### Max Distance
This indicates the maximum distance in meters at which the score of a pose will drop to 0 (and hence not be pick). 
If an object requires a single pose, for example grabbing a sword *always* by the handle. The distance could be bigger than the sword itself so when grabbing it from the blade the hand always moves to the handle.

![ezgif-6-86c0334fb670](https://user-images.githubusercontent.com/4976810/86817594-81422300-c085-11ea-86bd-371937a52cab.gif)

### Position Rotation Weight
When scoring a pose, the nearest snap pose position and rotation are considered. This slider sets the ratio on what to give preference.
A value of `0.5` will find the mid-point between the closest pose and the one with the least rotation required.
A value of 0 will return the nearest pose. Lean towards this number when the objects are very big.
A value of 1 will return the pose with the least rotation needed. Lean towards this number when the objects have a lot of different angles (a complete cylinder or a sphere) and it is small enough.



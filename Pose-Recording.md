Before you can start recording these are the elements needed:

# In the Hand

These scripts must be present in the Hand.

### Puppet Hand
The hand can be controlled by either a controller o hand-tracking. But it needs to have a `HandPuppet` component with all the maps as it is used to extract the pose data.

### Grabber

An implementation for `IGrabNotifier` in the hand, this is used to detect what is the nearest object it would pick in a certain position, and use that one to register the pose. `GrabberHybridOVR` (which inherits from `BaseGrabber.cs`) is a valid grabber that uses the Oculus integration in the samples.

### Hand Pose Recorder
The `HandPoseRecorder.cs` added to the Hand as well, using both scripts above. When `Record Key` (`Space` by default) is pressed it will first use the `Grabber` to find the nearest object, if one is found it will extract the relative data using the `HandPuppet`. 

# In the Object 

These must be present in the Object. The object at the moment can be in any position/rotation but the scale must be *(1,1,1)*. You can just set an empty *gameobject* with these values and scale the models inside if needed, but don't forget to place the following scripts in the non-scaled parent (for now). 

### Grabbable
This *basic* grabbable supports following the transform with either offsets (similar to parenting) or physics. Needed with a Collider so the `Grabber` can detect the object.

### Snappable Object
The `Snappable` loads and store the collection of poses for an object using `Poses Collection`. These collections are *ScriptableObjects* so they can be modified during runtime and all objects that are the same will point to the same collection.

The `Snappable` also has a link to a `GhostProvider`. This *ScriptableObject* provides with the visual representation of the poses, usually referred here as `Ghosts`. These `Ghosts` are prefabs usually generated from the original puppeted hands, but stripped down to the minimum needed: the `HandPuppet` with the Mappings and the `HandGhost` script that is used to calculate Scores from the stored pose to the user's.


# Recording the Poses

Using an empty scene for the recording is recommended. Just bring the CameraRig with your prepared Hands and the Objects.

For each *unique* object:
1. Create a new `SnapPointsCollection` in the *Project Folder* (`Assets/Create/PoseAuthoring/Snap Points Collection`) and assign it to the `Snappable`.
2. Assign the `GhostHands HandProvider` to the `Snappable`. (Or another with the correct mappings if you have created a new one).
3. Hit **PLAY**!
4. Pose one hand around the object in the air, as if you are holding it, in the desired pose, and press the `Record Key` (`Space` by default). A new `GhostHand` should appear in exactly that position, under a new child gameobject named `SnapPoint`.

![ezgif-6-a0f30f3f5470](https://user-images.githubusercontent.com/4976810/86815186-a97c5280-c082-11ea-9df2-8c45a28f06e7.gif)

5. **If you need to fine tune the pose** In the *Scene Tab*, edit the `GhostHand` bones manually.

![ezgif-6-d08ec079cc8d](https://user-images.githubusercontent.com/4976810/86815623-260f3100-c083-11ea-83e0-cc5fff64ffeb.gif)

6. **If you you want the pose to work along a surface** Add a `SnapSurface` implementation (Box, Sphere, Cylinder...) to the `SnapPoint` and link it to it. (see next section for clarifications).

![ezgif-6-7f9c67d92d21](https://user-images.githubusercontent.com/4976810/86815350-d9c3f100-c082-11ea-9c18-7753efd19780.gif)

7. **If you have many similar poses** Just Copy/Paste the Ghost several times and Rotate it (Using the *Ctrl* key for snap rotations might be useful here). 
8. Press **Store Poses** in the `Snappable`. This will take all the activated `Ghosts` under the Object and store them to the `Snap Poses Collection`. You can actually do this step as soon as step *4*, and load the Poses in Edit mode to continue editing.

10. Done!

10. Remove the`GhostHandsProvider` if you don't want the poses to appear every time the Object is loaded.


# Recording poses WITHOUT hand tracking

In the case that no handtracking is available. It is possible to manually generate and store the poses. There is also no need to do this in Play mode or store the poses to a `ScriptableObject` (as this is just for the poses to "survive" between Play and Edit modes.

1. Place as many children to the `Snappable` as grip point you want. Attach a `SnapPoint.cs` to each of these children and set the `RelativeTo` to the `Snappable transform`.

![ezgif-4-bad593b711a1](https://user-images.githubusercontent.com/4976810/99968478-75879c80-2d99-11eb-8d85-3f6257582ebc.gif)

2. Link all the snap points to the `Snappable.Snap Points`.

![ezgif-4-42bd880d6697](https://user-images.githubusercontent.com/4976810/99968449-6e608e80-2d99-11eb-9ac7-585721a74b6a.gif)

Optional:
3. To help placing the snap points, add a GhostPrefab under the `SnapPoint` and link it in the `SnapPoint.Ghost`. The grip of the ghost should align with the `SnapPoint` by itself.

![ezgif-4-fe44f202ae45](https://user-images.githubusercontent.com/4976810/99968430-67d21700-2d99-11eb-85ed-15b683bfe916.gif)

4. Move the fingers of the ghost (instead of manually tweaking the `SnapPoint.Data`, and move the `SnapPoint` around (**not just the ghost!**) until you are satisfied. Then you can simply remove the ghost (or leave it for reference).
5, You can also add SnapSurfaces at this point.


# Notes on the Ghost/SnapSurface
 
SnapSurfaces refers to the surface along which the **Grip Transform** of a hand can snap. If none is provided, the hand will snap to exactly the recorded position and rotation. But you can add different snap surfaces to the `SnapPoint`:

## SphereSurface

Allows the hand to snap to any point and rotation in the surface of the specified sphere. Very useful for grabbing balls. The radious is auto-calculated based on the centre of the sphere and the distance to the recorded snap point.

![ezgif-7-057ce7dce7fe](https://user-images.githubusercontent.com/4976810/99964274-5554df00-2d93-11eb-909e-590e6f242c33.gif)

## Center

This is the center of the sphere, relative to the grabbed object, typically it should be 0,0,0.


## CylinderSurface

By default, the cylinder has no radious, no height and it is positioned exactly at the recorded grip point, so if no *surface* snapping is needed, this works as a static pose by default.
In order to edit the values the inspector can be used, but for some like the `Start` `End` and `Angle` there are some gizmos available in the *Scene Tab*.

### Start/End Point
Represents the center top and bottom of the cylinder. Note that the *radious* is auto generated as the distance from the stored *grip* to the center defined by these two points.
In the inspector these are indicated in local coordinates from the Ghost itself, so might be difficult to tweak manually here as they are usually rotated, but could be useful to copy paste from `Start` to `End` and vice versa. 
You can grab the position gizmos (these use global axes) and place them directly in the Scene. Usually orienting the Object in *(0,0,0)* helps moving these around, as well as using the key `V` to make them snap to vertexes. 
When defining a surface, make sure the original grip pose is between these two values or the original pose will be excluded!

### Angle
Defines the arc along the cylinder in which the grip will snap, starting always at the original *grip*. Can be modified with the small *cyan* gizmo at the cylinder start, or directly in the inspector (where it is easier to write 360+ for a full circle).



## BoxSurface

This surface allows grabbing a boxed object in any of the 4 sides in the XZ plane. 

![ezgif-7-636bbe4d5bd9](https://user-images.githubusercontent.com/4976810/99964278-571ea280-2d93-11eb-9ca2-857565d8fbb8.gif)

### Rotation 
The recorded snap-point always has to be a valid grabbing point, so all the rotations are done around it. Set a rotation (typically just in the Y axis) so the box is oriented in the direction of the snappable object.

![ezgif-7-645a45e3ad3f](https://user-images.githubusercontent.com/4976810/99964282-584fcf80-2d93-11eb-9a24-793fd5c76abc.gif)

### Size and WidthOffset
Use the gizmos in the scene view to adjust the rectangle, so it goes around the snappable. Keep in mind that this defines the position of the grip point, so try to leave the same margin with the object that the recorded snap point left.

### Offset Arrows
Use the arrows to indicate how much of the side of the rectangle is actually a valid snap point. This is useful to 

# Common options

### Hand Can Invert
If *true* the hand can also grab the volume rotated 180 degrees (respect the axis from the grip to the cylinder centre). This works specially well for grabs *along* the surface of the cylinder like when grabbing a bottle, not so much (at the moment) for grabbing edges.

### Max Distance
This indicates the maximum distance in meters at which the score of a pose will drop to 0 (and hence not be pick). 
If an object requires a single pose, for example grabbing a sword *always* by the handle. The distance could be bigger than the sword itself so when grabbing it from the blade the hand always moves to the handle.

![ezgif-6-86c0334fb670](https://user-images.githubusercontent.com/4976810/86817594-81422300-c085-11ea-86bd-371937a52cab.gif)

Note that when scoring a pose not just the distance comes into play but also the rotation.

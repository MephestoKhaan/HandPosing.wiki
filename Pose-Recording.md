Before you can start recording these are the elements needed:

# In the Hand

These scripts must be present in the Hand.

### Puppet Hand
The hand can be controlled by either a controller o hand-tracking. But it needs to have a `HandPuppet` component with all the maps as it is used to extract the pose data.

### Grabber
A `Grabber.cs` in the hand, this is used to detect what is the nearest object it would pick in a certain position, and use that one to register the pose.

### Hand Pose Recorder
The `HandPoseRecorder.cs` added to the Hand as well, using both scripts above. When `Record Key` (`Space` by default) is pressed it will first use the `Grabber` to find the nearest object, if one is found it will extract the relative data using the `HandPuppet`. 

# In the Object 

These must be present in the Object. The object at the moment can be in any position/rotation but the scale must be *(1,1,1)*. You can just set an empty *gameobject* with these values and scale the models inside if needed. 

### Grabbable
Based in the `OVRGrabbable` from the Oculus Samples. This *basic* grabbable supports following the transform with either offsets (similar to parenting) or physics. Needed with a Collider so the `Grabber` can detect the object.

### Snapable Object
The `SnapableObject` loads and store the collection of poses for an object using `Volumetric Poses Collection`. These collections are *ScriptableObjects* so they can be modified during runtime and all objects that are the same will point to the same collection.

The `SnapableObject` also has a link to a `HandsProvider`. This *ScriptableObject* provides with the visual representation of the poses, usually referred here as `Ghosts`. These `Ghosts` are prefabs usually generated from the original puppeted hands, but stripped down to the minimum needed: the `HandPuppet` with the Mappings and the  `HandGhost` script that is used to calculate Scores from the stored pose to the user's.


# Recording the Poses

Using an empty scene for the recording is recommended. Just bring the CameraRig with your prepared Hands and the Objects.

For each *unique* object:
1. Create a new `VolumetricPosesCollection` in the *Project Folder* (`Assets/Create/PoseAuthoring/Volumetric Poses Collection`) and assign it to the `SnapableObject`.
2. Assign the `GhostHands HandProvider` to the `SnapableObject`. (Or another with the correct mappings if you have created a new one).
3. Hit **PLAY**!
4. Pose one hand around the object in the air, as if you are holding it, in the desired pose, and press the `Record Key` (`Space` by default). A new `GhostHand` should appear in exactly that position.

![ezgif-6-a0f30f3f5470](https://user-images.githubusercontent.com/4976810/86815186-a97c5280-c082-11ea-9df2-8c45a28f06e7.gif)

5. **If you need to fine tune the pose** In the *Scene Tab*, edit the `GhostHand` bones manually.

![ezgif-6-d08ec079cc8d](https://user-images.githubusercontent.com/4976810/86815623-260f3100-c083-11ea-83e0-cc5fff64ffeb.gif)

6. **If you you want the pose to work along a surface** Edit the `SnapPoseVolume` (see next section for clarifications).

![ezgif-6-7f9c67d92d21](https://user-images.githubusercontent.com/4976810/86815350-d9c3f100-c082-11ea-9c18-7753efd19780.gif)

7. **If you have many similar poses** Just Copy/Paste the Ghost several times and Rotate it (Using the *Ctrl* key for snap rotations might be useful here). You might need to store/reload the poses if you want their *cylinder surface* to be different in respect to the `ghost`.
8. Press **Store Poses** in the `Snapable Object`. This will take all the activated `Ghosts` under the Object and store them to the `Volumetric Poses Collection`. 
9. Done!

10. Change `GhostHands` to `InvisibleHands` if you don't want the poses to appear every time the Object is loaded. Switch back to `GhostHands` if you want to do some tweaks and re-save.

## Notes on the Ghost/SnapVolumeSurface
 
SnapVolumeSurfaces refers to the cylindrical surface along which the **Grip Transform** of a hand can snap. 
By default, the cylinder has no radious, no height and it is positioned exactly at the recorded grip point, so if no *surface* snapping is needed, this works as a static pose by default.
In order to edit the values the inspector can be used, but for some like the `Start` `End` and `Angle` there are some gizmos available in the *Scene Tab*.

### Start/End Point
Represents the center top and bottom of the cylinder. Note that the *radious* is auto generated as the distance from the stored *grip* to the center defined by these two points.
In the inspector these are indicated in local coordinates from the Ghost itself, so might be difficult to tweak manually here as they are usually rotated, but could be useful to copy paste from `Start` to `End` and vice versa. 
You can grab the position gizmos (these use global axes) and place them directly in the Scene. Usually orienting the Object in *(0,0,0)* helps moving these around, as well as using the key `V` to make them snap to vertexes. 
When defining a surface, make sure the original grip pose is between these two values or the original pose will be excluded!

### Angle
Defines the arc along the cylinder in which the grip will snap, starting always at the original *grip*. Can be modified with the small *cyan* gizmo at the cylinder start, or directly in the inspector (where it is easier to write 360+ for a full circle).

### Ambydextrous
This is **not in use** at the moment!! Sadly recording the poses for both hands is required for now.

### Hand Can Invert
If *true* the hand can also grab the volume rotated 180 degrees (respect the axis from the grip to the cylinder centre). This works specially well for grabs *along* the surface of the cylinder like when grabbing a bottle, not so much (at the moment) for grabbing edges.

### Max Distance
This indicates the maximum distance in meters at which the score of a pose will drop to 0 (and hence not be pick). 
If an object requires a single pose, for example grabbing a sword *always* by the handle. The distance could be bigger than the sword itself so when grabbing it from the blade the hand always moves to the handle.

![ezgif-6-86c0334fb670](https://user-images.githubusercontent.com/4976810/86817594-81422300-c085-11ea-86bd-371937a52cab.gif)

Note that when scoring a pose not just the distance comes into play but also the rotation.



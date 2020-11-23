The HandPuppet system allows to control the pose of a hand, via code or a tracked skeleton. In the samples, the HandPuppet is configured to work with the Oculus integration.

# SkeletonDataProvider.cs

This abstract class acts as an interface between the hand tracking system and the snapping system. Since the tracking could be provided by different SDKs (Oculus, SteamVR, LeapMotion, etc) one should create its own implementation of this provider. For an Oculus specific implementation, check `SkeletonDataProviderOVR.cs` in the samples.

# AnimatedHand.cs

This is entirely based in the `Hand.cs` from the Oculus examples. It reads data from the controller and applies animations to the rigged hand. If you are not using a controller, a class like this should not be needed.
Note: the `defaultGrabPose` here is something from Oculus and it is not related to the `HandSnapPose` this tool implements.

# HandPuppet.cs 

This is used to indicate the mappings between hand-tracking data and the Mesh. 


### Tracked Hand
Points to the hand `SkeletonDataProvider` from which to take the data. In the samples this is the implementation `SkeletonDataProviderOVR.cs` working in pair with the `OVRSkeleton` from Oculus.

### Hand Anchor
Typically points to the `HandAnchor`. This is used to transform coordinates of the grip.

### Grip Point
The Grip point inside of the hand. This is *very* important as all the poses are stored using this point as the reference.

### Tracked Hand Offset
Indicates the transform for the base position and rotation of the hand. Most times hand-tracking data and the rigged hand won't even be aligned at the wrist, so specify here the offset position and rotation in order to align the mesh to the tracking data origin (usually id `Hand_Start`).

![ezgif-6-5280dac0ea99](https://user-images.githubusercontent.com/4976810/86817584-7edfc900-c085-11ea-9845-572dc6f4b843.gif)

### Bone Maps

This indicates which hand-tracking ids drive which transforms on the rig. Most rigged hands will have *less* joints than the tracking data, so it is important to decide which ones to transform. Also in some rigs the joints won't be pointing in the same direction of the data, this is where the `Rotation Offset` comes handy. 
Best way to populate this is to enable the `OVRSkeletonRenderer` in the `OVRHandPrefab` and move/rotate the rigged hand around until things align. 

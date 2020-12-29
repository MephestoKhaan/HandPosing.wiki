Oculus Avatar system (at the time of writing) only supports Controllers or setting static poses via prefabs. These static poses are also a bit cumbersome to create since they require manually generating the poses (moving the transforms) and then some custom code to trigger them
The hands are also created at run-time so if one wants to use directly the Hands created from the avatar and not a fully custom ones, there are some extra steps required.

![ezgif-3-bdc7e74068e9](https://user-images.githubusercontent.com/4976810/103279461-205d2d00-49ce-11eb-92c8-14a18696882a.gif)

## Creating OVR Avatar custom poses
Attached in the Samples folder, there is an example on how to use the `HandPuppet` class to continuously override the pose of the Oculus Avatar. At the moment this works well with *First Person* Avatars, for Third Person the offsets might need to be adjusted.

Since there are no real hand representations at Edit-Mode, the hand Ghosts are just a collection of transforms (with Gizmos), that can be controlled during Play-Mode with exactly the same hierarchy as the Avatar ones. These are controlled by the `HandPuppet` and can be recorded as Poses as with the other Samples.

But it is also possible to simply drag the generated `Ghost` at the SnapPoints to the Project window to save as a Prefab and use as a normal Avatar Pose.

## Controlling OVR Avatar with Hand Tracking

Since the OVRCameraRig hands are actually invisible in the Sample but have the same hierarchy as the Avatar hands. The Code found in `AvatarHandPuppetOVR` takes care of finding the relevant Avatar hand, and frame by frame enabling the hand (when not using controllers, Oculus disables them) and override the pose to the users one.  
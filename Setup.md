# How to set up a simple scene using HPTK?
You can build a scene with an avatar and a dummy following these steps:
1. Follow Getting Started section. Check that Project Settings are configured according to [Oculus documentation](https://developer.oculus.com/documentation/unity/unity-conf-settings/)
    * Check that ProjectSettings/Physics are configured as specified in Getting Started section.
    * It is recommended to use ILCCP as scripting backend, ARM64 as target architecture and ASTC for texture compression (Build Settings). 
2. Add OVRCameraRig prefab to the scene. In its OVRManager component, set Hand Tracking Support to ‘Controllers and Hands’.
1. Add OVRHandPrefabs. Disable all their components excepting OVRHand and OVRSkeleton. Set Hand Type and Skeleton Type to ‘Hand Left’ and ‘Hand Right’ for left and right OVRHandPrefabs respectively.
1. Add HPTKCore prefab to Scene.
1. Set each OVRHand into the variables HandData and BoneData in both InputDataProvider included in SpAvatar (SpAvatar>InputDataProviders>OVRSkeletonTracker.*).
1. Set OVRCameraRig>TrackingSpace>CenterEyeAnchor into the variable TrackedCamera in HPTKCore>HPTKCoreModel.
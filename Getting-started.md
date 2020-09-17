# Getting started with HPTK (Oculus Quest)

## 1. Obtain HPTK

In Unity Editor, open *Package Manager*. Click on *Add package from git URL* and paste the following URL:

      https://github.com/jorgejgnz/HPTK.git

Click on *Add* and Unity will download the UPM package. This package has no dependencies.

## 2. Import Oculus Integration
Download [Oculus Integration 20.0](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) from Asset Store or the [Oculus Archive](https://developer.oculus.com/downloads/package/unity-integration/) and import it.

      Oculus Integration is a dependency for the InputDataProvider OVRSkeletonTracker, which reads hand data from OVRHand and OVRSkeleton components.
      OVRSkeletonTracker is not included in the HPTK package. We will download it in following steps.

## 3. Build Settings (Oculus Quest)
- Switch platfrom to *Android*.
- Set *Texture compression* to *ASTC*.

This may take a while, you can take a break 😊

<a href="https://www.buymeacoffee.com/jorgejgnz" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a>

## 4. Project Settings (!)
HPTK relies on nVidia PhysX and Unity's built-in Configurable Joints to simulate hand physics. HPTK has been tested under the following recommended settings:

Physics:
- Default Solver Iterations: 20.
- Default Solver Velocity Iterations: 15.
- Friction Type: *Two Directional Friction Type*.
- Solver Type: *Temporal Gauss Seidel*.
- Default values for other variables.

Time:
- Fixed Timestep: 0.01.

Player/Other:
- Scripting backend: *ILCPP*.
- Target architecture: *ARM64*.
- Graphic APIs: Remove *Vulkan* (only *OpenGLES3*).

## 5. Setup a scene with hand tracking support (Oculus Quest)
- Install XR Plugin Management. Add *Oculus* in *Plug-in Providers*.
- Set *Stereo Rendering Mode Desktop* to *Single Pass Instanced*. Set *Stereo Rendering Mode Android* to *Multiview*.
- Delete any *MainCamera* in scene. Add *OVRCameraRig* prefab.
- Add *OVRHandPrefabs* for each hand as **children** of *LeftHandAnchor* and *RightHandAnchor* (children of *OVRCameraRig* object).
- Set *Hand Tracking Support* (*OVRManager* component in *OVRCameraRig* object) to *Controllers And Hands*.
- Set *Hand Type* & *Skeleton Type* for *OVRHand* & *OVRSkeleton* components.
- Disable components *OVRSkeletonRender, OVRMesh, OVRMeshRenderer & SkinnedMeshRenderer* for every *OVRHandPrefab*.

## 6. Setup HPTK specific components
- Add *SpAvatar+Dummy* prefab to the Scene (move them so SpAvatar is close to *OVRCameraRig*).
- Set *Hand Data* and *Bone Data* fields for every *OVRSkeletonTracker* component in the Scene.
- Add *HPTKCore* prefab to the Scene. Drag & drop *CenterEyeAnchor* (child of *OVRCameraRig*) into *TrackedCamera* field in *CoreModel* component (*HPTKCore*).

## 7. HPTK Configuration Assets
HPTK includes different configuration assets which default values have already been fine-tuned for a generic purpose. If you need more sensible gesture detection or different hand physics configurations, you can modify the following configuration assets:
- CoreConfiguration.
- HandPhysicsConfiguration.

      You can create new configuration assets by doing right-click on the Project window in the Unity Editor. Then go to Create/HPTK/*.
      To use these assets, drag & drop them in any CoreModel or HandPhysicsModel component.

## 8. Community and support
If you'd like to discuss your issues or ideas to improve this project, please join the following Discord server: [VRdevs&testers](https://discord.gg/7kRYjX7).
There is a public channel called #hptk.

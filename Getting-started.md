# Getting started with HPTK

## 1. Obtain HPTK

### Option a. Clone
Clone this repository. To do this, open a command line terminal, rooted on the Assets folder of your Unity project. 
(Hold shift + right click -> Select "Open Powershell Window Here")

Then clone using this command "git clone https://github.com/jorgejgnz/HPTK.git"

    This will clone the master branch of HPTK. This repository does not contain submodules.
	
### Option b. Import package
Download latest released package (.unitypackage).
After that, import it from the Unity Editor by clicking on *Assets/Import package/Custom package*.
Then select the downloaded .unitypackage file.

## 2. Import Oculus Integration
Download [Oculus Integration 20.0](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) from Asset Store or the [Oculus Archive](https://developer.oculus.com/downloads/package/unity-integration/) and import it.
- Drag and drop the Oculus folder into Assets folder.

      This will clone the master branch of HPTK. This repository does not contain submodules.
      Oculus Integration is a dependency for the InputDataProvider OVRSkeletonTracker, which reads hand data from OVRHand and OVRSkeleton components.

## 3. Build Settings (Oculus Quest)
- Switch platfrom to *Android*.
- Set *Texture compression* to *ASTC*.
  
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

XR Settings:
- Virtual Reality Supported: *enabled*.
- Virtual Reality SDKs: Add *Oculus*.
- V2 Signing (Quest): *enabled*.
- Stereo Rendering Mode: *Single Pass*.

Other:
- Scripting backend: *ILCPP*.
- Target architecture: *ARM64*.
- Graphic APIs: Remove *Vulkan* (only *OpenGLES3*).

## 5. Setup a scene with hand tracking support (Oculus Quest)
- Install XR Plugin Management. Add *Oculus* in *Plug-in Providers*.
- Set Stereo Rendering Mode to *Multiview*.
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
There is a public channel called #HPTK.

# Getting started with HPTK

1. Obtain **HPTK**.
1. Import **Oculus Integration**.
1. Configure **Build Settings** (Oculus Quest).
1. Configure **Project Settings** (!).
1. Setup a scene with **hand tracking support** (Oculus Quest).
1. Setup H**PTK specific components**.
1. Modify/Create **HPTK Configuration Assets** (if needed).

Check [Wiki](https://github.com/jorgejgnz/HPTK/wiki/Getting-started) for a detailed step-by-step guide.
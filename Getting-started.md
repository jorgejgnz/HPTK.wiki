# HPTK [![openupm](https://img.shields.io/npm/v/com.jorgejgnz.upm-hptk?label=openupm&registry_uri=https://package.openupm.com)](https://openupm.com/packages/com.jorgejgnz.hptk/)
[![GitHub release (latest SemVer including pre-releases)](https://img.shields.io/github/v/release/jorgejgnz/HPTK?include_prereleases)](https://github.com/jorgejgnz/HPTK/releases)
![](https://img.shields.io/badge/unity-2019.4%20or%20later-green.svg)
[![](https://img.shields.io/github/license/jorgejgnz/HPTK.svg)](https://github.com/jorgejgnz/HPTK/LICENSE.md)
[![](https://img.shields.io/twitter/follow/jorgejgnz.svg?label=Follow&style=social)](https://twitter.com/intent/follow?screen_name=jorgejgnz)


Hand Physics Toolkit (HPTK) is a toolkit to build physical hand-driven interactions in a modular and scalable way. Hand physics and hover/touch/grab detection are modules included. This toolkit can be combined with [MRTK-Quest](https://github.com/provencher/MRTK-Quest) for UI interactions. Only Oculus Quest is supported at the moment.

## Main features
- Data model to access hand components and lerp values to compose gestures and trigger actions.
- State-of-the-art hand physics that can be configured in detail through configuration assets.
- Hover/Touch/Grab detection with support to interactions involving multiple objects and hands.
- Mirrored character (dummy)

## Example project
- You can clone a ready-to-go project at [HPTK-Sample](https://github.com/jorgejgnz/HPTK-Sample).

[![Demo video](./Media/hptk.gif)](https://twitter.com/jorgejgnz/status/1285514990619942912)

# Getting started with HPTK



## 1. Obtain HPTK

### Option a. Clone
Clone this repository. To do this, open a command line terminal, rooted on the Assets folder of your Unity project. 
(Hold shift + right click -> Select "Open Powershell Window Here")

Then clone using this command "git clone https://github.com/jorgejgnz/HPTK.git"

    This will clone the master branch of HPTK. This repository does not contain submodules.
	
### Option b. Import package
Download [latest released package](https://github.com/jorgejgnz/HPTK/releases/tag/0.1.0) (.unitypackage).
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

Other:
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

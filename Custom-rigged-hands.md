# How to set up custom rigged hands

HPTK supports other rigged hands apart from the included ones (from Oculus Package). However, custom rigged hand models have to fulfill some requirements in order to be compatible with HPTK and its modules.

## Requirements
 - Increasing local rotation on Z axis means rotating towards the palm of the hand for every bone of both hands.
 - Wrist right direction (X axis) is looking at the knuckles for Right hand, and looking opposite to them for Left hand.
 - Bones right direction (X axis) is looking at its child bone for Right hand, and looking opposite to it for Left hand.
 - Each finger is required to have a leaf bone that will be considered as finger tip.
 - At least two fingers are required (index and thumb). This makes grabbing possible.
 - For _Automatic Hand Setup_ script to work properly, hand armature is required to follow a defined structure (see **Armature** section).

The following pictures shows expected axis for wrist and bones. Wrists are not rotated or scaled.

<table>
<tr>
<td>
<img src="https://i.imgur.com/PcbwqCD.png" height="300"/>
</td>
<td>
<img src="https://i.imgur.com/C7DCPG8.png" height="300"/>
</td>
</tr>
<tr>
<td align="center">
Included hand armature (Oculus)
</td>
<td align="center">
Simplified hand armature
</td>
</tr>
</table>

## Recommendations for hand tracking
If Input module will be used and its InputDataProvider will get hand data from hand tracking, the following points are highly recomendable:
 - Use an offset for wrists positions. If InputModel's InputDataProvider is getting data from hand tracking, real wrist might not match model's wrist and this can break self-perception and, therefore, breaking immersion.
 - Scale hands to match the size of your users's hands.

## Armature

The following pictures shows the expected hierarchy for hand armatures to be parsed by _Automatic Hand Setup_ component. Armatures with less fingers (at least index and thumb) and less phalanges (at least 1 bone and its fingerTip) are also valid for _Automatic Hand Setup_.

Input module will move wrist. HandPhysics module will make slave's wrist (without offset) to reach master's wrist offset.

> Notice that wrist offset, if used, has to be child of wrist and finger bones have to be children of wrist offset. 

<table>
<tr>
<td>
<img src="https://i.imgur.com/7pow7po.png" height="300"/>
</td>
<td>
<img src="https://i.imgur.com/YLqJdEZ.png" height="300"/>
</td>
</tr>
<tr>
<td align="center">
Armature hierarchy (using offset)
</td>
<td align="center">
Armature hierarchy (without offset)
</td>
</tr>
</table>

## Automatic Hand Setup

HPTK package contains a script to set up all needed from a basic hand armature. This script will create different hand representations with their points, triggers, colliders, ConfigurableJoints, rays and data models (ProxyHandModel, HandModels, FingerModels and BoneModels). This script is a Unity component that you can attach anywhere in the scene. Following points describe some of its parameters:

- **Finger radius:** Radius of the capsule colliders that will be generated for each bone. These colliders can be edited after generation if fine tuning is necessary.
- **Index and Thumb root bones:** First transforms of thumb and index fingers. They are required to be children of wrist (or wrist offset if it's used).
- **ProxyHandModule:** HPTK module prefab that will be instantiated in the generated hand. Included in HPTK package.
- **Default palm mesh:** If there is no specific mesh for palms available, using a Cylinder primitive is highly recommended.
- **Skin physic material:** Physical material that will be applied to generated colliders.
- Children of wrist (or wrist offset if it's used) with child count >0 will be considered as fingers and the children of these fingers can only have one single child recursively (clean branch).
- Generated HandModels will only contain references to FingerModels for Index and Thumb. Other detected fingers will have their generated FingerModels but the references to these FingerModels have to be added in each HandModel manually.
- Master, slave and ghost hands will be generated. If slave or ghost hand representations are not needed, they can be deleted.
> HandModels, FingerModels and BoneModels are also generated as children of ProxyHandModel. If a hand representation is removed, its model has to be removed too.

## How to fix invalid rigged hands (Blender)
If rotating bone axis to match the expected rotation results in undesired mesh deformations, this can indicate that the hand model wasn't properly exported from Blender to Unity or that its armature is not properly configured.

> If the armature already contains bones for finger tips, go to FBX export settings in Blender and disable _Armature / Add leaf bones_ before exporting it to avoid redundant bones for finger tips.

- **Bone rotations match expected rotation but not wrist:** Rotate incorrect bones from _Edit mode_ in Blender and re-export the model.
- **Wrist and bone rotations are exported with a rotation offset:** On FBX export settings in Blender, change _Primary Bone Axis_ and _Secondary Bone Axis_ until bone axis in Unity match aforementioned requirements.

## How to fix full-body avatars (Blebder)
- Most full-body avatars are rigged from a T-Pose so one of the hand sub-armatures (its bones including its wrist) will have to be rotated 180º in _Edit mode_ (Blender) and re-exported.
- _Primary Bone Axis_ as Y axis and _Secondary Bone Axis_ as -X axis is usually valid for Mixamo models.
- If armature doesn't contain bones for finger tips, enable _Armature / Add leaf bones_ in FBX export settings (Blender).

Once imported in Unity, hand sub-armature has to follow these requirements before being parsed by _Automatic Hand Setup_ component:
1. Aforementioned hierarchy is also present for hand armature (sub-armature of the full-body armature).
1. Axis rotations for wrist and bones meet requirements mentioned in previous sections.
1. Finger tips are present and not redundant. They are positioned properly. 

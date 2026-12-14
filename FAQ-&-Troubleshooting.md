Frequently Asked Questions and Troubleshooting  

---

## 🔧 Installation

### Q. Is it necessary to install the plug-in when running a rig created with boneDynamicsNode?  
**A.** Yes. When working with Maya scenes that use boneDynamicsNode, the user must have `boneDynamicsNode.mll` installed and available to load.

If you use the `bdn` helper package for setup, also install the repository `scripts` folder. The helper package can load `boneDynamicsNode.mll` automatically when needed, but the plug-in file itself still must be installed.

### Q. Is the `bdn` Python helper package required when evaluating animation?
**A.** No. The `bdn` package is used for setup and scripted workflows. Animation evaluation only requires the Maya plug-in and the nodes in the scene.

### Q. Is AEboneDynamicsNodeTemplate.mel required?
**A.** No. This file customizes the Attribute Editor layout. It does not affect the operation of boneDynamicsNode itself.

## ▶️ Basic Operation

### Q. The node connections are correct, but the behavior is unnatural.  
**A.** Please check the following:  
- Ensure that **Cached Playback** is disabled.  
- Set "Playback Speed" to **Play Every Frame**.  

### Q. Does the result change with the scene FPS?
**A.** It can. `Fps` is used in delta-time calculations and must match the scene FPS. Since v0.6.0, Damping and Stiffness use 30 FPS as a reference and are corrected by delta time to reduce differences across frame rates. This does not make two simulations exactly identical at every FPS, because the simulation is evaluated frame by frame.

### Q. How can twist be applied?  
**A.** To intentionally add twist, one of the following approaches must be used:  
- Apply twist using the **Rotation Offset**.  
- Add twist downstream of the output.  

The Rotate values resulting from boneDynamicsNode simulation do not include twist; only the bending component is applied, resulting in the shortest rotation. Both methods yield similar results. Select the preferred approach as needed.  

### Q. Applying to a long joint chain causes unstable behavior.  
**A.** Child joints are influenced by their parent joints, resulting in amplified motion in long joint chains. The farther from the root, the greater the movement. This can be mitigated by adjusting parameters.  

For example, for a joint chain consisting of **30 joints**, try the following values:  

- Damping: Around 0.5  
- Elasticity: 500 or higher  
- Stiffness: 0 to 0.3  

### Q. Is it possible to pin the end of a joint chain?  
**A.** No. Currently, pinning the lower end of a joint chain is not supported.  

## 💥 Collision

### Q. Is it possible to add or remove colliders after initial setup?  
**A.** Yes. The attributes for connecting colliders are arrays. Colliders can be added or removed by modifying these array elements, or by using `bdn.connect_colliders()` and `bdn.disconnect_colliders()` in scripted workflows.

### Q. Can collision detection be set as a capsule from start joint to end joint, rather than just using the end joint's radius?  
**A.** Yes. Enable `boneAsCapsule` to detect the bone section as a capsule. `rootRadius` controls the radius near the start joint, and `radius` controls the radius near the end joint.

### Q. Is expcol required for primitive colliders?
**A.** No. Primitive colliders can be created with the dedicated collider nodes included in boneDynamicsNode: `sphereColliderNode`, `capsuleColliderNode`, and `infinitePlaneColliderNode`. The `bdn` helper package provides `bdn.create_sphere_collider()`, `bdn.create_capsule_collider()`, and `bdn.create_infinite_plane_collider()`.
expcol colliders are still supported as compatible inputs, but they are no longer required.

## 🔥 Baking

### Q. The result after baking differs from the result during playback.  
**A.** Ensure that "Playback Speed" is set to **Play Every Frame**. Assuming the bake settings are correct and baking completes successfully, the cause may be related to playback.  

### Q. Is baking required?  
**A.** Yes. Baking is necessary to support the concept of "lightweight simulation." Because the algorithm references the previous state to determine the next, skipping frames will alter the result. During simulation, frames must be processed sequentially, one at a time, accumulating results from the starting frame.  

---

## 📬 How to Submit Questions or Issues

- Create a new issue.  
- Alternatively, contact via [X (@akasaki1211)](https://x.com/akasaki1211).  

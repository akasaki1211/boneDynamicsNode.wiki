This page summarizes the updates listed on the [Releases page](https://github.com/akasaki1211/boneDynamicsNode/releases).  

---
## boneDynamicsNode v0.6.0 / bdn v0.1.3 (2026-12-15)

### boneDynamicsNode
- Fix
    - Fixed unstable capsule-segment collision calculations for degenerate or nearly parallel segments.
    - Reduced FPS-dependent differences in Damping and Stiffness by applying delta-time correction with 30 FPS as the reference.

### bdn
- Features / Modified
    - Added `get_visualizer()` to find the visualizer connected to a dynamics node.
    - Changed to connect the 'expcol' capsules to height-based `capsuleColliderInput`.
    - Disabled `inheritsTransform` on the visualizer transform when creating a visualizer.
- Fix
    - Fixed plugin loading to use the correct plugin name without a file extension.
    - Fixed the creation of a duplicate `boneDynamicsNode` if one is already connected to the bone.

## boneDynamicsNode v0.5.0 / bdn v0.1.0 (2026-07-02)
- Features
    - Added dedicated collider nodes: `sphereColliderNode`, `capsuleColliderNode`, and `infinitePlaneColliderNode`.
    - Added the `boneDynamicsVisualizer` helper node for visualizing collision radius and angle limits in the viewport.
    - Added `capsuleColliderInput`, a new capsule-collider input format that uses a single center matrix, height, and two radius values.
    - Added an option to use the simulated bone section as a capsule shape. (*Experimental)
    - Added the `bdn` python helper package.
- Others
    - Added utilities such as `boneDynamicsUtils` and reorganized the overall C++ code structure.
    - Added `nodeIds.h` to manage Maya Node IDs in one place.
    - Added the Windows batch script `build_win.bat` for building the plug-ins together.

## v0.4.5 (2026-06-22)
- Fix
    - Fixed Linux build errors and warnings.

## v0.4.4 (2026-04-03)
- Features
    - Supported Maya 2027

## v0.4.3 (2025-07-16)
- Fix
    - Fixed an issue where Cached Playback was unconditionally disabled whenever a boneDynamicsNode existed in the scene. Cached Playback is now disabled only when required, based on the `enable` attribute.  

## v0.4.2 (2025-07-14)
- Fix
    - Force disable cached playback

## v0.4.1 (2025‑04‑11)
- Features
    - Supported Maya 2026

## v0.4.0 (2024‑10‑08)
- Features
  - Additional Force: Added a parameter for additional external force. It allows arbitrary external forces like wind to be applied. Unlike gravity, it is affected by mass.  
  - Turbulence Force: Added a vector that changes direction randomly to the external force.  
  - Elastic Force Function (*Experimental): Added selection of formula to apply elasticity to force.  
  - Offset Matrix Weight: Added a weight parameter to the `Offset Matrix`. It is disabled at 0.0 and fully enabled at 1.0.  
- Others
  - AETemplate: The layout of the Attribute Editor is organized.  
  - Sample Scripts (`advanced_usage.py`): It is now possible to specify a node that connects to the additional force. Specify the node name and the initial vector as arguments.  

## v0.3.0 (2024‑07‑29)
- Features
  - Mesh Collision (*Experimental): Any mesh can be used for collisions.  
- Others
  - Refactoring: Simplified angle limit calculations.  
  - Sample Scripts (`advanced_usage.py`): Supports mesh collision.  

## v0.2.1 (2024‑04‑10)
- Fix
  - Fixed an error where sparse collider arrays were not iterated correctly.  
  - Fixed index count error of infinitePlaneCollider in `advanced_usage.py`.  

## v0.2.0 (2024‑03‑30)
- Features
  - Supported Maya 2025  
  - Angle Limitation  
- Fix
  - Fixed an issue where computations were not being performed when connected to the Output Rotate’s child plug.  
  - Fixed the Offset Matrix to ensure it is properly reset at Reset Time.  
  - Corrected the Rotation Offset to reflect at Reset Time.  
  - To achieve better results, corrected the order of calculation of collision and distance constraints.  

## v0.1.0 (2024‑03‑27)
- New Release
- Supported Maya 2022–2024

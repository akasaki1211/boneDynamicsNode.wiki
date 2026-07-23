## Collision Overview

![collision_overview](https://github.com/user-attachments/assets/f830c749-143d-4c52-8283-c3a22a3f527e)

Five types of colliders are supported: **Sphere, Capsule, Infinite Plane, Mesh, and Ground**.

The simulated bone section can collide in two ways:

|Type|Description|Image|
|---|---|---|
|**End sphere**|The default collision shape is a sphere centered at the end joint. Its radius is specified by the `Radius` attribute.|![end_sphere_collision](https://github.com/user-attachments/assets/5e8d0376-1900-4f41-a216-c857cf127f1b)|
|**Bone-as-capsule** _(*Experimental)_|Enable `boneAsCapsule` to use a capsule from the start joint to the end joint.<br>`rootRadius` controls the radius of the start joint, and `Radius` controls the radius of the end joint.<br>_⚠️This option supports only Sphere Colliders and Capsule Colliders._|![bone_as_capsule_collision](https://github.com/user-attachments/assets/16771a7e-5fe1-459e-8702-88ad834984ed)|

If the Radius or collider is too small relative to the bone length, collisions may be missed and objects may pass through the bones. **"Bone-as-Capsule" option addresses this issue.**

![bone_as_capsule](https://github.com/user-attachments/assets/a49cabb2-dc48-441f-adf5-e238a421efbf)

## Visualizing Collision Shapes

Use `boneDynamicsVisualizer` to check collision shapes in the viewport.

```python
# Add visualizer to all boneDynamicsNode
from maya import cmds
import bdn
for bd_node in cmds.ls(type='boneDynamicsNode'):
    bdn.create_visualizer(bd_node)
```

For details, see [Visualizer](./Visualizer).

## Collider Connections

Collider connections are managed as arrays, allowing multiple colliders to be used simultaneously. Ground Collision does not require any connections.

In scripted workflows, `bdn.connect_colliders()` and `bdn.disconnect_colliders()` can be used to manage these connections. Supported inputs include dedicated collider transforms, mesh transforms, and compatible expcol collider nodes.

```python
from maya import cmds
import bdn

# Create dedicated collider nodes
sphere_col, _ = bdn.create_sphere_collider()
capsule_col, _ = bdn.create_capsule_collider()
iplane_col, _ = bdn.create_infinite_plane_collider()

# Create poly torus (This is just a Maya mesh)
torus_mesh, _ = cmds.polyTorus()

# Connect colliders to all boneDynamicsNode
for bd_node in cmds.ls(type='boneDynamicsNode'):
    bdn.connect_colliders(
        bd_node,
        [sphere_col, capsule_col, iplane_col, torus_mesh],
        replace=True
    )

# Disconnect all boneDynamicsNode's colliders
for bd_node in cmds.ls(type='boneDynamicsNode'):
    bdn.disconnect_colliders(bd_node)
```

![collider_connections](https://github.com/user-attachments/assets/6389f624-2a75-4520-ba1c-18bf10d5fb70)


## Primitive Collisions

Primitive colliders can be created with the dedicated collider nodes included in `boneDynamicsNode.mll`:

- `sphereColliderNode`
- `capsuleColliderNode`
- `infinitePlaneColliderNode`

The recommended scripted setup is to create them through the `bdn` helper package:

```python
import bdn

# sphere collider
sphere_col, sphere_shape = bdn.create_sphere_collider(
    radius=3
)

# capsule collider
capsule_col, capsule_shape = bdn.create_capsule_collider(
    height=10,
    radius_a=1.5,
    radius_b=2
)

# infinite plane collider
iplane_col, iplane_shape = bdn.create_infinite_plane_collider()
```

![dedicated_collider](https://github.com/user-attachments/assets/57136d17-c063-4cb9-a94e-dea410761f2c)

Colliders created with [maya_expressionCollision (expcol)](https://github.com/akasaki1211/maya_expressionCollision) are still supported as compatible inputs.

```python
from expcol import collider
collider.sphere()   # Sphere
collider.capsule()  # Capsule
collider.capsule2() # Capsule2 (Individually controllable radius)
collider.iplane()   # Infinite Plane
```

> [!TIP]
> For primitive collisions, only simple numerical values such as "matrix" and "radius" are required as input. **No shape information is needed.** In the following GIF, the position of locator1 is used as the center of the sphere, and the Distance from distanceDimension is used as the radius. Collision is detected as if a sphere exists at that location.
> ![collider_note](https://github.com/user-attachments/assets/8f3ef699-55b7-4997-ac46-ccbf79a16420)

### Sphere

Use `bdn.create_sphere_collider()` to create a dedicated sphere collider node, and connect it using `bdn.connect_colliders()`.

```python
import bdn
sphere_col, _ = bdn.create_sphere_collider()
bdn.connect_colliders('boneDynamicsNode1', [sphere_col], replace=False)
```

For manual or low-level setups, connect the following attributes:

- `Sphere Col Matrix`: Connect the worldMatrix of the sphere collider (used to obtain position and scale).  
- `Sphere Col Radius`: The radius of the sphere collider.  

![sphere](https://github.com/user-attachments/assets/e5948eac-54cb-4896-bcce-31d81b9cd364)

### Capsule

Use `bdn.create_capsule_collider()` to create a dedicated capsule collider node, and connect it using `bdn.connect_colliders()`. This connects through `capsuleColliderInput`.

```python
import bdn
capsule_col, _ = bdn.create_capsule_collider()
bdn.connect_colliders('boneDynamicsNode1', [capsule_col], replace=False)
```

- `Capsule Collider Matrix`: Connect the worldMatrix of the capsule collider transform.
- `Capsule Collider Height`: The capsule height.
- `Capsule Collider Radius A`, `Capsule Collider Radius B`: The radius at each end of the capsule.

![capsule_input](https://github.com/user-attachments/assets/3b4c2365-e628-448a-a4b3-df701c0a7463)

The legacy two-matrix capsule input is still supported for expcol-compatible:

- `Capsule Col Matrix A`, `Capsule Col Matrix B`: Connect the worldMatrix of each end of the capsule collider (used to obtain position and scale).
- `Capsule Col Radius A`, `Capsule Col Radius B`: Connect the radius for each end of the capsule collider.

![capsule](https://github.com/user-attachments/assets/3fd7dbd5-03fc-4fd2-b567-82414b2ad40f)

### Infinite Plane

Use `bdn.create_infinite_plane_collider()` to create a dedicated infinite-plane collider node, and connect it using `bdn.connect_colliders()`.

```python
import bdn
iplane_col, _ = bdn.create_infinite_plane_collider()
bdn.connect_colliders('boneDynamicsNode1', [iplane_col], replace=False)
```

- `Infinite Plane Col Matrix`: Connect the worldMatrix of the infinite plane collider (used to transform the XZ plane).  

![infinite_plane](https://github.com/user-attachments/assets/28d91eba-b32b-4caf-ad0f-93a0a6aa483b)

## Mesh Collision _(*Experimental)_

![mesh_collision](https://github.com/user-attachments/assets/b7294ca7-1505-4033-a018-96ec6b3503de)  

Any mesh can be used as a collider. However, compared to other collider types, mesh collisions are more computationally expensive and less stable, so their use is not recommended.  

- `Mesh Collider`: Connect the worldMesh of any mesh.  
- `Mesh Col Cutoff`: Max distance for mesh collision detection.  

> [!NOTE]
> - This is an **experimental** feature and may be unstable.  
> - All edges of the collision mesh should be set to **soft edges**.  
> - Using a mesh with a large number of polygons will increase processing load.  
> - If the collision mesh is not a closed shape, use `Mesh Col Cutoff` to control the detection range.  
> ![mesh_col_cutoff](https://github.com/user-attachments/assets/805554d6-d260-4542-b58b-0d6e33e2a3f3)  

## Ground Collision

This is a horizontal infinite plane collider. It can be used by simply enabling it and setting the ground height; no connections are required.  

- `Enable Ground Col`: Enable ground collision.  
- `Ground Height`: Height of the ground.  

![ground](https://github.com/user-attachments/assets/13917358-ae05-4068-85b2-6dc48a5f65bb)

## Iterations

The `Iterations` parameter controls collision accuracy. The range is 0 to 10. Setting it to 0 disables collisions. Increasing the value improves accuracy, but may also increase computational load. A value around 5 is generally sufficient.  

![iterations](https://github.com/user-attachments/assets/b17f5084-2cfd-4649-9ad2-f4e08829f378)

# Python Helper Reference

This page provides a reference for the public functions in the `bdn` Python package for **boneDynamicsNode**.

**Source:** [`scripts/bdn` (main branch)](https://github.com/akasaki1211/boneDynamicsNode/tree/main/scripts/bdn)

> [!NOTE]
> This reference reflects the helper package in version **0.1.3**. You can check the installed version with `bdn.__version__`.

## Contents

| Function | Description |
| --- | --- |
| [`create_dynamics_node()`](#create_dynamics_node) | Creates or reuses and connect a dynamics node for one joint section. |
| [`create_sphere_collider()`](#create_sphere_collider) | Create a sphere collider. |
| [`create_capsule_collider()`](#create_capsule_collider) | Create a capsule collider. |
| [`create_infinite_plane_collider()`](#create_infinite_plane_collider) | Create an infinite-plane collider. |
| [`connect_colliders()`](#connect_colliders) | Connect one or more colliders to a dynamics node. |
| [`disconnect_colliders()`](#disconnect_colliders) | Remove collider connections from a dynamics node. |
| [`create_visualizer()`](#create_visualizer) | Create or reuse a viewport visualizer. |
| [`get_visualizer()`](#get_visualizer) | Find the viewport visualizer connected to a dynamics node. |

All functions below can be accessed directly after:

```python
import bdn
```

---

## `create_dynamics_node()`

Creates or reuses a `boneDynamicsNode` and connects it to a joint section.

```python
bdn.create_dynamics_node(
    bone,
    end,
    scalable=False,
    target_bone=None,
    connect_target_scale=False,
    offset_node=None,
    create_visualizer=False,
    colliders=None,
    additional_force_node=None,
    additional_force_init_vec=(0, 0, -1),
    set_name='boneDynamicsNodeSet',
    **kwargs
)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bone` | `str` | Required | Joint driven by the dynamics node. |
| `end` | `str` | Required | Direct child joint defining the end of the simulated section. |
| `scalable` | `bool` | `False` | Connect joint scale-related attributes for per-section scaling. |
| `target_bone` | `str` or `None` | `None` | Node whose `rotate` is connected to the dynamics node's `rotationOffset`. |
| `connect_target_scale` | `bool` | `False` | Also connect `target_bone.scale` to `bone.scale`, when `target_bone` exists. |
| `offset_node` | `str` or `None` | `None` | Node whose world matrix drives `offsetMatrix`. |
| `create_visualizer` | `bool` | `False` | Create and connect a viewport visualizer. |
| `colliders` | `str`, sequence of `str`, or `None` | `None` | Collider transform(s) to connect. |
| `additional_force_node` | `str` or `None` | `None` | Node whose world matrix controls the direction of `additionalForce`. |
| `additional_force_init_vec` | sequence of numbers | `(0, 0, -1)` | Input vector transformed by the additional-force controller. |
| `set_name` | `str` | `'boneDynamicsNodeSet'` | Name of the object set to which the dynamics node is added. An empty string skips this step. |
| `**kwargs` | keyword arguments | - | Initial attribute values applied to the created `boneDynamicsNode`. |

### Returns

`str` - Name of the created `boneDynamicsNode`.

### Example

```python
import bdn

node = bdn.create_dynamics_node(
    bone='joint1',
    end='joint2',
    create_visualizer=True,
    damping=0.2
)
```

### Setting attributes with `**kwargs`

Additional keyword arguments are treated as attribute names and initial values:

```python
node = bdn.create_dynamics_node(
    'joint1',
    'joint2',
    damping=0.2,
    gravity=(0, -9.8, 0)
)
```

The attribute must exist on the dynamics node. Unsupported or failed attribute assignments are reported in Maya's output and skipped by the helper. Refer to the Wiki's dynamics-parameter documentation for available node attributes.

> [!NOTE]
> - `bone` and `end` must both be joints, and `end` must be a **direct child** of `bone`.
> - If a `boneDynamicsNode` is already connected to `bone.rotate` or one of its rotation channels, that node is reused instead of creating a duplicate.
> - The node's `outputRotate` is connected to `bone.rotate`. Existing connections to that destination may be replaced.
> - `fps` is initialized from Maya's current time unit unless specified explicitly in `**kwargs`. It is not automatically kept in sync after creation.
> - `target_bone`, `offset_node`, and `additional_force_node` are connected only when the specified node exists.
> - Specifying `additional_force_node` creates or reuses a `vectorProduct` node to transform the initial force vector.
> - Supplying `colliders` connects those colliders to the newly created dynamics node.

### Getting the visualizer names

`create_dynamics_node()` always returns only the `boneDynamicsNode` name. To get the visualizer transform and shape names, use one of these approaches:

```python
# Case 1: Create the visualizer afterward.
node = bdn.create_dynamics_node(
    'joint1',
    'joint2',
    create_visualizer=False
)
visualizer, visualizer_shape = bdn.create_visualizer(node)

# Case 2: Create it with the dynamics node and look it up afterward.
node = bdn.create_dynamics_node(
    'joint1',
    'joint2',
    create_visualizer=True
)
visualizer, visualizer_shape = bdn.get_visualizer(node)
```

> [!NOTE]
> `create_visualizer()` also returns the existing visualizer if one is already connected, but `get_visualizer()` makes the lookup intent explicit.

---

## `create_sphere_collider()`

Creates a sphere collider transform and shape.

```python
bdn.create_sphere_collider(radius=1.0, *args, **kwargs)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `radius` | `float` | `1.0` | Initial sphere radius. |
| `*args`, `**kwargs` | - | - | Accepted by the function signature but not used by this implementation. |

### Returns

`tuple[str, str]` - `(transform, shape)`

### Example

```python
sphere, sphere_shape = bdn.create_sphere_collider(radius=5.0)
```

---

## `create_capsule_collider()`

Creates a capsule collider transform and shape.

```python
bdn.create_capsule_collider(
    height=1.0,
    radius_a=1.0,
    radius_b=1.0,
    *args,
    **kwargs
)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `height` | `float` | `1.0` | Initial capsule height. |
| `radius_a` | `float` | `1.0` | Radius at the first end. |
| `radius_b` | `float` | `1.0` | Radius at the second end. |
| `*args`, `**kwargs` | - | - | Accepted but not used by this implementation. |

### Returns

`tuple[str, str]` - `(transform, shape)`

### Example

```python
capsule, capsule_shape = bdn.create_capsule_collider(
    height=10.0,
    radius_a=2.0,
    radius_b=1.5
)
```

---

## `create_infinite_plane_collider()`

Creates an infinite-plane collider transform and shape.

```python
bdn.create_infinite_plane_collider(*args, **kwargs)
```

### Parameters

This function has no configurable collider parameters. `*args` and `**kwargs` are accepted but not used.

### Returns

`tuple[str, str]` - `(transform, shape)`

### Example

```python
plane, plane_shape = bdn.create_infinite_plane_collider()
```

---

## `connect_colliders()`

Connects supported collider objects to an existing `boneDynamicsNode`.

```python
bdn.connect_colliders(
    bone_dynamics_node,
    colliders,
    replace=False,
    *args
)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bone_dynamics_node` | `str` | Required | Destination dynamics node. |
| `colliders` | `str` or sequence of `str` | Required | Collider transform(s) or supported mesh transform(s). |
| `replace` | `bool` | `False` | Remove existing collider connections before connecting the supplied objects. |
| `*args` | - | - | Accepted but not used. |

**Supported inputs:**

- `sphereColliderNode` transforms
- `capsuleColliderNode` transforms
- `infinitePlaneColliderNode` transforms
- Mesh transforms
- Supported `expcol` collider nodes (`sphere`, `capsule`, `capsule2`, and `infinitePlane`)

### Returns

`None`

### Example

```python
bdn.connect_colliders(
    node,
    [sphere_collider, capsule_collider],
    replace=True
)
```

> [!NOTE]
> - With `replace=False`, new connections are appended. This function does **not** deduplicate existing collider connections.
> - With `replace=True`, the existing supported collider connections are removed before the new connections are added.
> - A missing or unsupported collider is skipped with a message.
> - An empty `colliders` argument returns immediately, **even if** `replace=True`.

---

## `disconnect_colliders()`

Removes collider connections from a `boneDynamicsNode`.

```python
bdn.disconnect_colliders(
    bone_dynamics_node,
    collider_attributes=None,
    *args
)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bone_dynamics_node` | `str` | Required | Dynamics node whose collider connections are removed. |
| `collider_attributes` | list of `str` or `None` | `None` | Names of collider multi-attributes to clear. `None` clears all supported collider categories. |
| `*args` | - | - | Accepted but not used. |

**collider_attributes**:

- `sphereCollider`
- `capsuleCollider`
- `capsuleColliderInput`
- `infinitePlaneCollider`
- `meshCollider`

### Returns

`None`

### Example

```python
# Disconnect every supported collider category.
bdn.disconnect_colliders(node)

# Disconnect sphere colliders only.
bdn.disconnect_colliders(
    node,
    collider_attributes=['sphereCollider']
)
```

> [!NOTE]
> This removes the corresponding multi-attribute elements and their connections. It does **not** delete the collider objects themselves.

---

## `create_visualizer()`

Creates and connects a viewport visualizer for an existing dynamics node. If a connected visualizer is already found, it is reused.

```python
bdn.create_visualizer(bone_dynamics_node, **kwargs)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bone_dynamics_node` | `str` | Required | Source dynamics node. |
| `**kwargs` | keyword arguments | - | Attribute values to apply to the visualizer shape. |

### Returns

`tuple[str, str]` - `(visualizer_transform, visualizer_shape)`

### Example

```python
visualizer, visualizer_shape = bdn.create_visualizer(node)
```

> [!NOTE]
> - The visualizer receives connections from the source dynamics node for display-related inputs.
> - The visualizer transform has `inheritsTransform` disabled so parent transforms do not affect its display.
> - Calling this function again with the same node normally reuses its existing connected visualizer rather than creating another one.
> - `**kwargs` targets **visualizer shape attributes**, not dynamics node attributes.

---

## `get_visualizer()`

Finds the viewport visualizer connected to a dynamics node without creating one.

```python
bdn.get_visualizer(bone_dynamics_node)
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bone_dynamics_node` | `str` | Required | Dynamics node whose connected visualizer to find. |

### Returns

`tuple[str, str]` - `(visualizer_transform, visualizer_shape)`, or `(None, None)` if no visualizer is connected.

### Example

```python
visualizer, visualizer_shape = bdn.get_visualizer(node)
if visualizer is not None:
    print(visualizer)
```

---

## Complete example

The following example creates a joint section, adds a dynamics node, creates a sphere collider, and connects it.

```python
from maya import cmds
import bdn

cmds.file(new=True, force=True)

cmds.select(clear=True)
bon = cmds.joint(name='joint1', position=(0, 0, 0))
end = cmds.joint(name='joint2', position=(0, 10, 0))

node = bdn.create_dynamics_node(
    bone=bon,
    end=end,
    create_visualizer=True
)

sphere_col, sphere_col_shape = bdn.create_sphere_collider(radius=3.0)
cmds.setAttr(f'{sphere_col}.tx', 2.0)

bdn.connect_colliders(node, sphere_col, replace=True)
```

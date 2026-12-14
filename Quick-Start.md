Pass two parent-child joints to `bdn.create_dynamics_node` to create and connect one `boneDynamicsNode` as shown below.

```python
import bdn
bdn.create_dynamics_node('joint1', 'joint2')
```

This is the minimum setup required for the node to function.

![minimum_required](https://github.com/user-attachments/assets/ba4b181a-befc-4d61-b4eb-fd6f35150d3a)

> [!NOTE]
> - Working units are assumed to be `centimeter` and `degrees`.
> - The `time1` node already exists in the scene. Do not create a new one.
> - For attributes with constant values (such as `Bone Joint Orient`, `End Translate`, etc.), you can disconnect them after making the initial connection.

Move the time slider to frame 1 or later, then test by moving the root joint.

![quick_start](https://github.com/user-attachments/assets/a7805c08-a5b7-487c-ad22-c4baa504c943)

> [!IMPORTANT]
> - Disable "Cached Playback" and set "Playback speed" to **Play every frame**.
> - Set `Fps` on the created node to the Maya scene FPS. `bdn.create_dynamics_node()` initializes this automatically from the scene time unit.

---

For additional settings and requirements, please refer to [Basic Usage](./basic-usage).

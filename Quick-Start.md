In the Node Editor, press the Tab key and create a `boneDynamicsNode`.  
Connect two joints in a parent-child relationship, one boneDynamicsNode, and one time1 node as follows. This is the minimum setup required for the node to work:

- time1's Output Time → `Time`
- Parent joint's Translate → `Bone Translate`
- Parent joint's Joint Orient → `Bone Joint Orient`
- Parent joint's Parent Matrix[0] → `Bone Parent Matrix`
- Parent joint's Parent Inverse Matrix[0] → `Bone Parent Inverse Matrix`
- Child joint's Translate → `End Translate`
- `Output Rotate` → Parent joint's Rotate

> **Note**  
> * The `time1` node already exists in the scene. Be careful not to create a new one.
> * For attributes that don't change values (such as `Bone Joint Orient`, `End Translate`, etc.), you can disconnect them after making the initial connection.

![minimum_required](https://github.com/user-attachments/assets/ba4b181a-befc-4d61-b4eb-fd6f35150d3a)

Move the time slider to frame 1 or later and try moving the root joint.

> **Note**  
> Disable "Cached Playback" and set "Playback speed" to **Play every frame**.

![quick_start](https://github.com/user-attachments/assets/a7805c08-a5b7-487c-ad22-c4baa504c943)

---

For additional settings and requirements, please refer to [Basic Usage](./basic-usage).

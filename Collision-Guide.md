## Collision Overview

![collisions](https://github.com/user-attachments/assets/ad2a70ba-d053-491e-be94-e8a43a345d57)

Five types of colliders are supported: **Sphere, Capsule, Infinite Plane, Mesh, and Ground**.  
Collision detection is performed using a sphere centered at the end joint. The radius of the end joint is specified by the **Radius** attribute.  

- `Radius`: The radius of the end joint.  
- `Iterations`: Increasing this value improves collision accuracy. A recommended value is 3 to 5. Setting this to 0 disables collision.  

![radius](https://github.com/user-attachments/assets/a4d7a904-b30a-407b-a25f-840060304037)

> **Note**  
> If the Radius or collider is too small relative to the bone length, collisions may be missed and objects may pass through the bones.  
> ![pass_through](https://github.com/user-attachments/assets/c1a980fd-56f8-4c14-ba23-8b7435dc92be)

Collider connections are managed as a list, allowing multiple colliders to be used simultaneously. Ground Collision does not require any connections.  

![collider_connections](https://github.com/user-attachments/assets/dcfdd47a-51fc-4a82-b348-5d6f3a32447c)  
![collider_connection_array](https://github.com/user-attachments/assets/f21f883a-162a-4fc5-bd0d-09b2786643e7)  


> **Visualizing the Radius**  
> To visualize the radius, parent a nurbsSphere or implicitSphere to the end joint and connect the Radius attribute.  
> ![visualize_radius](https://github.com/user-attachments/assets/0ae41f99-59a2-459b-8270-8d5fe6cee3e0)  


## Primitive Collisions

Colliders can be created using [maya_expressionCollision (expcol)](https://github.com/akasaki1211/maya_expressionCollision).

```python
from expcol import collider
collider.iplane()   # Infinite Plane
collider.sphere()   # Sphere
collider.capsule()  # Capsule
collider.capsule2() # Capsule2
```

However, using this is not mandatory. For primitive collisions, only simple numerical values such as "position" and "radius" are required as input. No shape information is needed. In the following GIF, the position of locator1 is used as the center of the sphere, and the Distance from distanceDimension is used as the radius. Collision is detected as if a sphere exists at that location.  

![collider_note](https://github.com/user-attachments/assets/8f3ef699-55b7-4997-ac46-ccbf79a16420)

### Sphere

- `Sphere Col Matrix`: Connect the worldMatrix of the sphere collider (used to obtain position and scale).  
- `Sphere Col Radius`: The radius of the sphere collider.  

![sphere](https://github.com/user-attachments/assets/0d15e6ea-d417-4aac-bc52-c5ca6479b1b8)

### Capsule

- `Capsule Col Matrix A`, `Capsule Col Matrix B`: Connect the worldMatrix of each end of the capsule collider (used to obtain position and scale).  
- `Capsule Col Radius A`, `Capsule Col Radius B`: Connect the radius for each end of the capsule collider.  

![capsule](https://github.com/user-attachments/assets/3fd7dbd5-03fc-4fd2-b567-82414b2ad40f)

### Infinite Plane

- `Infinite Plane Col Matrix`: Connect the worldMatrix of the infinite plane collider (used to transform the XZ plane).  

![infinite_plane](https://github.com/user-attachments/assets/2c96a8ec-1863-4308-a204-bc82dad93bf0)  

## Mesh Collision _(*Experimental)_

![mesh_collision](https://github.com/user-attachments/assets/b7294ca7-1505-4033-a018-96ec6b3503de)  

Any mesh can be used as a collider. However, compared to other collider types, mesh collisions are more computationally expensive and less stable, so their use is not recommended.  

- `Mesh Collider`: Connect the worldMesh of any mesh.  
- `Mesh Col Cutoff`: Max distance for mesh collision detection.  

> **Note**  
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

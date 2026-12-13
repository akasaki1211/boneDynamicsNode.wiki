## Basic

### Enable

When this checkbox is disabled, all calculations are bypassed and the output Rotate values will always be [0,0,0].  

### Time

Connect the `Output Time` from the existing `time1` node in the scene. This is used in comparison with **Reset Time** to determine when to reset the pose.  

```python
# Select the time1 node in the scene
from maya import cmds
cmds.select('time1')
```

### Reset Time

When the current frame (=**Time**) is before this value, the simulation will not execute and will reset to the initial pose. This effectively sets the simulation start frame. The initial pose will only reflect the **Rotation Offset** (see [Advanced Features](./Advanced-Features) for details).  

### FPS

Set this to the same FPS as Maya's scene time unit. It is used to calculate $\Delta t$, which controls velocity and force integration.

The result is not exact between all frame rates, but Damping and Stiffness use 30 FPS as a reference so that results change less when switching frame rates. For example, parameter presets created at 30 FPS keep their 30 FPS behavior as a baseline, while 60 FPS is evaluated with a smaller time step. 30 FPS remains the reference point for this correction.

If you use `bdn.create_dynamics_node()`, `Fps` is initialized automatically from the current Maya time unit. Standard units such as Film (24 FPS), PAL (25 FPS), NTSC (30 FPS), PALF (50 FPS), and NTSCF (60 FPS) are recognized. Numeric FPS units are also supported. The value is not updated automatically if you change Maya's scene FPS later, so set `fps` again or update the node attribute when changing the scene time unit.

## Dynamics Parameters

These attributes are related to pseudo-physics simulation. While there are multiple parameters, **Damping** and **Elasticity** (+ **Gravity Multiply**) are the most important.  

### Damping

Reduces velocity. This value determines how much to suppress the current "velocity" obtained from the previous state (previous frame during playback). Range is 0 - 1. Setting it to 0 preserves the velocity as-is, while 1 completely eliminates velocity.  

"Gravity" and "Elastic Force" cannot be completely suppressed, so as long as other forces are applied, it will not stop completely even if it is set to 1.  

The velocity damping factor is corrected by delta time. At 30 FPS, the formula is $v'=v\cdot(1.0-Damping)$; at another FPS, this parameter is evaluated using the 30 FPS reference.

> $v'=v\cdot(1.0-Damping)^{30\cdot\Delta t}$  

![damping](https://github.com/user-attachments/assets/5ebee4c8-301d-4611-952b-c2a259311eca)

### Elasticity

This is the "force that return to the original pose". Range is 0 - ∞. When this value is 0, it will not return to the original pose.  

If gravity is also enabled, need to set a larger Elasticity value to prevent gravity from overpowering it. Conversely, reducing gravity can also be effective. Be careful not to set the value too high as it may cause erratic behavior.  

> $F_{elastic} = ((x^0 - x) \cdot Elasticity) / Mass$  

![elasticity](https://github.com/user-attachments/assets/6535a44d-4554-47f6-9da5-b274df69da64)

#### Elastic Force Function _(*Experimental)_

The type of elastic force calculation.  

- `Linear`: Normal linear elastic force.  
- `Quadratic`: The elastic force increases quadratically when moved away from the original posture.  
- `Cubic`: The elastic force increases **even more** (cubically) when moved away from the original posture.  

### Stiffness

This represents "resistance to movement". It scales the movement amount at each step by this value. Unlike Damping, this suppresses all influences including "Gravity" and "Elastic force". Range is 0 - 1. At 0 there is no effect, and at 1 all movement is completely canceled.  

The stiffness factor is also corrected by delta time. At 30 FPS, Stiffness uses the same effect as before.

> $x^t=x^t+(x^{t-1}-x^t)\cdot(1.0-Stiffness)^{30\cdot\Delta t}$  

![stiffness](https://github.com/user-attachments/assets/73e482bb-97b7-4206-a603-c99506359cfc)

The following shows a comparison with Damping. Since the resulting effects appear similar to Damping, recommend adjusting Damping first.  

![damping_vs_stiffness](https://github.com/user-attachments/assets/3144b84e-0d02-4467-b5c3-7bafe32786dc)

### Mass

Affects "force" calculations. Larger mass require greater force to move, so increasing Mass increases resistance to Elasticity and Additional Force. Range is 0.001 - ∞. If Mass is too small, force effects are maximized and may cause erratic behavior. Normally, there is no need to change from the default value of 1.  

![mass](https://github.com/user-attachments/assets/421bf6d7-2778-4746-bc1e-1be8de7f486a)

### Gravity

Assuming Y-up coordinate system with centimeter units, Gravity defaults to -980[cm] on the Y-axis. **Gravity Multiply** is multiplied by Gravity in the calculation, so it can be used to control the influence of gravity. Gravity is not affected by Mass.  

> $F_{gravity} = Gravity \cdot GravityMultiply$  

![gravity](https://github.com/user-attachments/assets/0e24eee6-b60a-4a7a-98d4-d6a727ed4f6e)

When enabling Gravity, adjust Elasticity accordingly as a counteracting force.  

![gravity_and_elasticity](https://github.com/user-attachments/assets/233ee6ac-a8ac-4ff3-99a9-161446e1094d)

### Additional Force

This allows arbitrary external forces to be applied, such as wind. You can specify any vector. Unlike gravity, this is affected by mass. **Additional Force Scale** is the scaling value for the vector.  

> $F_{add} = (AdditionalForce \cdot AdditionalForceScale) / Mass$  

When using `bdn.create_dynamics_node()`, passing the node name that controls the direction to `additional_force_node` and the initial vector to be controlled to `additional_force_init_vec` will connect the nodes simultaneously with the creation of the `boneDynamicsNode`.

```python
import bdn
bdn.create_dynamics_node(
    "joint1",
    "joint2",
    additional_force_node="wind",       # Node name that controls the direction
    additional_force_init_vec=(0,0,-1), # Initial direction
)
```

![turbulence_wind_settings](https://github.com/user-attachments/assets/c7e80d28-9ae2-41f8-a73f-259a076e891d)  

### Turbulence

Adds a randomly changing directional vector to external forces. Enabling **Enable Turbulence** adds a vector that changes direction randomly to the external force. The change accumulates starting from the Reset Time. Nodes with the same **Turbulence Seed** and **Reset Time** will generate identical turbulence vectors.  

**Turbulence Vector Change Scale** controls the rate of change in the turbulence force vector. **Turbulence Vector Change Max** sets the maximum change in the turbulence force vector.  

> $ChangeVec^t = ChangeVec^{t-1} + Random(-Scale, Scale)$  
> $[-Max < ChangeVec < Max]$  
> $TurbulenceVector^t = TurbulenceVector^{t-1} + ChangeVec$  
> $F_{turbulence} = (TurbulenceVector^t \cdot Strength) / Mass$  

💡Turbulent wind effects can be achieved by combining **Additional Force** and **Turbulence**.  

![turbulence_wind](https://github.com/user-attachments/assets/b32098bf-b734-47e7-bb91-8991881b401a)  

---

For collisions, see [Collision Guide](./Collision-Guide), and for other features, see [Advanced Features](./Advanced-Features).

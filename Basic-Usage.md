**boneDynamicsNode** allows dynamics settings for one section (2 joints) per node. When applying to a joint chain with multiple joints, multiple boneDynamicsNodes are required.

[basic_usage.py](https://github.com/akasaki1211/boneDynamicsNode/blob/main/sample_scripts/basic_usage.py) is a script that applies `bonedynamicsNode` to any joint chain. Select the joint chain from root to tip in order and execute the script.

![basic_usage](https://github.com/user-attachments/assets/4122cb40-ec61-4188-acdb-e7f782afad6f)

## Initial Parameters to Check

- `Enable` : Turning it off disables all calculations.  
- `Reset Time` : Dynamics are disabled when the current frame is equal to or less than this value. In other words, start frame of the simulation.  
- `Fps` : Used to calculate delta time. Enter a value equal to the FPS of the scene. Default is 30.  

For detailed dynamics settings, please refer to [Parameters & Attributes](./parameters-attributes).

## Required Settings

Please check the following settings to ensure correct results:  
- **Disable** "Cached Playback".
- Set "Playback speed" to **Play every frame**.

## Joint Requirements
There are several requirements for joint states, but if you create joints with Create Joints and set Orient Joint, these requirements should normally be met.

- Rotate should be [0,0,0], with only the Joint Orient having a value.
- Do not edit rotatePivot, rotatePivotTranslate, scalePivot, or scalePivotTranslate.  
- Rotate Order is only available for xyz.  
- Rotate Axis should remain [0,0,0].  
- Leave Inherits Transform checked.  
- Leave Offset Parent Matrix at its default value.  
- Receive InverseScale from the parent Scale and leave Segment Scale Compensate checked. Shear not supported.  

![joint_requirements](https://github.com/user-attachments/assets/cd3e0de1-1552-4bb5-a7a8-d51759a0b310)

## Bake to Keyframes
Before rendering, you need to bake to keyframes to finalize the dynamics behavior. To bake, select the joint and execute **Bake Simulation** from the Key menu. Then delete the `boneDynamicsNode`.

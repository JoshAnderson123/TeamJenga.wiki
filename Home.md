Finding the right and left hand cameras on baxter:

Accessing the URDF file with the following path:

`home/grasping_ws/src/baxter_common/baxter_description/urdf/baxter_base/`

 The link and joint descriptions for the left-hand camera are found in:

For the links, lines 967-982 in baxter_base.urdf.xacro:

```
<link name="left_hand_camera">
    <visual>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <geometry>
        <cylinder length="0.01" radius="0.02"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 0.8"/>
      </material>
    </visual>
    <inertial>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <mass value="0.0001"/>
      <inertia ixx="1e-08" ixy="0" ixz="0" iyy="1e-08" iyz="0" izz="1e-08"/>
    </inertial>
 </link>
```


For the joints, lines 1107-1111 in baxter_base.urdf.xacro:

```
<joint name="left_hand_camera" type="fixed">
    <origin rpy="0 0 -1.57079633" xyz="0.03825 0.012 0.015355"/>
    <parent link="left_hand"/>
    <child link="left_hand_camera"/>
  </joint>
```
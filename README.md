# hex_ros_robot_arm
[中文](README_CN.md) | **English**

## Table of Contents

- [1. About](#1-about)
- [2. Package Structure](#2-package-structure)
- [3. Topics](#3-topics)
- [4. Control Modes](#4-control-modes)
- [5. Parameters](#5-parameters)
- [6. Dependencies](#6-dependencies)
- [7. Quick Start](#7-quick-start)
- [8. Quick Test](#8-quick-test)

---

## 1. About

This is the **HEXFELLOW** robotic arm **ROS driver package**.

- **Archer Y6** — 6-DoF arm + gripper, supports MIT/position/end-effector control
- **Firefly Y6** — 6-DoF arm + gripper, structurally consistent with Archer. Two launches: `firefly_y6` and `firefly_y6_h2_40`
- **Hello Y6** — 6-DoF read-only arm (state-only), supports joystick handle and RGB LED

Each node connects to the real controller over WebSocket, subscribes to control commands, and publishes real-time arm state. Supports both **ROS 1** and **ROS 2**.

---

## 2. Package Structure

```
hex_ros_robot_arm/
├── config/                        # Configuration files (one per node)
│   ├── ros1/
│   │   ├── archer_params.yaml     #   Archer Y6 ROS 1 params
│   │   ├── firefly_params.yaml    #   Firefly Y6 ROS 1 params
│   │   └── hello_params.yaml      #   Hello Y6 ROS 1 params
│   └── ros2/
│       ├── archer_params.yaml     #   Archer Y6 ROS 2 params
│       ├── firefly_params.yaml    #   Firefly Y6 ROS 2 params
│       └── hello_params.yaml      #   Hello Y6 ROS 2 params
├── launch/                        # Launch files (one per node)
│   ├── ros1/
│   │   ├── archer_y6.launch          #   Archer Y6 ROS 1 launch
│   │   ├── firefly_y6.launch         #   Firefly Y6 ROS 1 launch
│   │   ├── firefly_y6_h2_40.launch   #   Firefly Y6 H2_40 ROS 1 launch
│   │   └── hello_y6.launch           #   Hello Y6 ROS 1 launch
│   └── ros2/
│       ├── archer_y6.launch.py       #   Archer Y6 ROS 2 launch
│       ├── firefly_y6.launch.py      #   Firefly Y6 ROS 2 launch
│       ├── firefly_y6_h2_40.launch.py  # Firefly Y6 H2_40 ROS 2 launch
│       └── hello_y6.launch.py        #   Hello Y6 ROS 2 launch
├── hex_ros_robot_arm/             # Core source
│   ├── robot_archer_y6.py         #   Archer Y6 main node (control loop + ROS interface)
│   ├── robot_firefly_y6.py        #   Firefly Y6 main node (control loop + ROS interface)
│   ├── robot_hello_y6.py          #   Hello Y6 main node (read-only control loop + ROS interface)
│   ├── utility/                   #   Common DataInterface (Archer / Firefly)
│   └── hello_utils/               #   Hello Y6 DataInterface (read-only + joystick + RGB LED)
├── resource/                      # ament resource marker
├── setup.py                       # Python packaging (3 entry_points)
├── package.xml                    # ROS package manifest (dual-system conditional deps)
└── README.md                      # English documentation
```

---

## 3. Topics

### Archer Y6 / Firefly Y6 (standard arm + gripper)

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| sub | `manip_ctrl` | `hex_ros_msgs/msg/HexRosRoboManipCtrlStamped` | Arm + gripper control command |
| pub | `manip_state` | `hex_ros_msgs/msg/HexRosRoboManipStateStamped` | Arm + gripper state feedback |
| pub | `joint_states` | `sensor_msgs/msg/JointState` | 7 joints (6 arm + 1 gripper) |

### Hello Y6 (read-only arm + joystick + RGB LED)

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| pub | `manip_state` | `hex_ros_msgs/msg/HexRosRoboManipStateStamped` | Arm state feedback (gripper empty) |
| pub | `joint_states` | `sensor_msgs/msg/JointState` | 6 arm joints (no gripper) |
| pub | `joy_state` | `hex_ros_msgs/msg/HexRosTeleopHandleStateStamped` | Joystick handle state (axis_x/y, trigger, buttons W/X/Y/Z) |
| sub | `color_cmd` | `std_msgs/(msg/)ColorRGBA` | RGB LED color command (float 0-1 → int 0-255) |

> [Message Type Description](https://github.com/hexfellow/hex_ros_msgs#public-apis)

### MIT Mode Warning
- Do not use MIT mode unless you know what it is.
- Improper use may cause the robotic arm to move violently or even damage the equipment.

> Operate in a safe area with emergency stop accessible.

---

## 4. Control Modes

### Archer Y6 / Firefly Y6

**Arm control modes:** MIT , JNT (position), EE (end-effector pose)

**Gripper control modes:** MIT , JNT (position), TAU (force/torque)

### Hello Y6

**No control modes.** Hello Y6 is a read-only (state-only) device — it does not accept control commands.

---

## 5. Parameters

### Archer Y6 / Firefly Y6

| Param | Default | Description |
|-------|---------|-------------|
| `ctrl_rate` | 1000.0 | Main control loop rate [Hz] |
| `rate_state` | 1000.0 | State publish rate [Hz] |
| `robot_host` | 192.168.1.100 | Robot controller IP address |
| `robot_port` | 8439 | WebSocket port |
| `robot_frame_id` | `base_link` | Frame ID in state message |
| `robot_grip_type` | `empty` | Gripper type: `gp100`, `gp80`, `gr100`, or `empty` (no gripper) |
| `state_buffer_size` | 200 | Driver state buffer size |
| `sens_ts` | `true` | Use sensor hardware timestamps |
| `robot_enable_kcp` | `true` | Enable the KCP data channel |
| `robot_type` | `""` | Driver variant. Launch sets `Firefly_Y6` or `Firefly_Y6_H2_40` for Firefly; unused for Archer |

### Hello Y6

| Param | Default | Description |
|-------|---------|-------------|
| `ctrl_rate` | 1000.0 | Main control loop rate [Hz] |
| `rate_state` | 1000.0 | State publish rate [Hz] |
| `robot_host` | 192.168.1.100 | Robot controller IP address |
| `robot_port` | 8439 | WebSocket port |
| `robot_frame_id` | `base_link` | Frame ID in state message |
| `state_buffer_size` | 200 | Driver state buffer size |
| `sens_ts` | `true` | Use sensor hardware timestamps |

> Hello Y6 has no `robot_grip_type` parameter (no motorized gripper control).

> The default header provides ROS time; the hardware timestamp is in `manip_state.arm_state.jnt.header.stamp`.

---

## 6. Dependencies

### Python Packages

```shell
pip3 install 'hex-util-msg>=0.1.0a4'
pip3 install 'hex-util-ros>=0.0.1a6'
pip3 install 'hex-util-runtime>=0.0.1a15'
pip3 install 'hex-driver-robot>=0.1.1a4'
```

### ROS Packages

```shell
git clone https://github.com/hexfellow/hex_ros_msgs.git
git clone https://github.com/hexfellow/hex_ros_robot_arm.git
```

---

## 7. Quick Start

### 1. Create Workspace

```shell
mkdir -p catkin_ws/src
cd catkin_ws/src
```

### 2. Clone Repositories

```shell
git clone https://github.com/hexfellow/hex_ros_msgs.git
git clone https://github.com/hexfellow/hex_ros_robot_arm.git
```

### 3. Build

**ROS 1:**

```shell
source /opt/ros/noetic/setup.bash
cd catkin_ws
catkin_make
source devel/setup.bash --extend
```

**ROS 2:**

```shell
source /opt/ros/humble/setup.bash
cd catkin_ws
colcon build
source install/setup.bash --extend
```

### 4. Use

**ROS 1:**

```shell
# ROS 1 — Archer Y6
roslaunch hex_ros_robot_arm archer_y6.launch \
    robot_host:=192.168.1.100 \
    robot_port:=8439 \
    robot_grip_type:=empty

# ROS 1 — Firefly Y6
roslaunch hex_ros_robot_arm firefly_y6.launch \
    robot_host:=192.168.1.100 \
    robot_port:=8439 \
    robot_grip_type:=empty

# ROS 1 — Firefly Y6 H2_40
roslaunch hex_ros_robot_arm firefly_y6_h2_40.launch \
    robot_host:=192.168.1.100 \
    robot_port:=8439 \
    robot_grip_type:=empty

# ROS 1 — Hello Y6 (read-only)
roslaunch hex_ros_robot_arm hello_y6.launch \
    robot_host:=192.168.1.100 \
    robot_port:=8439
```

**ROS 2:**

```shell
# ROS 2 — Archer Y6
ros2 launch hex_ros_robot_arm archer_y6.launch.py \
    robot_host:=192.168.1.100 \
    robot_port:=8439 \
    robot_grip_type:=empty

# ROS 2 — Firefly Y6
ros2 launch hex_ros_robot_arm firefly_y6.launch.py \
    robot_host:=192.168.1.100 \
    robot_port:=8439 \
    robot_grip_type:=empty

# ROS 2 — Firefly Y6 H2_40
ros2 launch hex_ros_robot_arm firefly_y6_h2_40.launch.py \
    robot_host:=192.168.1.100 \
    robot_port:=8439 \
    robot_grip_type:=empty

# ROS 2 — Hello Y6 (read-only)
ros2 launch hex_ros_robot_arm hello_y6.launch.py \
    robot_host:=192.168.1.100 \
    robot_port:=8439
```

> Replace `robot_host` and `robot_port` with your robot controller's actual IP and port.

> `rviz` starts the model display. Default `false`. Archer uses `hex_ros_urdf_archer_y6`. Both Firefly launches use `hex_ros_urdf_firefly_y6_h2_40`. Hello has no rviz.

---

## 8. Quick Test

Use `ros2 topic pub` (ROS 2) or `rostopic pub` (ROS 1) to quickly send control commands. All fields of `HexRosRoboManipCtrlStamped` are written out below; the field not used by a mode is left empty (`[]`).

`arm_ctrl.ctrl_mode`: `0` = NONE, `1` = MIT, `2` = JNT, `3` = EE
`grip_ctrl.ctrl_mode`: `0` = NONE, `1` = MIT, `2` = JNT, `3` = TAU

### MIT mode — arm impedance hold

> **DANGER — MIT mode**: this is a very dangerous mode. `kp` / `kd` are joint stiffness and damping; wrong or oversized gains make the arm jerk violently and may damage the equipment.
> **Do not** use this mode without limits such as position clamping or linear interpolation. When using this mode, keep the emergency stop within reach.

<details>
<summary>Show ROS 2 / ROS 1 commands</summary>


**ROS 2:**

```shell
ros2 topic pub --once /manip_ctrl hex_ros_msgs/msg/HexRosRoboManipCtrlStamped \
'{
  header: {
    stamp: {sec: 0, nanosec: 0},
    frame_id: "arm_link"
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 1,
      grav: {x: 0.0, y: 0.0, z: -9.81},
      jnt: {
        pos: [0.0, -1.5, 3.0, 0.0, 0.0, 0.0],
        vel: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        eff: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        kp: [50.0, 50.0, 50.0, 50.0, 20.0, 20.0],
        kd: [2.5, 2.5, 2.5, 2.5, 1.0, 1.0],
        lim_vel: [],
        lim_acc: []
      },
      pose: {
        position: {x: 0.0, y: 0.0, z: 0.0},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 0,
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      }
    }
  }
}'
```

**ROS 1:**

```shell
rostopic pub --once /manip_ctrl hex_ros_msgs/HexRosRoboManipCtrlStamped "{
  header: {
    stamp: 0,
    frame_id: 'arm_link'
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 1,
      grav: {x: 0.0, y: 0.0, z: -9.81},
      jnt: {
        pos: [0.0, -1.5, 3.0, 0.0, 0.0, 0.0],
        vel: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        eff: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        kp: [50.0, 50.0, 50.0, 50.0, 20.0, 20.0],
        kd: [2.5, 2.5, 2.5, 2.5, 1.0, 1.0],
        lim_vel: [],
        lim_acc: []
      },
      pose: {
        position: {x: 0.0, y: 0.0, z: 0.0},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 0,
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      }
    }
  }
}"
```

</details>

### JNT mode — arm position control

<details>
<summary>Show ROS 2 / ROS 1 commands</summary>

**ROS 2:**

```shell
ros2 topic pub --once /manip_ctrl hex_ros_msgs/msg/HexRosRoboManipCtrlStamped \
'{
  header: {
    stamp: {sec: 0, nanosec: 0},
    frame_id: "arm_link"
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 2,
      grav: {x: 0.0, y: 0.0, z: 0.0},
      jnt: {
        pos: [0.0, -1.3, 2.8, 0.0, 0.0, 0.0],
        vel: [],
        eff: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        kp: [],
        kd: [],
        lim_vel: [1.0],
        lim_acc: [50.0]
      },
      pose: {
        position: {x: 0.0, y: 0.0, z: 0.0},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 0,
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      }
    }
  }
}'
```

**ROS 1:**

```shell
rostopic pub --once /manip_ctrl hex_ros_msgs/HexRosRoboManipCtrlStamped "{
  header: {
    stamp: 0,
    frame_id: 'arm_link'
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 2,
      grav: {x: 0.0, y: 0.0, z: 0.0},
      jnt: {
        pos: [0.0, -1.3, 2.8, 0.0, 0.0, 0.0],
        vel: [],
        eff: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        kp: [],
        kd: [],
        lim_vel: [1.0],
        lim_acc: [50.0]
      },
      pose: {
        position: {x: 0.0, y: 0.0, z: 0.0},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 0,
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      }
    }
  }
}"
```

</details>

### EE mode — arm end-effector pose control

<details>
<summary>Show ROS 2 / ROS 1 commands</summary>

**ROS 2:**

```shell
ros2 topic pub --once /manip_ctrl hex_ros_msgs/msg/HexRosRoboManipCtrlStamped \
'{
  header: {
    stamp: {sec: 0, nanosec: 0},
    frame_id: "arm_link"
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 3,
      grav: {x: 0.0, y: 0.0, z: -9.81},
      jnt: {
        pos: [],
        vel: [],
        eff: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        kp: [],
        kd: [],
        lim_vel: [1.0],
        lim_acc: [50.0]
      },
      pose: {
        position: {x: 0.3, y: 0.0, z: 0.3},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 0,
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      }
    }
  }
}'
```

**ROS 1:**

```shell
rostopic pub --once /manip_ctrl hex_ros_msgs/HexRosRoboManipCtrlStamped "{
  header: {
    stamp: 0,
    frame_id: 'arm_link'
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 3,
      grav: {x: 0.0, y: 0.0, z: -9.81},
      jnt: {
        pos: [],
        vel: [],
        eff: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        kp: [],
        kd: [],
        lim_vel: [1.0],
        lim_acc: [50.0]
      },
      pose: {
        position: {x: 0.3, y: 0.0, z: 0.3},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 0,
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      }
    }
  }
}"
```

</details>

### Gripper — JNT mode (position control)

<details>
<summary>Show ROS 2 / ROS 1 commands</summary>

**ROS 2:**

```shell
ros2 topic pub --once /manip_ctrl hex_ros_msgs/msg/HexRosRoboManipCtrlStamped \
'{
  header: {
    stamp: {sec: 0, nanosec: 0},
    frame_id: "arm_link"
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 0,
      grav: {x: 0.0, y: 0.0, z: 0.0},
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      },
      pose: {
        position: {x: 0.0, y: 0.0, z: 0.0},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 2,
      jnt: {
        pos: [0.8],
        vel: [],
        eff: [1.0],
        kp: [],
        kd: [],
        lim_vel: [1.0],
        lim_acc: []
      }
    }
  }
}'
```

**ROS 1:**

```shell
rostopic pub --once /manip_ctrl hex_ros_msgs/HexRosRoboManipCtrlStamped "{
  header: {
    stamp: 0,
    frame_id: 'arm_link'
  },
  manip_ctrl: {
    arm_ctrl: {
      ctrl_mode: 0,
      grav: {x: 0.0, y: 0.0, z: 0.0},
      jnt: {
        pos: [], vel: [], eff: [], kp: [], kd: [], lim_vel: [], lim_acc: []
      },
      pose: {
        position: {x: 0.0, y: 0.0, z: 0.0},
        orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
      }
    },
    grip_ctrl: {
      ctrl_mode: 2,
      jnt: {
        pos: [0.8],
        vel: [],
        eff: [1.0],
        kp: [],
        kd: [],
        lim_vel: [1.0],
        lim_acc: []
      }
    }
  }
}"
```

> `jnt.lim_vel` / `jnt.lim_acc`: only the first element is used by the driver.
> Gripper JNT mode: `jnt.eff` is the **max torque limit** [Nm], `jnt.lim_vel` is the max speed limit [rad/s].
> `grip_ctrl` is ignored when `robot_grip_type:=empty`.

</details>


# hex_ros_robot_arm
**中文** | [English](README.md)
## 目录

- [1. 包的简介](#1-包的简介)
- [2. 包架构](#2-包架构)
- [3. 话题接口](#3-话题接口)
- [4. 控制模式](#4-控制模式)
- [5. 参数说明](#5-参数说明)
- [6. 依赖关系](#6-依赖关系)
- [7. 快速使用](#7-快速使用)
- [8. 快速测试](#8-快速测试)

---

## 1. 包的简介

这是 **HEXFELLOW** 机械臂的 **ROS 驱动包**

- **Archer Y6** — 6 自由度机械臂 + 夹爪，支持 MIT/位置/末端位姿控制
- **Firefly Y6** — 6 自由度机械臂 + 夹爪，与 Archer 结构一致。两个启动文件：`firefly_y6` 和 `firefly_y6_h2_40`
- **Hello Y6** — 6 自由度只读机械臂（state-only），支持摇杆手柄和 RGB LED

每个节点通过 WebSocket 连接真实控制器，订阅控制指令，发布机械臂实时状态。同时支持 **ROS 1** 和 **ROS 2**。

---

## 2. 包架构

```
hex_ros_robot_arm/
├── config/                        # 参数配置（每个节点独立）
│   ├── ros1/
│   │   ├── archer_params.yaml     #   Archer Y6 ROS 1 参数
│   │   ├── firefly_params.yaml    #   Firefly Y6 ROS 1 参数
│   │   └── hello_params.yaml      #   Hello Y6 ROS 1 参数
│   └── ros2/
│       ├── archer_params.yaml     #   Archer Y6 ROS 2 参数
│       ├── firefly_params.yaml    #   Firefly Y6 ROS 2 参数
│       └── hello_params.yaml      #   Hello Y6 ROS 2 参数
├── launch/                        # 启动文件（每个节点独立）
│   ├── ros1/
│   │   ├── archer_y6.launch          #   Archer Y6 ROS 1 启动
│   │   ├── firefly_y6.launch         #   Firefly Y6 ROS 1 启动
│   │   ├── firefly_y6_h2_40.launch   #   Firefly Y6 H2_40 ROS 1 启动
│   │   └── hello_y6.launch           #   Hello Y6 ROS 1 启动
│   └── ros2/
│       ├── archer_y6.launch.py       #   Archer Y6 ROS 2 启动
│       ├── firefly_y6.launch.py      #   Firefly Y6 ROS 2 启动
│       ├── firefly_y6_h2_40.launch.py  # Firefly Y6 H2_40 ROS 2 启动
│       └── hello_y6.launch.py        #   Hello Y6 ROS 2 启动
├── hex_ros_robot_arm/             # 核心代码
│   ├── robot_archer_y6.py         #   Archer Y6 主节点（控制循环 + ROS 接口）
│   ├── robot_firefly_y6.py        #   Firefly Y6 主节点（控制循环 + ROS 接口）
│   ├── robot_hello_y6.py          #   Hello Y6 主节点（只读控制循环 + ROS 接口）
│   ├── utility/                   #   公共 DataInterface（Archer / Firefly 共用）
│   ├── hello_utils/               #   Hello Y6 DataInterface（只读 + 摇杆 + 灯色）
├── resource/                      # ament 资源文件
├── setup.py                       # Python 打包配置（3 个 entry_point）
├── package.xml                    # ROS 包清单（双系统条件依赖）
└── README.md                      # 英文文档
```

---

## 3. 话题接口

### Archer Y6 / Firefly Y6（标准机械臂 + 夹爪）

| 方向 | 话题 | 类型 | 说明 |
|------|------|------|------|
| 订阅 | `manip_ctrl` | `hex_ros_msgs/msg/HexRosRoboManipCtrlStamped` | 机械臂 + 夹爪控制指令 |
| 发布 | `manip_state` | `hex_ros_msgs/msg/HexRosRoboManipStateStamped` | 机械臂 + 夹爪状态反馈 |
| 发布 | `joint_states` | `sensor_msgs/msg/JointState` | 7 个关节（6 臂 + 1 夹爪） |
### Hello Y6（只读机械臂 + 摇杆手柄 + RGB LED）

| 方向 | 话题 | 类型 | 说明 |
|------|------|------|------|
| 发布 | `manip_state` | `hex_ros_msgs/msg/HexRosRoboManipStateStamped` | 机械臂状态反馈（夹爪为空） |
| 发布 | `joint_states` | `sensor_msgs/msg/JointState` | 6 个臂关节（无夹爪） |
| 发布 | `joy_state` | `hex_ros_msgs/msg/HexRosTeleopHandleStateStamped` | 摇杆手柄状态（axis_x/y、trigger、按钮 W/X/Y/Z） |
| 订阅 | `color_cmd` | `std_msgs/(msg/)ColorRGBA` | RGB LED 颜色指令（float 0-1 → int 0-255） |

> [消息类型描述](https://github.com/hexfellow/hex_ros_msgs#public-apis)

### MIT 模式使用警告
- 除非你知道什么是MIT模式，否则不要使用该模式
- 使用不当可能导致机械臂剧烈运动甚至损坏设备

> 确保在安全区域内运行，并随时准备急停

---

## 4. 控制模式

### Archer Y6 / Firefly Y6

**臂控制模式：** MIT 、JNT（位置）、EE（末端位姿）

**夹爪控制模式：** MIT 、JNT（位置）、TAU（力矩）

### Hello Y6

**无控制模式。** Hello Y6 是只读（state-only）设备，不支持下发控制指令。

---

## 5. 参数说明

### Archer Y6 / Firefly Y6

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `ctrl_rate` | 1000.0 | 主控制循环频率 [Hz] |
| `rate_state` | 1000.0 | 状态发布频率 [Hz] |
| `robot_host` | 192.168.1.100 | 机器人控制器 IP 地址 |
| `robot_port` | 8439 | WebSocket 端口 |
| `robot_frame_id` | `base_link` | 状态消息中的坐标系 |
| `robot_grip_type` | `empty` | 夹爪类型：`gp100`、`gp80`、`gr100` 或 `empty`（无夹爪） |
| `state_buffer_size` | 200 | 驱动状态缓冲区大小 |
| `sens_ts` | `true` | 是否使用传感器硬件时间戳 |
| `robot_enable_kcp` | `true` | 是否启用 KCP 数据通道 |
| `robot_type` | `""` | 驱动型号。Firefly 由 launch 设为 `Firefly_Y6` 或 `Firefly_Y6_H2_40`；Archer 不使用 |

### Hello Y6

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `ctrl_rate` | 1000.0 | 主控制循环频率 [Hz] |
| `rate_state` | 1000.0 | 状态发布频率 [Hz] |
| `robot_host` | 192.168.1.100 | 机器人控制器 IP 地址 |
| `robot_port` | 8439 | WebSocket 端口 |
| `robot_frame_id` | `base_link` | 状态消息中的坐标系 |
| `state_buffer_size` | 200 | 驱动状态缓冲区大小 |
| `sens_ts` | `true` | 是否使用传感器硬件时间戳 |

> Hello Y6 无 `robot_grip_type` 参数（不涉及电机夹爪控制）。


> 默认 header 提供 ROS 时间；硬件时间戳在 `manip_state.arm_state.jnt.header.stamp`。

---

## 6. 依赖关系

### Python 包

```shell
pip3 install 'hex-util-msg>=0.1.0a4'
pip3 install 'hex-util-ros>=0.0.1a6'
pip3 install 'hex-util-runtime>=0.0.1a15'
pip3 install 'hex-driver-robot>=0.1.1a4'
```

### ROS 包

```shell
git clone https://github.com/hexfellow/hex_ros_msgs.git
git clone https://github.com/hexfellow/hex_ros_robot_arm.git
```

---

## 7. 快速使用

### 1. 构建工作空间

```shell
mkdir -p catkin_ws/src
cd catkin_ws/src
```

### 2. 克隆包

```shell
git clone https://github.com/hexfellow/hex_ros_msgs.git
git clone https://github.com/hexfellow/hex_ros_robot_arm.git
```

### 3. 编译包

**ROS 1：**

```shell
source /opt/ros/noetic/setup.bash
cd catkin_ws
catkin_make
source devel/setup.bash --extend
```

**ROS 2：**

```shell
source /opt/ros/humble/setup.bash
cd catkin_ws
colcon build
source install/setup.bash --extend
```

### 4. 使用包

**ROS 1：**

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

# ROS 1 — Hello Y6（只读）
roslaunch hex_ros_robot_arm hello_y6.launch \
    robot_host:=192.168.1.100 \
    robot_port:=8439
```

**ROS 2：**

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

# ROS 2 — Hello Y6（只读）
ros2 launch hex_ros_robot_arm hello_y6.launch.py \
    robot_host:=192.168.1.100 \
    robot_port:=8439
```

> 将 `robot_host` 和 `robot_port` 替换为实际机器人控制器的 IP 和端口。

> `rviz` 打开模型显示，默认 `false`。Archer 使用 `hex_ros_urdf_archer_y6`。两个 Firefly launch 都使用 `hex_ros_urdf_firefly_y6_h2_40`。Hello 没有 rviz。

---

## 8. 快速测试

用 `ros2 topic pub`（ROS 2）或 `rostopic pub`（ROS 1）快速下发控制指令。下面写全了 `HexRosRoboManipCtrlStamped` 的所有字段；当前模式用不到的字段留空（`[]`）。

`arm_ctrl.ctrl_mode`: `0` = NONE, `1` = MIT, `2` = JNT, `3` = EE
`grip_ctrl.ctrl_mode`: `0` = NONE, `1` = MIT, `2` = JNT, `3` = TAU

### MIT 模式 — 臂阻抗保持

> **危险 — MIT 模式**：这是非常危险的模式。`kp` / `kd` 是关节刚度/阻尼，参数不当或过大都会让机械臂剧烈抖动，甚至损坏设备。
> **禁止**在没有限幅、线性插值等限制的情况下使用该模式。使用时请确保随时可以急停。

<details>
<summary>展开 ROS 2 / ROS 1 命令</summary>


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

### JNT 模式 — 臂位置控制

<details>
<summary>展开 ROS 2 / ROS 1 命令</summary>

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

### EE 模式 — 臂末端位姿控制

<details>
<summary>展开 ROS 2 / ROS 1 命令</summary>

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

### 夹爪 — JNT 模式（位置控制）

<details>
<summary>展开 ROS 2 / ROS 1 命令</summary>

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

> `jnt.lim_vel` / `jnt.lim_acc`：驱动只取数组第一个元素。
> 夹爪 JNT 模式：`jnt.eff` 是**最大力矩限制** [Nm]，`jnt.lim_vel` 是最大速度限制 [rad/s]。
> `robot_grip_type:=empty` 时 `grip_ctrl` 会被忽略。

</details>


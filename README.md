# unistackbot_interfaces

**UniStackBot 生态的统一 ROS 2 接口契约仓库**：集中定义上层应用（Python / C++ / VLA / RL / SDK / 监控面板）与底层控制框架 `UnifiedController`、`supervisor_node` 之间通信的全部 ROS 2 `.msg`、`.srv`、`.action` 与共享错误码头文件。

本仓库已彻底脱离运动学/KDL/URDF 与仿真依赖，**内部仅依赖 [unistackbot_common](https://github.com/UniStackBot/unistackbot_common) 中的 `unistackbot_contract`**。只需要订阅机器人状态、发送控制指令、触发急停或读取整机告警的上层客户端，只需拉取本仓与 `unistackbot_common` 即可编译，无需拉取控制框架或模型资产。

```mermaid
flowchart LR
  APP["上层客户端 / VLA / RL / SDK / 业务服务"]
  IF["unistackbot_interfaces<br/>(Command / ControlState / EmergencyStop / Recover / SystemAlert)"]
  CTRL["UniStackBot<br/>(UnifiedController / supervisor_node)"]

  APP <-->|ROS 2 Topic & Service| IF
  IF <--> CTRL
```

---

## 一、核心消息、服务与头文件速览

完整字段语义、状态机流转、拒绝原因码及实时话题约定见主仓权威手册：[对外 ROS 接口规范](https://github.com/UniStackBot/UniStackBot/blob/unistackbot_22.04/docs/architecture/interfaces/external_ros_api.md)。

### 1. 现役统一控制核心接口（`UnifiedController` / `supervisor_node`）

| 类别 | 接口定义 | 典型话题 / 服务名 | 用途 |
|---|---|---|---|
| **控制命令** | [Command.msg](unistackbot_interface/msg/Command.msg) | `/<controller>/command` | 实时流式控制入口（支持 `cmd_type=0` 关节弧度流 `joint_targets`/`values`，以及 `cmd_type=12` 多通道直推 `direct_refs`） |
| **多通道参考** | [InterfaceReference.msg](unistackbot_interface/msg/InterfaceReference.msg) | 嵌套于 `Command.direct_refs` | 逐资源指定 `position`/`velocity`/`effort` 通道与前馈标志，支持混通道与非机械臂形态 |
| **命令身份** | [ControlIdentity.msg](unistackbot_interface/msg/ControlIdentity.msg) | 嵌套于 `Command.identity` | `request_id`、`session_id`、`source_sequence`、`mode_epoch`、`valid_for_ns`（显式 TTL 防陈旧命令） |
| **宿主遥测** | [ControlState.msg](unistackbot_interface/msg/ControlState.msg) | `/<controller>/state` | 锚定状态、`observation_names`/`observation_values`、保护/急停锁存原因、停止阶段与最近回执 |
| **事务提交** | [SubmitCommand.srv](unistackbot_interface/srv/SubmitCommand.srv) | `/<controller>/submit_command` | 与 `/<controller>/command` 共用同一受理器，同步返回受理结果与 `reason_code` |
| **回执查询** | [CommandReceipt.srv](unistackbot_interface/srv/CommandReceipt.srv) | `/<controller>/command_receipt` | 按 `request_id` 查询命令受理/执行回执账本 |
| **安全急停** | [EmergencyStop.srv](unistackbot_interface/srv/EmergencyStop.srv) | `/<controller>/emergency_stop` | 不断使能逐资源急停（`enable=true` 锁存并拒收新控，返回 `reason_code=13`；`false` 仅撤除激活态，不自动解闩） |
| **安全恢复** | [Recover.srv](unistackbot_interface/srv/Recover.srv) | `/<controller>/recover` | 两步恢复的第二步：确认撤除急停后清保护并按当前实测位置重新锚定 |
| **整机告警** | [SystemAlert.msg](unistackbot_interface/msg/SystemAlert.msg) | `/supervisor/alerts` | 聚合多控制器（HOST）、逐关节失鲜（DEVICE）与总线状态（BUS）三域整机健康告警 |

### 2. 扩展任务与兼容接口

- **规划与末端扩展**：[EndEffectorTarget.msg](unistackbot_interface/msg/EndEffectorTarget.msg)、[EndEffectorOffset.msg](unistackbot_interface/msg/EndEffectorOffset.msg)、[PlanStatus.msg](unistackbot_interface/msg/PlanStatus.msg)、[PlanFinalState.msg](unistackbot_interface/msg/PlanFinalState.msg)、[JointPlan.action](unistackbot_interface/action/JointPlan.action)、[CartesianPlan.action](unistackbot_interface/action/CartesianPlan.action)、[CartesianPlanOffset.action](unistackbot_interface/action/CartesianPlanOffset.action)
- **状态与扩展服务**：[MotorStatus.msg](unistackbot_interface/msg/MotorStatus.msg)、[RobotStatus.msg](unistackbot_interface/msg/RobotStatus.msg)、[WrenchStatus.msg](unistackbot_interface/msg/WrenchStatus.msg)、[WheelTwist.msg](unistackbot_interface/msg/WheelTwist.msg)、[SetControlMode.srv](unistackbot_interface/srv/SetControlMode.srv)、[SetMotorInhibitPolicy.srv](unistackbot_interface/srv/SetMotorInhibitPolicy.srv)、[GetMotorInhibitPolicy.srv](unistackbot_interface/srv/GetMotorInhibitPolicy.srv)、[LookupTransform.srv](unistackbot_interface/srv/LookupTransform.srv) 等
- **共享 C++ 头文件**：[error_codes.hpp](unistackbot_interface/include/unistackbot_interface/error_codes.hpp)（三域 `ErrCode` 枚举）、[joint_capacity.hpp](unistackbot_interface/include/unistackbot_interface/joint_capacity.hpp)、[robot_command.hpp](unistackbot_interface/include/unistackbot_interface/robot_command.hpp)、[robot_feedback.hpp](unistackbot_interface/include/unistackbot_interface/robot_feedback.hpp)、[sim_result.hpp](unistackbot_interface/include/unistackbot_interface/sim_result.hpp)

---

## 二、快速构建与验证

前置依赖：Ubuntu 22.04 + ROS 2 Humble；内部仅需同工作区中存在 [unistackbot_common](https://github.com/UniStackBot/unistackbot_common)（提供 `unistackbot_contract`）。

```bash
mkdir -p ws/src && cd ws/src
git clone -b unistackbot_22.04 git@github.com:UniStackBot/unistackbot_common.git
git clone -b unistackbot_22.04 git@github.com:UniStackBot/unistackbot_interfaces.git

cd ..
source /opt/ros/humble/setup.bash
colcon build --packages-up-to unistackbot_interface
source install/setup.bash

# 运行 C++ 契约布局单测
ctest --test-dir build/unistackbot_interface -R '^interface_contract$' --output-on-failure

# 查看生成的 ROS 2 接口定义
ros2 interface show unistackbot_interface/msg/Command
ros2 interface show unistackbot_interface/msg/ControlState
ros2 interface show unistackbot_interface/srv/EmergencyStop
```

---

## 三、上游客户端快速接入示例（Python）

编译并 `source install/setup.bash` 后，即可在任意外部 Python / PyTorch / VLA / RL 进程中直接导入消息与服务：

```python
from unistackbot_interface.msg import Command, ControlState, InterfaceReference
from unistackbot_interface.srv import EmergencyStop, Recover, SubmitCommand
```

完整可运行的外部闭环与连续弧度流客户端示例见主仓 [unistackbot_demo](https://github.com/UniStackBot/UniStackBot/tree/unistackbot_22.04/unistackbot_demo)。

---

## 四、目录结构

```text
unistackbot_interfaces/
├── LICENSE
├── README.md
└── unistackbot_interface/
    ├── CMakeLists.txt
    ├── package.xml
    ├── README.md
    ├── include/unistackbot_interface/  # 共享错误码与契约头文件
    ├── msg/                            # 18 个 ROS 2 消息定义
    ├── srv/                            # 12 个 ROS 2 服务定义
    ├── action/                         # 3 个 ROS 2 动作定义
    └── test_contract.cpp               # 接口结构静态布局单测
```

---

## 五、UniStackBot 生态仓库导航

| 仓库 | 定位 |
|---|---|
| [unistackbot_common](https://github.com/UniStackBot/unistackbot_common) | 零 ROS 实时基础组件与 ABI v5 控制算法契约 |
| [unistackbot_interfaces](https://github.com/UniStackBot/unistackbot_interfaces)（本仓） | ROS 2 消息、服务与动作定义 |
| [unistackbot_hardware](https://github.com/UniStackBot/unistackbot_hardware) | 零 ROS 硬件总线、电机协议与安全状态机 |
| [unistackbot_robots](https://github.com/UniStackBot/unistackbot_robots) | 开源多形态机器人 URDF / MuJoCo 模型资产 |
| [UniStackBot](https://github.com/UniStackBot/UniStackBot) | 控制框架主仓（UnifiedController、仿真、统一启动与全栈验收） |
| [unistackbot_algorithms](https://github.com/UniStackBot/unistackbot_algorithms) | 官方通用运动学与参考求解器 |

## 许可证

本仓库采用 [Apache-2.0](LICENSE) 许可证。

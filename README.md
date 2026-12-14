# unistackbot_interfaces

[unistackbot_interface](unistackbot_interface/README.md) 集中维护 ROS 2 [消息](unistackbot_interface/msg/)、[服务](unistackbot_interface/srv/)、[动作](unistackbot_interface/action/)和共享类型。Command 与 ControlState 连接上层程序及宿主，SubmitCommand、EmergencyStop 和 Recover 提供命令准入、停止与恢复服务。

内部仅依赖 [unistackbot_common](https://github.com/UniStackBot/unistackbot_common) 提供的 unistackbot_contract。将两个仓库放到同一个工作区的 src 下，在工作区根目录执行以下命令。

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-up-to unistackbot_interface
source install/setup.bash
ctest --test-dir build/unistackbot_interface -R '^interface_contract$' --output-on-failure
ros2 interface show unistackbot_interface/msg/Command
```

详细字段见[对外接口手册](https://github.com/UniStackBot/UniStackBot/blob/unistackbot_22.04/docs/architecture/interfaces/external_ros_api.md)。

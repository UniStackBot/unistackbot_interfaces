cmake_minimum_required(VERSION 3.8)
project(unistackbot_interface)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
	add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(std_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
# 算法域词汇引用 (2026-11-02 Redundancy/IkResult 迁 SDK 后): robot_command.hpp 的
find_package(unistackbot_contract REQUIRED)
find_package(builtin_interfaces REQUIRED)

# Public messages and services
set(INTERFACE_FILES
    msg/CollisionStatus.msg
    msg/Command.msg
    msg/ControlIdentity.msg
    msg/ControlState.msg
    msg/EndEffectorOffset.msg
    msg/EndEffectorTarget.msg
    msg/InterfaceReference.msg
    msg/MotorStatus.msg
    msg/PlanFinalState.msg
    msg/PlanStatus.msg
    msg/RobotStatus.msg
    msg/SystemAlert.msg
    msg/WheelTwist.msg
    msg/WrenchStatus.msg
    srv/CommandReceipt.srv
    srv/EmergencyStop.srv
    srv/Recover.srv
    srv/SubmitCommand.srv
)
if(INTERFACE_FILES)
	rosidl_generate_interfaces(${PROJECT_NAME} ${INTERFACE_FILES}
		DEPENDENCIES std_msgs geometry_msgs builtin_interfaces
	)
	ament_export_dependencies(rosidl_default_runtime)
endif()

# rosidl exports its own generated include root. Export handwritten headers
# as a target too so target-based consumers receive both include roots.
add_library(headers INTERFACE)
target_link_libraries(headers INTERFACE unistackbot_contract::unistackbot_contract)
target_include_directories(headers INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)
install(TARGETS headers EXPORT export_headers)
ament_export_targets(export_headers)

install(DIRECTORY include/
	DESTINATION include
)
# 契约头对消费方可见 (rosidl 生成头由 rosidl 管道导出, 纯 C++ 头需显式导出)
ament_export_include_directories(include)
ament_export_dependencies(rclcpp std_srvs std_msgs geometry_msgs unistackbot_contract)

if(BUILD_TESTING)
  add_executable(test_interface_contract test_contract.cpp)
  target_link_libraries(test_interface_contract PRIVATE headers)
  add_test(NAME interface_contract COMMAND test_interface_contract)
	find_package(ament_lint_auto REQUIRED)
	ament_lint_auto_find_test_dependencies()
endif()

ament_package()

cmake_minimum_required(VERSION 3.8)
project(cnc_interfaces)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(geometry_msgs REQUIRED)

# Only the two types from ARCHITECTURE.md §4; everything else uses standard ROS types.
rosidl_generate_interfaces(${PROJECT_NAME}
  "action/MoveTo.action"
  "srv/StringCommand.srv"
  DEPENDENCIES geometry_msgs
)

ament_export_dependencies(rosidl_default_runtime)
ament_package()

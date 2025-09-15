cmake_minimum_required(VERSION 3.5)
project(spire2_interface)

find_package(ament_cmake REQUIRED)
find_package(rcl_interfaces REQUIRED)
find_package(action_msgs REQUIRED)
find_package(builtin_interfaces REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)

# Générer vos actions
rosidl_generate_interfaces(${PROJECT_NAME}
  "action/GenericSkill.action"
  "action/TeachingSession.action"
  "srv/AddPose.srv"
  "srv/RemovePose.srv"
  "srv/CheckPose.srv"
  DEPENDENCIES
    rcl_interfaces
    action_msgs
    builtin_interfaces
    geometry_msgs
)

ament_export_dependencies(rosidl_default_runtime)
ament_package()

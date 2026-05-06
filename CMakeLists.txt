cmake_minimum_required(VERSION 3.8)
project(ros_common_srvs)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/SetFloat32.srv"
  "srv/SetFloat64.srv"
  "srv/SetInt8.srv"
  "srv/SetInt16.srv"
  "srv/SetInt32.srv"
  "srv/SetInt64.srv"
  "srv/SetUInt8.srv"
  "srv/SetUInt16.srv"
  "srv/SetUInt32.srv"
  "srv/SetUInt64.srv"
  "srv/SetString.srv"
)

ament_export_dependencies(rosidl_default_runtime)

ament_package()

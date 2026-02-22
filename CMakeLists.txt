cmake_minimum_required(VERSION 3.5)
project(lidar_imu_init)
# Option to enable/disable Livox support
option(ENABLE_LIVOX "Enable Livox LiDAR support" OFF) # Default to OFF
SET(CMAKE_BUILD_TYPE "Release")

ADD_COMPILE_OPTIONS(-std=c++17)
set(CMAKE_CXX_FLAGS "-std=c++17 -O3")

add_definitions(-DROOT_DIR=\"${CMAKE_CURRENT_SOURCE_DIR}/\")

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fexceptions")
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++17 -pthread -fexceptions")

message("Current CPU architecture: ${CMAKE_SYSTEM_PROCESSOR}")
if(CMAKE_SYSTEM_PROCESSOR MATCHES "(x86)|(X86)|(amd64)|(AMD64)" )
  include(ProcessorCount)
  ProcessorCount(N)
  message("Processer number:  ${N}")
  if(N GREATER 4)
    add_definitions(-DMP_EN)
    add_definitions(-DMP_PROC_NUM=3)
    message("core for MP: 3")
  elseif(N GREATER 3)
    add_definitions(-DMP_EN)
    add_definitions(-DMP_PROC_NUM=2)
    message("core for MP: 2")
  else()
    add_definitions(-DMP_PROC_NUM=1)
  endif()
else()
  add_definitions(-DMP_PROC_NUM=1)
endif()

find_package(OpenMP QUIET)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${OpenMP_CXX_FLAGS}")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS}   ${OpenMP_C_FLAGS}")

find_package(PythonLibs REQUIRED)
find_path(MATPLOTLIB_CPP_INCLUDE_DIRS "matplotlibcpp.h")

find_package(catkin REQUIRED COMPONENTS
  geometry_msgs
  nav_msgs
  sensor_msgs
  roscpp
  rospy
  std_msgs
  pcl_ros
  tf
  #livox_ros_driver
  message_generation
  eigen_conversions
)

if(ENABLE_LIVOX)
  find_package(catkin REQUIRED COMPONENTS livox_ros_driver)
  add_definitions(-DENABLE_LIVOX_SUPPORT)
  # Ensure catkin variables are updated if necessary, often find_package does this.
endif()

find_package(Eigen3 REQUIRED)
find_package(PCL 1.8 REQUIRED)
find_package(CUDAToolkit QUIET)
find_package(Ceres REQUIRED)

message(Eigen: ${EIGEN3_INCLUDE_DIR})

add_message_files(
  FILES
  Pose6D.msg
  States.msg
)

include_directories(
     ../../devel/include
	${catkin_INCLUDE_DIRS}
  ${EIGEN3_INCLUDE_DIR}
  ${PCL_INCLUDE_DIRS}
  ${PYTHON_INCLUDE_DIRS}
  ${CERES_INCLUDE_DIRS}
  "/usr/local/lib/python3.8/dist-packages/numpy/core/include"
  include)

generate_messages(
 DEPENDENCIES
 geometry_msgs
)

catkin_package(
  CATKIN_DEPENDS geometry_msgs nav_msgs roscpp rospy std_msgs message_runtime
  DEPENDS EIGEN3 PCL
  INCLUDE_DIRS
)

add_executable(li_init
        src/laserMapping.cpp
        include/ikd-Tree/ikd_Tree.cpp
        include/LI_init/LI_init.cpp
        src/preprocess.cpp)

# Link Ceres 2.2 explicitly using full paths. Catkin uses old CMake infrastructure
# that does not expand imported targets (Ceres::ceres) in target_link_libraries,
# so we must resolve to concrete library paths manually.
# The CUDA libs are required because Ceres 2.2 was built with CUDA support.
set(CERES_22_LIBS
  /usr/local/lib/libceres.a
  /usr/local/lib/libceres_cuda_kernels.a
  /usr/local/cuda-11.4/targets/aarch64-linux/lib/libcublas.so
  /usr/local/cuda-11.4/targets/aarch64-linux/lib/libcudart.so
  /usr/local/cuda-11.4/targets/aarch64-linux/lib/libcusolver.so
  /usr/local/cuda-11.4/targets/aarch64-linux/lib/libcusparse.so
  /usr/lib/aarch64-linux-gnu/libglog.so
  /usr/lib/aarch64-linux-gnu/libcholmod.so
  /usr/lib/aarch64-linux-gnu/liblapack.so
  /usr/lib/aarch64-linux-gnu/libblas.so
  /usr/lib/aarch64-linux-gnu/libmetis.so
)

target_link_libraries(li_init
  ${CERES_22_LIBS}
  ${catkin_LIBRARIES}
  ${PCL_LIBRARIES}
  ${PYTHON_LIBRARIES})
target_include_directories(li_init PRIVATE ${PYTHON_INCLUDE_DIRS})





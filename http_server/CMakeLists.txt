# CMakeList.txt: http_server 的 CMake 项目，在此处包括源代码并定义
# 项目特定的逻辑。
#

# 将源代码添加到此项目的可执行文件。

# find_package(fmt REQUIRED)

# include_directories(/usr/include)
#set(CMAKE_TOOLCHAIN_FILE "/opt/vcpkg/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")

add_executable (http_server "http_server.cpp" "http_server.h")

find_package(Threads REQUIRED)
target_link_libraries(http_server PRIVATE Threads::Threads)

find_package(fmt CONFIG REQUIRED)
target_link_libraries(http_server PRIVATE fmt::fmt)


if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET http_server PROPERTY CXX_STANDARD 20)
endif()

# TODO: 如有需要，请添加测试并安装目标。

cmake_minimum_required(VERSION 4.0)

project(cubic-splines
    VERSION 0.1
    LANGUAGES CXX
)

# C++23 standard (equivalent to cpp_std=c++23)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Dependencies
find_package(Microsoft.GSL CONFIG REQUIRED)
find_package(Boost 1.92.0 REQUIRED COMPONENTS program_options)

# Subproject dependencies
add_subdirectory(subprojects/thomas)
add_subdirectory(subprojects/grid)

# Create an interface target to group common includes, deps, and warning flags
add_library(common_deps INTERFACE)
target_include_directories(common_deps INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include")
target_link_libraries(common_deps INTERFACE
    Microsoft.GSL::GSL
    Boost::program_options
    thomas
    grid
)

# Warning level 3 equivalent
if(MSVC)
    target_compile_options(common_deps INTERFACE /W4)
else()
    target_compile_options(common_deps INTERFACE -Wall -Wextra -Wpedantic)
endif()

# Executables
set(TARGETS
    part-a
    part-b
    part-c
    e-find
    critical
)

foreach(target ${TARGETS})
    add_executable(${target} "src/${target}.cpp")
    target_link_libraries(${target} PRIVATE common_deps)
endforeach()

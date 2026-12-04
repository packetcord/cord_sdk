cmake_minimum_required(VERSION 3.16)
project(cord_flow C)

if(CMAKE_C_COMPILER_ID STREQUAL "GNU" AND CMAKE_C_COMPILER_VERSION VERSION_LESS "9.1")
    set(CMAKE_C_STANDARD 11 CACHE STRING "" FORCE)
else()
    set(CMAKE_C_STANDARD 23 CACHE STRING "" FORCE)
endif()
set(CMAKE_C_STANDARD_REQUIRED ON)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(ENABLE_DPDK_DATAPLANE "Enable DPDK dataplane support" OFF)
option(ENABLE_XDP_DATAPLANE "Enable AF_XDP dataplane support" OFF)
option(BUILD_APPS "Build example applications in apps/" ON)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/*.c")

if(NOT ENABLE_DPDK_DATAPLANE)
    list(FILTER SOURCES EXCLUDE REGEX ".*/dpdk/.*\\.c$")
endif()

if(NOT ENABLE_XDP_DATAPLANE)
    list(FILTER SOURCES EXCLUDE REGEX ".*/xdp/.*\\.c$")
endif()

add_library(cord_flow STATIC ${SOURCES})

target_include_directories(cord_flow
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include/cord_flow>
        $<INSTALL_INTERFACE:include>
        $<INSTALL_INTERFACE:include/cord_flow>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

if(ENABLE_DPDK_DATAPLANE)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(DPDK REQUIRED IMPORTED_TARGET libdpdk)

    find_library(NUMA_LIBRARY NAMES numa REQUIRED)

    message(STATUS "DPDK found: ${DPDK_VERSION}")
    message(STATUS "DPDK include dirs: ${DPDK_INCLUDE_DIRS}")
    message(STATUS "DPDK library dirs: ${DPDK_LIBRARY_DIRS}")
    message(STATUS "DPDK libraries: ${DPDK_LIBRARIES}")
    message(STATUS "libnuma: ${NUMA_LIBRARY}")

    target_compile_definitions(cord_flow
        PUBLIC ENABLE_DPDK_DATAPLANE
        PRIVATE _POSIX_C_SOURCE=200809L _GNU_SOURCE
    )
    target_link_libraries(cord_flow
        PUBLIC PkgConfig::DPDK "${NUMA_LIBRARY}"
    )
endif()

if(ENABLE_XDP_DATAPLANE)
    find_library(XDP_LIBRARY NAMES xdp REQUIRED)
    find_library(BPF_LIBRARY NAMES bpf REQUIRED)

    message(STATUS "AF_XDP support enabled")
    message(STATUS "libxdp: ${XDP_LIBRARY}")
    message(STATUS "libbpf: ${BPF_LIBRARY}")

    target_compile_definitions(cord_flow PUBLIC ENABLE_XDP_DATAPLANE)
    target_link_libraries(cord_flow PUBLIC "${XDP_LIBRARY}" "${BPF_LIBRARY}")
endif()

if(BUILD_APPS AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/apps/CMakeLists.txt")
    add_subdirectory(apps)
endif()

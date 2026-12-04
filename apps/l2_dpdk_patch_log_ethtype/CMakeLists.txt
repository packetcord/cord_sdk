set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

add_executable(l2_dpdk_patch_log_ethtype_app l2_dpdk_patch_log_ethtype_main.c)

find_package(PkgConfig REQUIRED)
pkg_check_modules(DPDK REQUIRED libdpdk)

target_link_libraries(l2_dpdk_patch_log_ethtype_app
    PRIVATE
        cord_flow
        ${DPDK_LIBRARIES}
)

target_include_directories(l2_dpdk_patch_log_ethtype_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
        ${DPDK_INCLUDE_DIRS}
)

target_compile_options(l2_dpdk_patch_log_ethtype_app
    PRIVATE
        ${DPDK_CFLAGS_OTHER}
)

target_link_directories(l2_dpdk_patch_log_ethtype_app
    PRIVATE
        ${DPDK_LIBRARY_DIRS}
)

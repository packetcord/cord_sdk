set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBBPF REQUIRED libbpf)

add_executable(l2_xdp_ebpf_app l2_xdp_ebpf_main.c)

target_link_libraries(l2_xdp_ebpf_app
    PRIVATE
        cord_flow
        ${LIBBPF_LIBRARIES}
)

target_include_directories(l2_xdp_ebpf_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
        ${LIBBPF_INCLUDE_DIRS}
)

target_compile_definitions(l2_xdp_ebpf_app
    PRIVATE
        ${LIBBPF_CFLAGS_OTHER}
        ENABLE_XDP_DATAPLANE
)

target_link_directories(l2_xdp_ebpf_app
    PRIVATE
        ${LIBBPF_LIBRARY_DIRS}
)

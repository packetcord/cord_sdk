cmake_minimum_required(VERSION 3.24)
project(PacketCord LANGUAGES C)

set(CMAKE_C_STANDARD 23 CACHE STRING "" FORCE)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS OFF  CACHE BOOL   "" FORCE)

add_subdirectory(l2_switch)
add_subdirectory(l3_router)
add_subdirectory(l2_patch)
add_subdirectory(l2_patch_log_ethtype)
add_subdirectory(l2_patch_dot1q)
add_subdirectory(l2_patch_cbpf)

if(ENABLE_EBPF)
  add_subdirectory(l2_patch_ebpf)
endif()

add_subdirectory(l2_tpacketv3_patch)
add_subdirectory(l2_tpacketv3_patch_log_ethtype)

if(ENABLE_DPDK_DATAPLANE)
  add_subdirectory(l2_dpdk_patch)
  add_subdirectory(l2_dpdk_patch_log_ethtype)
  add_subdirectory(l2_dpdk_patch_workers)
endif()

if(ENABLE_XDP_DATAPLANE)
  add_subdirectory(l2_xdp_patch)
  add_subdirectory(l2_xdp_patch_log_ethtype)

  if(ENABLE_EBPF)
    add_subdirectory(l2_xdp_ebpf)
  endif()
endif()

add_subdirectory(l3_udp_tunnel)
add_subdirectory(l3_tcp_tunnel)
add_subdirectory(l3_sctp_tunnel)
#add_subdirectory(l3_pseudo_tunnel)

if(ENABLE_OPENCL)
  add_subdirectory(ids_opencl)
endif()

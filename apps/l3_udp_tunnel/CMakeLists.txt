set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

add_executable(l3_udp_tunnel_tep_a_app l3_udp_tunnel_tep_a_main.c)
add_executable(l3_udp_tunnel_tep_b_app l3_udp_tunnel_tep_b_main.c)

target_link_libraries(l3_udp_tunnel_tep_a_app
    PRIVATE
        cord_flow
)

target_link_libraries(l3_udp_tunnel_tep_b_app
    PRIVATE
        cord_flow
)

target_include_directories(l3_udp_tunnel_tep_a_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

target_include_directories(l3_udp_tunnel_tep_b_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

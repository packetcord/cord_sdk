set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

add_executable(l3_sctp_tunnel_tep_c_app l3_sctp_tunnel_tep_c_main.c)
add_executable(l3_sctp_tunnel_tep_s_app l3_sctp_tunnel_tep_s_main.c)

target_link_libraries(l3_sctp_tunnel_tep_c_app
    PRIVATE
        cord_flow
)

target_link_libraries(l3_sctp_tunnel_tep_s_app
    PRIVATE
        cord_flow
)

target_include_directories(l3_sctp_tunnel_tep_c_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

target_include_directories(l3_sctp_tunnel_tep_s_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

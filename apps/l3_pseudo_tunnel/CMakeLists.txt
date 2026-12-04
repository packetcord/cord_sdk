set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

add_executable(l3_pseudo_tunnel_tep_app l3_pseudo_tunnel_tep_main.c)

target_link_libraries(l3_pseudo_tunnel_tep_app
    PRIVATE
        cord_flow
)

target_include_directories(l3_pseudo_tunnel_tep_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

add_executable(l3_pseudo_tunnel_client_app l3_pseudo_tunnel_client_main.c)

target_link_libraries(l3_pseudo_tunnel_client_app
    PRIVATE
        cord_flow
)

target_include_directories(l3_pseudo_tunnel_client_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

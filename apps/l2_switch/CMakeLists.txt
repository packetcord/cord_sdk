set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

add_executable(l2_switch_app l2_switch_main.c)

target_link_libraries(l2_switch_app
    PRIVATE
        cord_flow
        # -static # Adding for 'compatibility' when running on Alpile (musl)
)

target_include_directories(l2_switch_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
)

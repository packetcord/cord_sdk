set(CMAKE_C_STANDARD        23 CACHE STRING "" FORCE)
set(CMAKE_C_STANDARD_REQUIRED ON   CACHE BOOL   "" FORCE)
set(CMAKE_C_EXTENSIONS      OFF  CACHE BOOL   "" FORCE)

add_executable(ids_opencl_app
    ids_opencl_main.c
    src/signature_ocl_matrix.c
)

find_package(OpenCL REQUIRED)

target_compile_definitions(ids_opencl_app
    PRIVATE
        CL_TARGET_OPENCL_VERSION=120
        _GNU_SOURCE
)

target_link_libraries(ids_opencl_app
    PRIVATE
        cord_flow
        OpenCL::OpenCL
)

target_include_directories(ids_opencl_app
    PRIVATE
        ${CMAKE_SOURCE_DIR}/modules/cord-flow/include
        ${CMAKE_CURRENT_SOURCE_DIR}/includes
)

add_custom_command(TARGET ids_opencl_app POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_CURRENT_SOURCE_DIR}/src/vecMatchKernel.cl
        $<TARGET_FILE_DIR:ids_opencl_app>/vecMatchKernel.cl
)

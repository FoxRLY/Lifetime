cmake_minimum_required(VERSION 3.27)
project(
    lifetime
    VERSION 0.1.0
    DESCRIPTION "Library for testing objects' lifetime"
    LANGUAGES C CXX)
set(PROJECT_LANGUAGE CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

set(LIBRARY_LIST "")

add_subdirectory(src)

if(PROJECT_IS_TOP_LEVEL)
    add_subdirectory(app)

    file(CREATE_LINK
        "${PROJECT_BINARY_DIR}/compile_commands.json"
        "${PROJECT_SOURCE_DIR}/compile_commands.json"
        SYMBOLIC
    )
endif()

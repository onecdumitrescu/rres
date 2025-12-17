cmake_minimum_required(VERSION 3.11)
project(rres
        DESCRIPTION "rres: A simple and easy-to-use file-format to package resources"
        HOMEPAGE_URL "https://github.com/raylib5/rres"
        LANGUAGES C
)

# Directory Variables
set(RRES_ROOT ${CMAKE_CURRENT_SOURCE_DIR})
set(RRES_SRC ${RRES_ROOT}/src)

# rres
add_library(rres INTERFACE)
target_include_directories(rres INTERFACE ${RRES_SRC})
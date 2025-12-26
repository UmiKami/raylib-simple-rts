cmake_minimum_required(VERSION 4.1)
project(simple_rts)

set(CMAKE_CXX_STANDARD 23)

find_package(raylib CONFIG REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(OpenGL REQUIRED)

add_executable(simple_rts main.cpp
        include/resource_dir.h)

target_link_libraries(simple_rts PRIVATE
        raylib
        glfw
        OpenGL::GL
        pthread
        dl
        m
)

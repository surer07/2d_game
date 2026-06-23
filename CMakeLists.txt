cmake_minimum_required(VERSION 3.10)
project(breakout VERSION 1.0.0 LANGUAGES CXX C)

set(OpenGL_GL_PREFERENCE GLVND)

set(ENV{PKG_CONFIG_PATH} "/home/user/glfw/build/src:$ENV{PKG_CONFIG_PATH}")

find_package(OpenGL REQUIRED)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GLFW REQUIRED IMPORTED_TARGET glfw3)

set_target_properties(PkgConfig::GLFW PROPERTIES INTERFACE_INCLUDE_DIRECTORIES "")

add_executable(breakout 
    src/main.cpp 
    src/config.h
    src/glad.c
)

target_include_directories(breakout PRIVATE 
                            /home/user/glfw/include 
                            ${CMAKE_CURRENT_SOURCE_DIR}/dependencies)

target_link_libraries(breakout PRIVATE PkgConfig::GLFW OpenGL::OpenGL)
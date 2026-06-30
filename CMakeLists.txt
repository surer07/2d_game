cmake_minimum_required(VERSION 3.10)
project(breakout VERSION 1.0.0 LANGUAGES CXX C)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(OpenGL_GL_PREFERENCE GLVND)

set(ENV{PKG_CONFIG_PATH} "/home/user/glfw/build/src:$ENV{PKG_CONFIG_PATH}")

find_package(Freetype REQUIRED)

find_package(OpenGL REQUIRED)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GLFW REQUIRED IMPORTED_TARGET glfw3)

set_target_properties(PkgConfig::GLFW PROPERTIES INTERFACE_INCLUDE_DIRECTORIES "")

add_executable(breakout 
    src/program.cpp
    src/glad.c
    src/shader.h
    src/shader.cpp
    src/texture.h
    src/texture.cpp
    src/resource_manager.h
    src/resource_manager.cpp
    src/stb_image.cpp
    src/game.h
    src/game.cpp
    src/sprite_renderer.h
    src/sprite_renderer.cpp
    src/game_object.h
    src/game_object.cpp
    src/game_level.h
    src/game_level.cpp
    src/ball_object.h
    src/ball_object.cpp
    src/particle_generator.h
    src/particle_generator.cpp
    src/post_processor.h
    src/post_processor.cpp
    src/power_up.h
    src/text_renderer.h
    src/text_renderer.cpp
)

file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/shaders DESTINATION ${CMAKE_CURRENT_BINARY_DIR})
file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/textures DESTINATION ${CMAKE_CURRENT_BINARY_DIR})

target_include_directories(breakout PRIVATE 
                            /home/user/glfw/include 
                            ${CMAKE_CURRENT_SOURCE_DIR}/dependencies
                            ${CMAKE_CURRENT_SOURCE_DIR}/dependencies/glm
                            ${CMAKE_CURRENT_SOURCE_DIR}/dependencies/stb
                            ${FREETYPE_INCLUDE_DIRS})

target_link_libraries(breakout PRIVATE PkgConfig::GLFW OpenGL::OpenGL ${FREETYPE_LIBRARIES})



cmake_minimum_required(VERSION 3.16)
project(RandomWalk C)

set(CMAKE_C_STANDARD 11)

find_package(SDL2 REQUIRED)

add_executable(random_walk
    src/main.c
)

target_link_libraries(random_walk PRIVATE SDL2::SDL2)

# Windows: copy SDL2.dll next to exe
if (WIN32)
    add_custom_command(TARGET random_walk POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        $<TARGET_FILE:SDL2::SDL2>
        $<TARGET_FILE_DIR:random_walk>
    )
endif()


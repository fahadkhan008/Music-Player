cmake_minimum_required(VERSION 3.20)

project(MelodifyMusicPlayer LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)

add_executable(melodify 
    src/main.cpp
    external/miniaudio/miniaudio.c
)

target_include_directories(melodify PRIVATE
    external/miniaudio
)


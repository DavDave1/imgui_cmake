cmake_minimum_required(VERSION 4.0 FATAL_ERROR)

project(imgui_cmake LANGUAGES C CXX)

include(FetchContent)

set(SDL_SHARED False)
set(SDL_STATIC True)

FetchContent_Declare(
  SDL
  GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
  GIT_TAG        a962f40bbba175e9716557a25d5d7965f134a3d3 # release-3.4.0
  FIND_PACKAGE_ARGS NAMES SDL
)

FetchContent_MakeAvailable(SDL)


add_library(imgui
STATIC 
imconfig.h
imgui.h
imgui.cpp
imgui_demo.cpp
imgui_draw.cpp
imgui_internal.h
imgui_tables.cpp
imgui_widgets.cpp
imstb_rectpack.h
imstb_textedit.h
imstb_truetype.h
backends/imgui_impl_sdl3.h
backends/imgui_impl_sdl3.cpp
backends/imgui_impl_sdlgpu3.h
backends/imgui_impl_sdlgpu3.cpp
backends/imgui_impl_sdlrenderer3.h
backends/imgui_impl_sdlrenderer3.cpp
misc/cpp/imgui_stdlib.h
misc/cpp/imgui_stdlib.cpp
)

target_include_directories(imgui PUBLIC / backends)
target_link_libraries(imgui PUBLIC SDL3::SDL3)

add_executable(imgui_example_sdlgpu3 examples/example_sdl3_sdlgpu3/main.cpp)
add_executable(imgui_example_sdlrenderer3 examples/example_sdl3_sdlrenderer3/main.cpp)

target_link_libraries(imgui_example_sdlgpu3 imgui)
target_link_libraries(imgui_example_sdlrenderer3 imgui)

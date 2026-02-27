cmake_minimum_required(VERSION 4.1)

project(PhysicsEngine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(fluid_sim fluid-sims/main.cpp)

# find_package(glfw3 3.4 REQUIRED)
# target_link_libraries(fluid_sim glfw)

# find_package(GLEW REQUIRED)
# target_link_libraries(fluid_sim GLEW::GLEW)

# find_package(OpenGL REQUIRED)
# target_link_libraries(fluid_sim OpenGL::GL)

# target_compile_definitions(fluid_sim PRIVATE GL_SILENCE_DEPRECATION)

find_package(glm REQUIRED)
target_link_libraries(fluid_sim glm::glm)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

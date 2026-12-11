cmake_minimum_required(VERSION 3.20)
project(Sitl VERSION 1.0 LANGUAGES CXX)

# Enforce the C++20 standard globally
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF) # Disables compiler-specific extensions (e.g., gnu++20)

# Add your target executable
add_executable(hello_sitl src/main.cpp)
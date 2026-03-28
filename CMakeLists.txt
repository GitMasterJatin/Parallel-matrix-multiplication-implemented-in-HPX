# Minimal HPX parallel matrix multiplication project
cmake_minimum_required(VERSION 3.18)
project(matrix_multiplication CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(HPX REQUIRED CONFIG)

add_executable(matrix_multiplication matrix_multiplication.cpp)
target_link_libraries(matrix_multiplication PRIVATE HPX::hpx HPX::wrap_main)

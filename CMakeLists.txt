cmake_minimum_required(VERSION 3.10)

# project name
project(ocreeProject VERSION 1.0)

# c++ verison
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# include the 'include' folder to import headers.
include_directories(include)

add_executable(octreeDemo src/main.cpp)

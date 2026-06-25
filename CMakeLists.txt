cmake_minimum_required(VERSION 4.2)
project(memctl C)

set(CMAKE_C_STANDARD 11)

add_library(memctl STATIC library.c)

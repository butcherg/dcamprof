cmake_minimum_required(VERSION 3.19)
project(dcamprof VERSION 1.0.6 LANGUAGES C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_compile_options(-ggdb -DDCAMPROF_VERSION="${CMAKE_PROJECT_VERSION}")
add_executable(dcamprof src/dcamprof.c )

find_package(PkgConfig REQUIRED)

find_package(TIFF REQUIRED)
target_link_libraries(dcamprof PRIVATE TIFF::TIFF)

pkg_check_modules(LCMS2 REQUIRED IMPORTED_TARGET lcms2)
target_link_libraries(dcamprof PRIVATE PkgConfig::LCMS2)

add_subdirectory(src)

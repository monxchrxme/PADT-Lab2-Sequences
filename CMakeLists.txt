cmake_minimum_required(VERSION 3.20)
project(Lab2_Sequences LANGUAGES CXX)

set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(MSVC OR CMAKE_CXX_COMPILER_FRONTEND_VARIANT STREQUAL "MSVC")
    add_compile_options(/utf-8)
endif()

add_subdirectory(src)

if(CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
    include(CTest)
    if(BUILD_TESTING)
        include(FetchContent)
        if(POLICY CMP0135)
            cmake_policy(SET CMP0135 NEW)
        endif()
        FetchContent_Declare(googletest
            URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.tar.gz
            URL_HASH SHA256=8ad598c73ad796e0d8280b082cebd82a630d73e73cd3c70057938a6501bba5d7
        )
        set(gtest_force_shared_crt ON CACHE BOOL "Use the shared MSVC runtime")
        set(BUILD_GMOCK OFF CACHE BOOL "Build GoogleMock")
        set(INSTALL_GTEST OFF CACHE BOOL "Install GoogleTest")
        FetchContent_MakeAvailable(googletest)
        include(GoogleTest)
        add_subdirectory(tests)
    endif()
endif()

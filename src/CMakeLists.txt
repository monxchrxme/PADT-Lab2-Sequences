add_library(seq_lib STATIC sequences/bit_sequence.cpp)
add_library(PADT::Sequences ALIAS seq_lib)
target_include_directories(seq_lib PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_compile_features(seq_lib PUBLIC cxx_std_23)

if(CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
    add_executable(Lab2_app main.cpp ui/console_ui.cpp ui/console_utils.cpp)
    target_link_libraries(Lab2_app PRIVATE PADT::Sequences)
endif()

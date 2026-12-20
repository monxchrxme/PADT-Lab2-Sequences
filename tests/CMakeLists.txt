# Создаем исполняемый файл для тестов. Сюда мы передаем наш файл с макросами TEST()
add_executable(run_tests
        test_dynamic_array.cpp
        test_linked_list.cpp
        test_array_sequence.cpp
        test_list_sequence.cpp
        test_mutability.cpp
        test_bit_sequence.cpp
        test_enumerator.cpp
        test_option_try.cpp
        test_operators.cpp
        test_builder.cpp
        test_transformations.cpp
        test_sequence.cpp
)

target_link_libraries(run_tests PRIVATE PADT::Sequences GTest::gtest_main)
gtest_discover_tests(run_tests)

# Полиморфные абстрактные типы данных (Лабораторная работа №2 - Sequences)

Система линейных структур данных на C++, предоставляющая унифицированный интерфейс `Sequence<T>` для работы с динамическими массивами и связными списками, с поддержкой парадигм Mutable и Immutable объектов

## Сборка и запуск

Нужны CMake 3.20 или новее и компилятор с поддержкой C++23. На macOS подойдут Xcode Command Line Tools, на Linux — GCC или Clang, на Windows — Visual Studio с компонентами C++. При первой сборке с тестами CMake загрузит GoogleTest 1.14.0 с GitHub и проверит SHA-256 архива.

Выполните из корня проекта в терминале или PowerShell. Если меняли ОС или компилятор, используйте новый каталог сборки.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```

| Генератор | Запуск |
| --- | --- |
| Makefiles или Ninja на macOS и Linux | `./build/src/Lab2_app` |
| Xcode | `./build/src/Release/Lab2_app` |
| Visual Studio | `.\build\src\Release\Lab2_app.exe` |
| Ninja на Windows | `.\build\src\Lab2_app.exe` |

Чтобы завершить программу, введите `0` в главном меню.

## Тесты

Первая команда запускает все тесты, вторая — только проверки ArraySequence.

```sh
ctest --test-dir build -C Release --output-on-failure
ctest --test-dir build -C Release -R ArraySequenceTest --output-on-failure
```

Для сборки без тестов и загрузки GoogleTest добавьте `-DBUILD_TESTING=OFF` к команде конфигурации.

## Подключение как библиотеки

Добавьте в `CMakeLists.txt` своего проекта после `project(...)`. При таком подключении собирается только статическая библиотека `seq_lib`. Цель `PADT::Sequences` передаёт потребителю путь к заголовкам и требование C++23.

```cmake
include(FetchContent)
if(POLICY CMP0135)
    cmake_policy(SET CMP0135 NEW)
endif()
FetchContent_Declare(padt_lab2
    URL https://github.com/monxchrxme/PADT-Lab2-Sequences/archive/refs/heads/main.tar.gz
)
FetchContent_MakeAvailable(padt_lab2)

add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE PADT::Sequences)
```

Для воспроизводимой сборки замените `refs/heads/main` в URL на полный хеш нужного коммита. Чтобы использовать локальную копию, при конфигурации своего проекта задайте `-DFETCHCONTENT_SOURCE_DIR_PADT_LAB2=/путь/к/репозиторию`.

Пример `main.cpp`

```cpp
#include <sequences/bit_sequence.hpp>

int main() {
    BitSequence bits("101");
    return bits.get_length() == 3 ? 0 : 1;
}
```

## Архитектура и детали реализации
1. Строгая семантика мутабельности

Реализовано строгое разделение на изменяемые (Mutable) и неизменяемые (Immutable) последовательности. Операции, возвращающие новую последовательность (get_subsequence, concat), наследуют парадигму базового объекта (*this):

get_subsequence():
- Immutable -> get_subsequence() возвращает Immutable
- Mutable -> get_subsequence() возвращает Mutable

concat() (тип результата определяется левым операндом):
- Mutable -> concat(Any) возвращает Mutable (расширение существующего объекта)
- Immutable -> concat(Any) возвращает Immutable (создание нового объекта)

2. Специализация BitSequence

BitSequence — конкретная реализация Sequence (Sequence<Bit>) с дополнительными битовыми операциями (bitwise_and, bitwise_or, bitwise_xor, bitwise_not)

- Реализован как наследник MutableArraySequence<Bit>, однако в логике UI и трансформаций обрабатывается как immutable (все методы возвращают новый объект)
- Поддерживает инициализацию через битовые строки (например, "10110")

3. Управление памятью в ArraySequence

Низкоуровневая работа с памятью для ArraySequence полностью инкапсулирована внутри класса DynamicArray, который оперирует понятиями size (фактическое число элементов) и capacity (размер выделенной памяти)

Стратегия реаллокации (resize):

- Если new_size <= capacity, изменяется только логический size, память не перевыделяется
- Если new_size > capacity, выделяется новый блок памяти размером max(new_size, capacity * 2). Старые данные перемещаются, старый блок удаляется

4. Итераторы (IEnumerator<T>)

Итераторы реализованы через паттерн Nested Classes и предоставляют доступ только для чтения (отсутствует set_current()), что гарантирует безопасность обхода Immutable-структур
- ArraySequence: Реализован поверх самого интерфейса массива (использует индексный доступ, сложность O(1))
- ListSequence: Делегирован на уровень ниже - напрямую в LinkedList. Итератор хранит указатель на текущий узел (Node*), что позволяет переходить к следующему элементу за O(1)

5. Оператор []

Перегружен в базовом классе Sequence только для чтения (const T&). Это критически важно для Immutable-последовательностей, чтобы исключить случайное изменение данных через индекс

6. Свободные функции трансформации (sequences/algorithms.hpp)

- Операции split, zip и unzip вынесены из классов-контейнеров в свободные функции
- Данные операции изменяют базовый тип контейнера (например, Sequence<T> превращается в Sequence<Sequence<T>> при разбиении, или в Sequence<Pair<T, U>> при объединении)

## Реализованные бонусы 
- map
- where 
- reduce 
- zip, unzip
- split, slice
- IEnumerable<>
- IEnumerator<>
- CppIterator (range-based for)
- Option\<T\> и try-семантика
- Перегрузка операторов << и []
- ICollection
- Builder паттерн
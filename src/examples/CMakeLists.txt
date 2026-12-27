cmake_minimum_required(VERSION 4.5)

include(../../cmake/enable_import_std.cmake)

project(asio_examples DESCRIPTION "Examples for Asio" LANGUAGES CXX)

if(PROJECT_IS_TOP_LEVEL)
    find_package(asio REQUIRED)

    enable_testing()
else()
    if(APPLE)
        # partly deprecated! add_subdirectory(cpp11)
        add_subdirectory(cpp14)
        # CoroutineTS is deperecated!
        # NO! add_subdirectory(cpp17)
    endif()
    add_subdirectory(cpp20)
endif()

add_executable(example.completion_executor cpp20/invocation/completion_executor.cpp)
target_link_libraries(example.completion_executor PRIVATE asio::asio)
target_compile_features(example.completion_executor PRIVATE cxx_std_23)
if(ASIO_IMPORT_STD AND CMAKE_CXX_STDLIB_MODULES_JSON)
    message(STATUS "ASIO: examples build with -DASIO_HAS_IMPORT_STD")
    target_compile_definitions(example.completion_executor PRIVATE ASIO_HAS_IMPORT_STD)
endif()
add_test(NAME example.completion_executor COMMAND example.completion_executor)

add_library(M STATIC)
target_sources(
    M
    PRIVATE Impl.cpp impl_part.cpp
    PUBLIC FILE_SET CXX_MODULES FILES M.cppm interface_part.cppm
)
target_compile_features(M PRIVATE cxx_std_23)

add_executable(example.User User.cpp)
target_link_libraries(example.User PRIVATE M)
add_test(NAME example.User COMMAND example.User)

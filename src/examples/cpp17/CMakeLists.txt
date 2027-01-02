set(target_prefix asio_cpp17_)

set(noinst_PROGRAMS
    coroutines_ts/chat_server.cpp
    coroutines_ts/echo_server.cpp
    coroutines_ts/range_based_for.cpp
    coroutines_ts/refactored_echo_server.cpp
    coroutines_ts/echo_server_with_default.cpp
)

foreach(source ${noinst_PROGRAMS})
    string(REGEX REPLACE "\.cpp$" "" program ${source})
    string(REPLACE "/" "_" target ${target_prefix}${program})

    add_executable(${target} ${program}.cpp)
    target_link_libraries(${target} asio::asio_header)
    if(NOT ${source} MATCHES "(server|range)")
        add_test(NAME ${target} COMMAND ${target})
    endif()
endforeach()

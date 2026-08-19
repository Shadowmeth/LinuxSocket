cmake_minimum_required(VERSION 3.16)
project(AsioSocketWrapper CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Linux/POSIX networking requires pthreads for Asio
find_package(Threads REQUIRED)

# ==============================================================================
# Standalone Asio Configuration
# ==============================================================================
# In the official Asio repository, headers reside inside `asio/include`
set(ASIO_INCLUDE_DIR
    "${CMAKE_CURRENT_SOURCE_DIR}/third_party/asio/asio/include")

if(NOT EXISTS "${ASIO_INCLUDE_DIR}/asio.hpp")
    message(FATAL_ERROR 
        "Asio header not found at: ${ASIO_INCLUDE_DIR}/asio.hpp\n"
        "Run the following command to fetch the submodule:\n"
        "  git submodule update --init --recursive"
    )
endif()

# ==============================================================================
# LinuxSocket Wrapper Library
# ==============================================================================
add_library(LinuxSocket
    src/LinuxSocket.cpp
)

target_include_directories(LinuxSocket
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
        ${ASIO_INCLUDE_DIR}
)

target_compile_definitions(LinuxSocket
    PUBLIC
        ASIO_STANDALONE  # Instructs Asio to compile without Boost dependencies
)

target_link_libraries(LinuxSocket
    PUBLIC
        Threads::Threads
)

# ==============================================================================
# Application Executables
# ==============================================================================
add_executable(server_app server/main.cpp)
target_link_libraries(server_app PRIVATE LinuxSocket)

add_executable(client_app client/main.cpp)
target_link_libraries(client_app PRIVATE LinuxSocket)

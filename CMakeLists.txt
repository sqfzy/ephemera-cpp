cmake_minimum_required(VERSION 3.25)

project(ephemera-cpp
    VERSION 0.1.0
    LANGUAGES CXX
    DESCRIPTION "Quantitative Trading System"
)

# ==========================================
# 1. Toolchain & Standard Settings
# ==========================================
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF) # Ensure -std=c++23, not -std=gnu++23

# Generate compile_commands.json for clangd/Neovim
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# ==========================================
# 2. Dependencies (Provided by vcpkg)
# ==========================================
find_package(cpr CONFIG REQUIRED)
find_package(glaze CONFIG REQUIRED)
find_package(spdlog CONFIG REQUIRED)
find_package(argparse CONFIG REQUIRED)
find_package(OpenSSL REQUIRED)
find_package(fmt CONFIG REQUIRED)

# # ==========================================
# # 3. Core Library (The "Crate")
# # ==========================================
# # Build logic as a library to facilitate testing
# add_library(ephemera_cpp_core STATIC
#     src/strategy/StrategyCore.cpp
#     src/market/BinanceClient.cpp
#     src/utils/HmacSigner.cpp
# )
#
# # Public headers include path
# target_include_directories(ephemera_cpp_core PUBLIC
#     $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
#     $<INSTALL_INTERFACE:include>
# )
#
# # Link dependencies to the core library
# target_link_libraries(ephemera_cpp_core PUBLIC
#     cpr::cpr
#     glaze::glaze
#     spdlog::spdlog
#     OpenSSL::SSL
#     OpenSSL::Crypto
#     fmt::fmt
# )
#
# # Compile Options (Strict Mode - acts like rustc warnings)
# if(MSVC)
#   target_compile_options(ephemera_cpp_core PRIVATE /W4 /WX /permissive-)
# else()
#   target_compile_options(ephemera_cpp_core PRIVATE
#         -Wall -Wextra -Wpedantic -Wconversion -Wshadow -Werror
#     )
# endif()
#
# ==========================================
# 4. Main Executable (The Binary)
# ==========================================
add_executable(ephemera src/main.cpp)

target_link_libraries(ephemera PRIVATE ephemera_cpp_core argparse::argparse)
#
# # ==========================================
# # 5. Testing
# # ==========================================
# enable_testing()
#
# find_package(GTest CONFIG REQUIRED)
#
# add_executable(unit_tests tests/test_main.cpp tests/strategy_tests.cpp)
# target_link_libraries(unit_tests PRIVATE
#     ephemera_cpp_core
#     GTest::gtest
#     GTest::gtest_main
# )
#
# include(GoogleTest)
# gtest_discover_tests(unit_tests)

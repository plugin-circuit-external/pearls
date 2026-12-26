# Pearls as a threaded WCLAP
cmake_minimum_required(VERSION 3.25)
project(pearls-wclap VERSION 1.0.0 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")
set(CIRCUIT_FORGE_EXCEPTIONS OFF CACHE BOOL "Built without exceptions, as the original is")
include("${CIRCUIT_FORGE}/cmake/circuit-forge.cmake")

set(ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(EURORACK "${ROOT}/eurorack")
set(BUNDLE "${CMAKE_BINARY_DIR}/pearls.wclap")
add_executable(plugin_module
    "${ROOT}/plugin/pearls.cpp"
    "${EURORACK}/beads/dsp/processor.cc"
    "${EURORACK}/beads/dsp/delay_controller.cc"
    "${EURORACK}/beads/dsp/delay_clock.cc"
    "${EURORACK}/beads/dsp/trigger_generator.cc"
    "${EURORACK}/beads/dsp/mu_law.cc"
    "${EURORACK}/beads/resources.cc"
    "${EURORACK}/stmlib/dsp/units.cc"
    "${EURORACK}/stmlib/utils/random.cc")
target_include_directories(plugin_module PRIVATE "${CIRCUIT_FORGE_CLAP}" "${EURORACK}")
target_compile_options(plugin_module PRIVATE -Wno-vla-cxx-extension)
circuit_forge_module(plugin_module BUNDLE "${BUNDLE}")
add_custom_command(TARGET plugin_module POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy "${ROOT}/page/index.html" "${BUNDLE}/index.html"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${BUNDLE}/fonts"
    COMMAND ${CMAKE_COMMAND} -E copy
        "${ROOT}/page/fonts/Lato-300.woff2" "${ROOT}/page/fonts/Lato-400.woff2"
        "${ROOT}/page/fonts/Lato-700.woff2" "${ROOT}/page/fonts/Lato-900.woff2" "${BUNDLE}/fonts" VERBATIM)

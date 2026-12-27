cmake_minimum_required(VERSION 3.16...3.28)
project(Sse2Neon VERSION 1.9.1 LANGUAGES C CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

# Output directories: flat for single-config generators,
# per-configuration for multi-config generators
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_BINDIR}")
get_property(_is_multi_config GLOBAL PROPERTY GENERATOR_IS_MULTI_CONFIG)
if(_is_multi_config)
    foreach(_config Debug Release RelWithDebInfo MinSizeRel)
        string(TOUPPER "${_config}" _config_upper)
        set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY_${_config_upper} "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}/${_config}")
        set(CMAKE_LIBRARY_OUTPUT_DIRECTORY_${_config_upper} "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}/${_config}")
        set(CMAKE_RUNTIME_OUTPUT_DIRECTORY_${_config_upper} "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_BINDIR}/${_config}")
    endforeach()
endif()

option(SSE2NEON_INSTALL_PKGCONFIG "Install pkg-config file" ON)
option(SSE2NEON_BUILD_TESTS "Build sse2neon test suite" OFF)
option(SSE2NEON_BUILD_FUZZER "Build libFuzzer target (requires Clang)" OFF)
option(SSE2NEON_ENABLE_INTERNAL_CHECKS "Register internal library checks" OFF)
option(SSE2NEON_STRICT_ALIASING "Enable strict aliasing diagnostics for tests" OFF)
option(SSE2NEON_ENABLE_UNINIT_WARNINGS "Enable uninitialized-variable diagnostics for tests" OFF)
set(SSE2NEON_ARCH_FLAGS "" CACHE STRING
    "Override architecture compile flags for tests (empty or 'none' = auto)")
set(SSE2NEON_FEATURE "" CACHE STRING
    "Extra ARMv8 feature flags appended to -march (e.g. 'crypto+crc' or 'none')")
set(SSE2NEON_GOLDEN_DIR "${CMAKE_CURRENT_SOURCE_DIR}/golden" CACHE PATH
    "Golden data directory for differential tests")

# sse2neon is a header-only library: expose it as an INTERFACE target.
add_library(sse2neon INTERFACE)
add_library(Sse2Neon::sse2neon ALIAS sse2neon)

target_sources(sse2neon INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/sse2neon.h>"
)
target_include_directories(sse2neon INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>"
)
target_compile_features(sse2neon INTERFACE cxx_std_14)
# sse2neon.h requires the conforming preprocessor on MSVC.
target_compile_options(sse2neon INTERFACE
    "$<$<COMPILE_LANGUAGE:CXX>:$<$<CXX_COMPILER_ID:MSVC>:/Zc:preprocessor>>"
)

install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/sse2neon.h"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
)
install(TARGETS sse2neon
    EXPORT Sse2NeonTargets
)
install(EXPORT Sse2NeonTargets
    FILE Sse2NeonTargets.cmake
    NAMESPACE Sse2Neon::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/Sse2Neon"
)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/Sse2NeonConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMajorVersion
    ARCH_INDEPENDENT
)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/Sse2NeonConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/Sse2NeonConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/Sse2Neon"
)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/Sse2NeonConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/Sse2NeonConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/Sse2Neon"
)

if(SSE2NEON_INSTALL_PKGCONFIG)
    # Header-only library: pkg-config carries only the include directory,
    # there is nothing to link against.
    set(_sse2neon_pkgconfig_install_dir "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
    if(IS_ABSOLUTE "${_sse2neon_pkgconfig_install_dir}")
        set(_sse2neon_pcfile_dir "${_sse2neon_pkgconfig_install_dir}")
    else()
        set(_sse2neon_pcfile_dir
            "${CMAKE_INSTALL_PREFIX}/${_sse2neon_pkgconfig_install_dir}")
    endif()
    file(RELATIVE_PATH _sse2neon_prefix_rel
        "${_sse2neon_pcfile_dir}" "${CMAKE_INSTALL_PREFIX}")
    string(REGEX REPLACE "/$" "" _sse2neon_prefix_rel "${_sse2neon_prefix_rel}")
    set(prefix "\${pcfiledir}/${_sse2neon_prefix_rel}")
    if(IS_ABSOLUTE "${CMAKE_INSTALL_BINDIR}")
        set(exec_prefix "${CMAKE_INSTALL_BINDIR}")
    else()
        set(exec_prefix "\${prefix}/${CMAKE_INSTALL_BINDIR}")
    endif()
    if(IS_ABSOLUTE "${CMAKE_INSTALL_INCLUDEDIR}")
        set(includedir "${CMAKE_INSTALL_INCLUDEDIR}")
    else()
        set(includedir "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
    endif()
    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/cmake/sse2neon.pc.in"
        "${CMAKE_CURRENT_BINARY_DIR}/sse2neon.pc"
        @ONLY
    )
    install(FILES "${CMAKE_CURRENT_BINARY_DIR}/sse2neon.pc"
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig"
    )
endif()

include(CTest)
if(BUILD_TESTING AND (SSE2NEON_BUILD_TESTS OR SSE2NEON_BUILD_FUZZER))
    add_subdirectory(tests)
endif()

# These targets inspect sse2neon.h itself (macro hygiene and intrinsic
# coverage) and do not depend on the test suite.
if(SSE2NEON_ENABLE_INTERNAL_CHECKS)
    find_package(Python3 COMPONENTS Interpreter)
    if(Python3_Interpreter_FOUND)
        add_custom_target(check-macros
            COMMAND "${Python3_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/.ci/check-macros.py"
                    "${CMAKE_CURRENT_SOURCE_DIR}/sse2neon.h"
            WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
            COMMENT "Checking preprocessor macro hygiene"
            VERBATIM
        )
        add_custom_target(coverage-report
            COMMAND "${Python3_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/scripts/coverage-check.py"
            WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
            COMMENT "Checking intrinsic coverage"
            VERBATIM
        )
    endif()
endif()

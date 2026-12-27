set(_sse2neon_target_processor "${CMAKE_SYSTEM_PROCESSOR}")
if(CMAKE_GENERATOR_PLATFORM)
    set(_sse2neon_target_processor "${CMAKE_GENERATOR_PLATFORM}")
endif()
string(TOLOWER "${_sse2neon_target_processor}" _sse2neon_processor)

if(SSE2NEON_BUILD_FUZZER)
    if(MSVC OR NOT CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        message(FATAL_ERROR
            "SSE2NEON_BUILD_FUZZER requires Clang with libFuzzer support "
            "(current compiler: ${CMAKE_CXX_COMPILER_ID})")
    endif()
endif()

# The test suite targets ARM (where sse2neon.h is used) and GCC/Clang x86
# hosts. MSVC x86/x64 builds do not provide the MMX intrinsics used by the
# tests, so only enable them for MSVC ARM targets.
if(MSVC AND NOT _sse2neon_target_processor MATCHES
             "^(ARM|ARM64|ARM64EC|arm|arm64|arm64ec)$")
    message(STATUS "MSVC x86/x64 test targets are not supported; skipping tests")
    return()
endif()

# Architecture-specific flags for the test suite. These mirror the Makefile
# defaults and can be overridden with -DSSE2NEON_ARCH_FLAGS=... .
set(_sse2neon_arch_flags "")
if(SSE2NEON_ARCH_FLAGS STREQUAL "" OR SSE2NEON_ARCH_FLAGS STREQUAL "none")
    if(NOT MSVC)
        if(_sse2neon_processor MATCHES "^(aarch64|arm64)$")
            set(_sse2neon_arch_flags -march=armv8-a+fp+simd)
        elseif(_sse2neon_processor MATCHES "^(i386|i686|x86_64|amd64)$")
            set(_sse2neon_arch_flags -maes -mpclmul -mssse3 -msse4.2)
        elseif(_sse2neon_processor MATCHES "^(arm|armv7|armv7l)$")
            set(_sse2neon_arch_flags -mfpu=neon)
        else()
            message(WARNING
                "Unsupported architecture '${_sse2neon_target_processor}'; "
                "set SSE2NEON_ARCH_FLAGS manually")
        endif()
    endif()
else()
    separate_arguments(_sse2neon_arch_flags NATIVE_COMMAND "${SSE2NEON_ARCH_FLAGS}")
endif()

# SSE2NEON_FEATURE extends -march= flags used by GCC/Clang on ARM.
# MSVC has no -march equivalent, so the option is ignored there.
if(NOT MSVC AND NOT SSE2NEON_FEATURE STREQUAL "" AND NOT SSE2NEON_FEATURE STREQUAL "none")
    string(REPLACE "," "+" _sse2neon_feature "${SSE2NEON_FEATURE}")
    set(_sse2neon_feature_applied FALSE)
    set(_sse2neon_updated_flags "")
    foreach(_flag IN LISTS _sse2neon_arch_flags)
        if(_flag MATCHES "^-march=")
            string(APPEND _flag "+${_sse2neon_feature}")
            set(_sse2neon_feature_applied TRUE)
        endif()
        list(APPEND _sse2neon_updated_flags "${_flag}")
    endforeach()
    if(_sse2neon_feature_applied)
        set(_sse2neon_arch_flags "${_sse2neon_updated_flags}")
    else()
        message(WARNING
            "SSE2NEON_FEATURE='${SSE2NEON_FEATURE}' requires an -march= flag; ignoring")
    endif()
endif()

add_library(sse2neon_test_options INTERFACE)

if(_sse2neon_arch_flags AND NOT MSVC)
    target_compile_options(sse2neon_test_options INTERFACE ${_sse2neon_arch_flags})
endif()

if(MSVC)
    target_compile_options(sse2neon_test_options INTERFACE /W3 /permissive-)
else()
    target_compile_options(sse2neon_test_options INTERFACE
        -Wall
        -Wcast-qual
        -Wold-style-cast
        -Wconversion
    )
endif()

if(SSE2NEON_STRICT_ALIASING AND NOT MSVC)
    target_compile_options(sse2neon_test_options INTERFACE
        -fstrict-aliasing
        -Wstrict-aliasing=2
    )
endif()

if(SSE2NEON_ENABLE_UNINIT_WARNINGS AND NOT MSVC)
    include(CheckCXXCompilerFlag)
    include(CMakePushCheckState)
    cmake_push_check_state(RESET)
    set(CMAKE_REQUIRED_FLAGS "-Werror")
    check_cxx_compiler_flag("-Wuninitialized" SSE2NEON_HAS_WUNINITIALIZED)
    check_cxx_compiler_flag("-Wmaybe-uninitialized" SSE2NEON_HAS_WMAYBE_UNINITIALIZED)
    cmake_pop_check_state()
    target_compile_options(sse2neon_test_options INTERFACE -Werror)
    if(SSE2NEON_HAS_WUNINITIALIZED)
        target_compile_options(sse2neon_test_options INTERFACE -Wuninitialized)
    endif()
    if(SSE2NEON_HAS_WMAYBE_UNINITIALIZED)
        target_compile_options(sse2neon_test_options INTERFACE -Wmaybe-uninitialized)
    endif()
endif()

set(_sse2neon_test_cxx_standard 14)
if(MSVC AND _sse2neon_target_processor STREQUAL "ARM64EC")
    set(_sse2neon_test_cxx_standard 20)
endif()

function(sse2neon_add_test_executable target)
    add_executable(${target} ${ARGN})
    target_link_libraries(${target} PRIVATE
        Sse2Neon::sse2neon
        sse2neon_test_options
    )
    if(UNIX OR MINGW)
        target_link_libraries(${target} PRIVATE m)
    endif()
    set_target_properties(${target} PROPERTIES
        CXX_STANDARD ${_sse2neon_test_cxx_standard}
        CXX_STANDARD_REQUIRED ON
        CXX_EXTENSIONS ON
    )
endfunction()

if(SSE2NEON_BUILD_TESTS)
    sse2neon_add_test_executable(sse2neon_test_main
        main.cpp
        impl.cpp
        common.cpp
        binding.cpp
    )
    add_test(NAME sse2neon_main COMMAND $<TARGET_FILE:sse2neon_test_main>)

    if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU" OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        sse2neon_add_test_executable(sse2neon_test_ieee754
            ieee754.cpp
            common.cpp
            binding.cpp
        )
        add_test(NAME sse2neon_ieee754 COMMAND $<TARGET_FILE:sse2neon_test_ieee754>)

        sse2neon_add_test_executable(sse2neon_test_nan
            nan.cpp
            common.cpp
            binding.cpp
        )
        add_test(NAME sse2neon_nan COMMAND $<TARGET_FILE:sse2neon_test_nan>)

        sse2neon_add_test_executable(sse2neon_test_aes
            aes.cpp
            common.cpp
            binding.cpp
        )
        add_test(NAME sse2neon_aes COMMAND $<TARGET_FILE:sse2neon_test_aes>)
    endif()

    if(UNIX)
        sse2neon_add_test_executable(sse2neon_test_differential
            differential.cpp
            common.cpp
            binding.cpp
        )
        if(EXISTS "${SSE2NEON_GOLDEN_DIR}")
            add_test(
                NAME sse2neon_differential
                COMMAND $<TARGET_FILE:sse2neon_test_differential>
                        --verify "${SSE2NEON_GOLDEN_DIR}"
            )
        endif()
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|amd64|i[3-6]86)$")
            add_custom_target(generate-golden
                COMMAND ${CMAKE_COMMAND} -E make_directory "${SSE2NEON_GOLDEN_DIR}"
                COMMAND $<TARGET_FILE:sse2neon_test_differential>
                        --generate "${SSE2NEON_GOLDEN_DIR}"
                DEPENDS sse2neon_test_differential
                COMMENT "Generating golden reference data for differential tests"
                VERBATIM
            )
        endif()
    endif()
endif()

if(SSE2NEON_BUILD_FUZZER)
    # Mirror the Makefile: on AArch64 the fuzzer enables crypto and CRC
    # extensions to exercise the corresponding intrinsics.
    set(_sse2neon_fuzz_arch_flags "${_sse2neon_arch_flags}")
    if(_sse2neon_processor MATCHES "^(aarch64|arm64)$")
        set(_sse2neon_fuzz_arch_flags "")
        foreach(_flag IN LISTS _sse2neon_arch_flags)
            if(_flag MATCHES "^-march=" AND NOT _flag MATCHES "\\+crypto")
                string(APPEND _flag "+crypto+crc")
            endif()
            list(APPEND _sse2neon_fuzz_arch_flags "${_flag}")
        endforeach()
    endif()

    add_library(sse2neon_fuzz_options INTERFACE)
    target_compile_options(sse2neon_fuzz_options INTERFACE
        ${_sse2neon_fuzz_arch_flags}
        -g
        -O1
        -fsanitize=fuzzer,address,undefined
        -fno-omit-frame-pointer
        -Wall
        -Wno-unused-function
    )
    target_link_options(sse2neon_fuzz_options INTERFACE
        -fsanitize=fuzzer,address,undefined
    )

    add_executable(sse2neon_fuzz fuzz.cpp)
    target_link_libraries(sse2neon_fuzz PRIVATE
        Sse2Neon::sse2neon
        sse2neon_fuzz_options
    )
    if(UNIX OR MINGW)
        target_link_libraries(sse2neon_fuzz PRIVATE m)
    endif()
    set_target_properties(sse2neon_fuzz PROPERTIES
        CXX_STANDARD 14
        CXX_STANDARD_REQUIRED ON
        CXX_EXTENSIONS ON
    )

    set(SSE2NEON_FUZZ_TIME "90" CACHE STRING "Fuzz time in seconds")
    set(SSE2NEON_FUZZ_CORPUS "${CMAKE_BINARY_DIR}/fuzz_corpus" CACHE PATH
        "Fuzz corpus directory")

    add_custom_target(fuzz-verbose
        COMMAND ${CMAKE_COMMAND} -E make_directory "${SSE2NEON_FUZZ_CORPUS}"
        COMMAND $<TARGET_FILE:sse2neon_fuzz>
                -max_total_time=${SSE2NEON_FUZZ_TIME}
                "${SSE2NEON_FUZZ_CORPUS}"
        DEPENDS sse2neon_fuzz
        WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}"
        USES_TERMINAL
        COMMENT "Running libFuzzer for ${SSE2NEON_FUZZ_TIME}s"
        VERBATIM
    )

    find_program(BASH_EXECUTABLE bash)
    if(BASH_EXECUTABLE)
        add_custom_target(fuzz
            COMMAND ${CMAKE_COMMAND} -E make_directory "${SSE2NEON_FUZZ_CORPUS}"
            COMMAND "${BASH_EXECUTABLE}"
                    "${PROJECT_SOURCE_DIR}/scripts/fuzz-progress.sh"
                    "$<TARGET_FILE:sse2neon_fuzz>"
                    "${SSE2NEON_FUZZ_TIME}"
                    "${SSE2NEON_FUZZ_CORPUS}"
            DEPENDS sse2neon_fuzz
            WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}"
            USES_TERMINAL
            COMMENT "Running libFuzzer with progress bar"
            VERBATIM
        )
    endif()
endif()

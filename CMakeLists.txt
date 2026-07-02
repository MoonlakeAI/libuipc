cmake_minimum_required(VERSION 3.26)
# set cmake include path
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(cmake/uipc_utils.cmake)

# =========================================================================
# Project Version
# =========================================================================
if(DEFINED SKBUILD_PROJECT_VERSION)
   set(UIPC_VERSION ${SKBUILD_PROJECT_VERSION})
else()
    set(UIPC_VERSION "0.9.0")
endif()
uipc_parse_version(${UIPC_VERSION} UIPC_VERSION_MAJOR UIPC_VERSION_MINOR UIPC_VERSION_PATCH)

# =========================================================================
# Project Options
# =========================================================================
option(UIPC_USING_LOCAL_VCPKG "Using local vcpkg" ON)
option(UIPC_BUILD_GUI "Build GUI, turn it off if you're server only" OFF)
option(UIPC_BUILD_PYBIND "Build pyuipc" OFF)
option(UIPC_BUILD_PYTHON_WHEEL "Wheel build mode for Python post-build helper" OFF)
option(UIPC_BUILD_EXAMPLES "Build examples" ON)
option(UIPC_BUILD_TESTS "Build tests" ON)
option(UIPC_BUILD_BENCHMARKS "Build benchmarks" ON)
option(UIPC_DEV_MODE "Enable developer mode" OFF)
option(UIPC_WITH_USD_SUPPORT "Build with Universal Scene Description (USD) support" OFF)
option(UIPC_WITH_VDB_SUPPORT "Build with Volumetric DataBase (VDB) support" OFF)

set(UIPC_PYTHON_EXECUTABLE_PATH "" CACHE PATH "Python executable path")
set(UIPC_USD_INSTALL_DIR "" CACHE PATH
        "USD installation directory: the folder that contains pxrConfig.cmake, e.g. ~/Software/Usd")

# Backend Options
# =========================================================================
option(UIPC_WITH_CUDA_BACKEND "Build with CUDA backend" ON)
# if MAC OS, disable CUDA backend
if(APPLE)
    # Force OFF
    set(UIPC_WITH_CUDA_BACKEND OFF CACHE BOOL "Build with CUDA backend" FORCE)
endif()

set(UIPC_CUDA_ARCHITECTURES "native" CACHE STRING "Setup CUDA architectures (e.g. \"75,89\" or \"native\")")

# Propagate UIPC_CUDA_ARCHITECTURES to CMake's CUDA variable so generators (VS, etc.)
# produce consistent device code settings instead of falling back to legacy defaults.
if (DEFINED UIPC_CUDA_ARCHITECTURES AND NOT UIPC_CUDA_ARCHITECTURES STREQUAL "")
    # Accept comma- or semicolon-separated lists, normalize to semicolon list
    string(REPLACE "," ";" _uipc_cuda_archs "${UIPC_CUDA_ARCHITECTURES}")
    # Export to CMAKE_CUDA_ARCHITECTURES for the generator to consume
    set(CMAKE_CUDA_ARCHITECTURES ${_uipc_cuda_archs} CACHE STRING "CUDA architectures" FORCE)
    message(STATUS "Propagated UIPC_CUDA_ARCHITECTURES -> CMAKE_CUDA_ARCHITECTURES: ${CMAKE_CUDA_ARCHITECTURES}")
endif()

# Install Options
# =========================================================================
set(UIPC_INSTALL_DIR "." CACHE PATH "Install directory, default is current directory")
if(DEFINED SKBUILD)
    if(NOT SKBUILD EQUAL 2)
        uipc_error("MUST use scikit-build-core(2), but got ${SKBUILD}")
    endif()
    set(UIPC_INSTALL_DIR "uipc/_native")
    set(UIPC_BUILD_PYTHON_WHEEL ON)
endif()

if(UIPC_BUILD_PYTHON_WHEEL)
    set(UIPC_BUILD_PYBIND ON)
endif()

function(uipc_bootstrap_vcpkg_if_needed)
    if(NOT "${CMAKE_TOOLCHAIN_FILE}" STREQUAL "")
        return()
    endif()

    if(DEFINED ENV{UIPC_VCPKG_ROOT} AND NOT "$ENV{UIPC_VCPKG_ROOT}" STREQUAL "")
        set(_uipc_vcpkg_root "$ENV{UIPC_VCPKG_ROOT}")
    elseif(DEFINED ENV{VCPKG_ROOT} AND NOT "$ENV{VCPKG_ROOT}" STREQUAL "")
        set(_uipc_vcpkg_root "$ENV{VCPKG_ROOT}")
    elseif(DEFINED ENV{HOME} AND NOT "$ENV{HOME}" STREQUAL "")
        set(_uipc_vcpkg_root "$ENV{HOME}/.cache/cloth_sim/vcpkg")
    else()
        message(FATAL_ERROR "Could not determine vcpkg root: set CMAKE_TOOLCHAIN_FILE, UIPC_VCPKG_ROOT, VCPKG_ROOT, or HOME")
    endif()

    file(TO_CMAKE_PATH "${_uipc_vcpkg_root}" _uipc_vcpkg_root)
    set(_uipc_vcpkg_toolchain "${_uipc_vcpkg_root}/scripts/buildsystems/vcpkg.cmake")

    if(NOT EXISTS "${_uipc_vcpkg_toolchain}")
        find_program(_uipc_git git REQUIRED)
        get_filename_component(_uipc_vcpkg_parent "${_uipc_vcpkg_root}" DIRECTORY)
        file(MAKE_DIRECTORY "${_uipc_vcpkg_parent}")
        if(NOT EXISTS "${_uipc_vcpkg_root}/.git")
            execute_process(
                COMMAND "${_uipc_git}" clone --depth 1 --branch 2025.07.25 https://github.com/microsoft/vcpkg.git "${_uipc_vcpkg_root}"
                RESULT_VARIABLE _uipc_vcpkg_clone_result
            )
            if(NOT _uipc_vcpkg_clone_result EQUAL 0)
                message(FATAL_ERROR "Failed to clone vcpkg into ${_uipc_vcpkg_root}")
            endif()
        endif()

        if(WIN32)
            set(_uipc_vcpkg_bootstrap "${_uipc_vcpkg_root}/bootstrap-vcpkg.bat")
        else()
            set(_uipc_vcpkg_bootstrap "${_uipc_vcpkg_root}/bootstrap-vcpkg.sh")
        endif()
        execute_process(
            COMMAND "${_uipc_vcpkg_bootstrap}" -disableMetrics
            WORKING_DIRECTORY "${_uipc_vcpkg_root}"
            RESULT_VARIABLE _uipc_vcpkg_bootstrap_result
        )
        if(NOT _uipc_vcpkg_bootstrap_result EQUAL 0)
            message(FATAL_ERROR "Failed to bootstrap vcpkg in ${_uipc_vcpkg_root}")
        endif()
    endif()

    if(NOT EXISTS "${_uipc_vcpkg_toolchain}")
        message(FATAL_ERROR "vcpkg toolchain file not found: ${_uipc_vcpkg_toolchain}")
    endif()

    set(CMAKE_TOOLCHAIN_FILE "${_uipc_vcpkg_toolchain}" CACHE FILEPATH "vcpkg toolchain file" FORCE)
    set(ENV{VCPKG_ROOT} "${_uipc_vcpkg_root}")
endfunction()

# =========================================================================
# Show Logo and Options
# =========================================================================
uipc_show_logo()
uipc_find_python_executable_path()
uipc_bootstrap_vcpkg_if_needed()
uipc_show_options()
uipc_config_vcpkg_install()

set(_uipc_muda_cub_wrapper "${CMAKE_CURRENT_SOURCE_DIR}/external/muda/src/muda/cub/device/details/cub_wrapper_macro_def.inl")
if(EXISTS "${_uipc_muda_cub_wrapper}")
    file(READ "${_uipc_muda_cub_wrapper}" _uipc_muda_cub_wrapper_text)
    set(_uipc_muda_cub_wrapper_original [=[
    void*        d_temp_storage     = nullptr;                                 \
                                                                               \
    checkCudaErrors(x);                                                        \
                                                                               \
    d_temp_storage = (void*)prepare_buffer(temp_storage_bytes);                \
]=])
    set(_uipc_muda_cub_wrapper_patched [=[
    void*        d_temp_storage     = nullptr;                                 \
                                                                               \
    cudaGetLastError();                                                        \
                                                                               \
    checkCudaErrors(x);                                                        \
                                                                               \
    d_temp_storage = (void*)prepare_buffer(temp_storage_bytes);                \
]=])
    string(FIND "${_uipc_muda_cub_wrapper_text}" "${_uipc_muda_cub_wrapper_patched}" _uipc_muda_cub_wrapper_patched_pos)
    if(_uipc_muda_cub_wrapper_patched_pos EQUAL -1)
        string(FIND "${_uipc_muda_cub_wrapper_text}" "${_uipc_muda_cub_wrapper_original}" _uipc_muda_cub_wrapper_original_pos)
        if(_uipc_muda_cub_wrapper_original_pos EQUAL -1)
            message(FATAL_ERROR "Could not patch muda CUB wrapper: expected temp-storage query block not found")
        endif()
        string(REPLACE "${_uipc_muda_cub_wrapper_original}" "${_uipc_muda_cub_wrapper_patched}" _uipc_muda_cub_wrapper_text "${_uipc_muda_cub_wrapper_text}")
        file(WRITE "${_uipc_muda_cub_wrapper}" "${_uipc_muda_cub_wrapper_text}")
    endif()
endif()


# =========================================================================
#
# Libuipc Project
#
# =========================================================================

project(uipc VERSION ${UIPC_VERSION})

set_property(GLOBAL PROPERTY USE_FOLDERS ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON) # Generate compile_commands.json

# dependencies
add_subdirectory(external)

# uipc
add_subdirectory(src)

# apps
add_subdirectory(apps)

# install headers (libuipc/include)
uipc_install_headers()

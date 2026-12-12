# SPDX-License-Identifier: GPL-3.0-or-later
#
# KoraCLI: the `koracli` console task, MicroPython (the vendored core in
# third_party/micropython and KoraOS's port in port/), KoraCLI's Python side
# (koracli/, sys:koracli), the Python library (python/, sys:python) and the
# on-target Python probes (tests/target, sys:tests), built with the kernel's
# SDK and installed as the volume lays them out:
#
#   cmake -S . -B build -DKORAOS_KERNEL=../kernel
#   cmake --build build
#   cmake --install build --prefix stage
#
# KORAOS_KERNEL is a kernel checkout (kora-os/kernel); in a kora checkout it
# is the sibling submodule, the default.
cmake_minimum_required(VERSION 3.20)

if(NOT KORAOS_KERNEL AND EXISTS "${CMAKE_CURRENT_LIST_DIR}/../kernel/cmake/koraos-sdk.cmake")
    get_filename_component(KORAOS_KERNEL "${CMAKE_CURRENT_LIST_DIR}/../kernel" ABSOLUTE)
endif()
set(KORAOS_KERNEL "${KORAOS_KERNEL}" CACHE PATH "KoraOS kernel checkout (its SDK)")
if(NOT EXISTS "${KORAOS_KERNEL}/cmake/koraos-sdk.cmake")
    message(FATAL_ERROR "Set KORAOS_KERNEL to a kernel checkout with cmake/koraos-sdk.cmake")
endif()
if(NOT CMAKE_TOOLCHAIN_FILE)
    set(CMAKE_TOOLCHAIN_FILE "${KORAOS_KERNEL}/cmake/aarch64-toolchain.cmake"
        CACHE PATH "AArch64 toolchain file")
endif()
project(KoraCLI C ASM)
include("${KORAOS_KERNEL}/cmake/koraos-sdk.cmake")
find_package(Python3 REQUIRED COMPONENTS Interpreter)

# KoraCLI's console task: MicroPython with sys:koracli on a console of its own.
koraos_add_program(koracli SOURCES src/koracli.c LIBS koraos_screen FLAGS -Wextra -Werror)

# MicroPython (cmake/micropython.cmake): the core and the port in a static
# library, linked with the stack its stack check is set up for.
include(cmake/micropython.cmake)
koraos_add_micropython("${CMAKE_CURRENT_SOURCE_DIR}")
koraos_add_program(micropython SOURCES "$<TARGET_FILE:koraos_micropython>"
    FLAGS -Wl,-z,stack-size=${MICROPY_KORA_STACK_SIZE} DEPENDS koraos_micropython)

install(PROGRAMS "${koracli_ELF}" DESTINATION bin RENAME koracli)
install(PROGRAMS "${micropython_ELF}" DESTINATION bin RENAME micropython)
# KoraCLI's Python side and its help (sys:koracli), the library every
# MicroPython program finds (sys:python) and the probes the smoke test runs
# on the target (sys:tests).
file(GLOB KORACLI_FILES CONFIGURE_DEPENDS koracli/*.py koracli/*.txt)
file(GLOB PYTHON_FILES CONFIGURE_DEPENDS python/*.py)
file(GLOB TARGET_TESTS CONFIGURE_DEPENDS tests/target/*.py)
install(FILES ${KORACLI_FILES} DESTINATION koracli)
install(FILES ${PYTHON_FILES} DESTINATION python)
install(FILES ${TARGET_TESTS} DESTINATION tests)

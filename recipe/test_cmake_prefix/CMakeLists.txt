cmake_minimum_required(VERSION 3.16)
project(geant4-conda-prefix-test LANGUAGES CXX)

# Checks patches 0004 and 0005: with the development files of the dependencies
# also in a system location searched before the environment (FAKE_SYSTEM_PREFIX,
# put first in CMAKE_SYSTEM_PREFIX_PATH by the test script) and, with
# EXPECT_PKG_CONFIG, reported by pkg-config, find_package(Geant4) must still
# take them from the environment.

# First make sure the fake location really is searched first, so the check
# below cannot pass for the wrong reason.
find_library(_probe_expat NAMES expat NO_CACHE)
if(NOT _probe_expat MATCHES "^${FAKE_SYSTEM_PREFIX}/")
  message(FATAL_ERROR "Test setup: expat found at '${_probe_expat}', not in ${FAKE_SYSTEM_PREFIX}")
endif()
if(EXPECT_PKG_CONFIG)
  find_package(PkgConfig REQUIRED)
  pkg_check_modules(_probe_pc REQUIRED QUIET expat)
  if(NOT _probe_pc_LIBDIR MATCHES "^${FAKE_SYSTEM_PREFIX}/")
    message(FATAL_ERROR "Test setup: pkg-config reports expat in '${_probe_pc_LIBDIR}', not in ${FAKE_SYSTEM_PREFIX}")
  endif()
endif()

set(_pkg_config_path_before "$ENV{PKG_CONFIG_PATH}")
find_package(Geant4 REQUIRED)
if(NOT "$ENV{PKG_CONFIG_PATH}" STREQUAL "${_pkg_config_path_before}")
  message(FATAL_ERROR "PKG_CONFIG_PATH was not restored: '$ENV{PKG_CONFIG_PATH}'")
endif()

foreach(_var EXPAT_LIBRARY ZLIB_LIBRARY XercesC_LIBRARY FREETYPE_LIBRARY
             X11_X11_LIB OPENGL_opengl_LIBRARY OPENGL_gl_LIBRARY)
  message(STATUS "${_var}=${${_var}}")
  if("${${_var}}" MATCHES "^${FAKE_SYSTEM_PREFIX}/")
    message(FATAL_ERROR "${_var} was taken from the fake system location")
  endif()
endforeach()
foreach(_var EXPAT_LIBRARY ZLIB_LIBRARY XercesC_LIBRARY FREETYPE_LIBRARY)
  if(NOT ${_var})
    message(FATAL_ERROR "${_var} is not set")
  endif()
endforeach()

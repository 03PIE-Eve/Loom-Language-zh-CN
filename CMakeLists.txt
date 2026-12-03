cmake_minimum_required(VERSION 3.21)
project(LanguageZhCN LANGUAGES NONE)

set(PLUGIN_RUNTIME_SDK_CMAKE_DIR "" CACHE PATH "Path to the installed PluginRuntime SDK CMake scripts")
set(package_writer "${PLUGIN_RUNTIME_SDK_CMAKE_DIR}/WriteExtensionPackage.cmake")
if(NOT IS_ABSOLUTE "${PLUGIN_RUNTIME_SDK_CMAKE_DIR}" OR NOT EXISTS "${package_writer}")
    message(FATAL_ERROR "Set PLUGIN_RUNTIME_SDK_CMAKE_DIR to the installed SDK's absolute CMake script directory")
endif()
include("${PLUGIN_RUNTIME_SDK_CMAKE_DIR}/PluginRuntimeExtensionRelease.cmake")

set(descriptor "${CMAKE_CURRENT_SOURCE_DIR}/package.json")
set(readme "${CMAKE_CURRENT_SOURCE_DIR}/extension-readme.md")
set(changelog "${CMAKE_CURRENT_SOURCE_DIR}/CHANGELOG.md")
set(license "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE")
set(icon "${CMAKE_CURRENT_SOURCE_DIR}/icon.png")
file(READ "${descriptor}" metadata)
string(JSON module GET "${metadata}" moduleId)
string(JSON version GET "${metadata}" version)
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${descriptor}")
set(package "${CMAKE_CURRENT_BINARY_DIR}/dist/${module}-${version}.pluginpkg")
string(JSON translation_count LENGTH "${metadata}" translations)
if(translation_count LESS 1)
    message(FATAL_ERROR "Declare at least one translation file in package.json")
endif()
math(EXPR last_translation "${translation_count} - 1")
set(translation_files)
foreach(index RANGE ${last_translation})
    string(JSON file GET "${metadata}" translations ${index} path)
    list(APPEND translation_files "${CMAKE_CURRENT_SOURCE_DIR}/${file}")
endforeach()

add_custom_command(OUTPUT "${package}"
    COMMAND "${CMAKE_COMMAND}" "-DPACKAGE_JSON=${descriptor}"
        "-DICON=${icon}" "-DREADME=${readme}" "-DCHANGELOG=${changelog}"
        "-DLICENSE=${license}" "-DOUTPUT=${package}" -P "${package_writer}"
    DEPENDS "${descriptor}" ${translation_files} "${icon}" "${readme}" "${changelog}" "${license}" "${package_writer}"
    VERBATIM)
plugin_runtime_add_extension_release(package_zh_cn PACKAGE "${package}")

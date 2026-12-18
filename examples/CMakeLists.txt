# SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
cmake_minimum_required(VERSION 3.30...4.6)

include(../infra/cmake/enable-experimental-import-std.cmake)

project(beman.transform_view.examples LANGUAGES CXX VERSION 0.2.2)

if(PROJECT_IS_TOP_LEVEL)
    find_package(beman.transform_view 0.2.2 EXACT REQUIRED)
endif()

set(ALL_EXAMPLES transform_view_direct_usage)

message("Examples to be built: ${ALL_EXAMPLES}")

foreach(example ${ALL_EXAMPLES})
    add_executable(beman.transform_view.examples.${example})
    target_sources(
        beman.transform_view.examples.${example}
        PRIVATE ${example}.cpp
    )
    target_link_libraries(
        beman.transform_view.examples.${example}
        PRIVATE beman::transform_view
    )
    if(BEMAN_TRANSFORM_VIEW_USE_MODULES AND CMAKE_VERSION VERSION_LESS "4.5.0")
        set_target_properties(
            beman.transform_view.examples.${example}
            PROPERTIES CXX_MODULE_STD ON
        )
    endif()
endforeach()

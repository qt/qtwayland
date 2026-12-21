# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: LicenseRef-Qt-Commercial OR BSD-3-Clause

cmake_minimum_required(VERSION 3.14)
project(qtshell LANGUAGES CXX)

if(NOT DEFINED INSTALL_EXAMPLESDIR)
    set(INSTALL_EXAMPLESDIR "examples")
endif()

set(INSTALL_EXAMPLEDIR "${INSTALL_EXAMPLESDIR}/wayland/qtshell")

find_package(Qt6 REQUIRED COMPONENTS Core Gui Qml)

qt_standard_project_setup()

qt_add_executable(qtshell
    main.cpp
)

set_target_properties(qtshell PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE TRUE
)

target_link_libraries(qtshell PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Qml
)

# Resources:
set(qtshell_resource_files
    "images/background.jpg"
    "qml/Chrome.qml"
    "qml/CompositorScreen.qml"
    "qml/main.qml"
)

qt_add_resources(qtshell "qtshell"
    PREFIX
        "/"
    FILES
        ${qtshell_resource_files}
)

install(TARGETS qtshell
    RUNTIME DESTINATION "${INSTALL_EXAMPLEDIR}"
    BUNDLE DESTINATION "${INSTALL_EXAMPLEDIR}"
    LIBRARY DESTINATION "${INSTALL_EXAMPLEDIR}"
)

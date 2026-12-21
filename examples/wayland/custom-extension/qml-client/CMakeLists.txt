# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: LicenseRef-Qt-Commercial OR BSD-3-Clause

cmake_minimum_required(VERSION 3.16)
project(custom-extension-qml-client)

if(NOT DEFINED INSTALL_EXAMPLESDIR)
    set(INSTALL_EXAMPLESDIR "examples")
endif()

set(INSTALL_EXAMPLEDIR "${INSTALL_EXAMPLESDIR}/wayland/custom-extension/qml-client")

find_package(Qt6 REQUIRED COMPONENTS Core GuiPrivate Qml Quick WaylandClient)

qt_standard_project_setup()

qt_policy(SET QTP0001 NEW)
qt_add_executable(custom-extension-qml-client
    ../client-common/customextension.cpp ../client-common/customextension.h
    main.cpp
)

qt_generate_wayland_protocol_client_sources(custom-extension-qml-client
    FILES
        ${CMAKE_CURRENT_SOURCE_DIR}/../protocol/custom.xml
)

set_target_properties(custom-extension-qml-client PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE TRUE
)

target_link_libraries(custom-extension-qml-client PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::GuiPrivate
    Qt6::Qml
    Qt6::Quick
    Qt6::WaylandClient
)

# Resources:
set(qml_resource_files
    "main.qml"
)

qt_add_resources(custom-extension-qml-client "qml"
    PREFIX
        "/"
    FILES
        ${qml_resource_files}
)

target_include_directories(custom-extension-qml-client PUBLIC ../client-common/)

qt_add_qml_module(custom-extension-qml-client
  URI io.qt.examples.customextension
  VERSION 1.0
)

install(TARGETS custom-extension-qml-client
    RUNTIME DESTINATION "${INSTALL_EXAMPLEDIR}"
    BUNDLE DESTINATION "${INSTALL_EXAMPLEDIR}"
    LIBRARY DESTINATION "${INSTALL_EXAMPLEDIR}"
)

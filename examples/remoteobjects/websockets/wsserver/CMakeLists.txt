# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: LicenseRef-Qt-Commercial OR BSD-3-Clause

cmake_minimum_required(VERSION 3.16)
project(wsserver LANGUAGES CXX)

if(NOT DEFINED INSTALL_EXAMPLESDIR)
    set(INSTALL_EXAMPLESDIR "examples")
endif()

set(INSTALL_EXAMPLEDIR "${INSTALL_EXAMPLESDIR}/remoteobjects/websockets/wsserver")

find_package(Qt6 REQUIRED COMPONENTS Core Gui RemoteObjects WebSockets Widgets)

qt_standard_project_setup()

qt_add_executable(wsserver
    websocketiodevice.cpp websocketiodevice.h
    main.cpp
)

set_target_properties(wsserver PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE FALSE
)

target_link_libraries(wsserver PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::RemoteObjects
    Qt6::WebSockets
    Qt6::Widgets
)

# Resources:
set(sslcert_resource_files
    "sslcert/client.crt"
    "sslcert/client.key"
    "sslcert/rootCA.key"
    "sslcert/rootCA.pem"
    "sslcert/rootCA.srl"
    "sslcert/server.crt"
    "sslcert/server.key"
)

qt_add_resources(wsserver "sslcert"
    PREFIX
        "/"
    FILES
        ${sslcert_resource_files}
)

install(TARGETS wsserver
    RUNTIME DESTINATION "${INSTALL_EXAMPLEDIR}"
    BUNDLE DESTINATION "${INSTALL_EXAMPLEDIR}"
    LIBRARY DESTINATION "${INSTALL_EXAMPLEDIR}"
)

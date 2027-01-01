cmake_minimum_required(VERSION 3.21)
project(CompilerIDE VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

if(MSVC)
    add_compile_options(/bigobj)
endif()

find_package(Qt6 REQUIRED COMPONENTS
    Core Gui Widgets
    Pdf PdfWidgets Svg SvgWidgets
    Network Concurrent Multimedia MultimediaWidgets DBus
    Charts WebEngineWidgets WebChannel
    Quick QuickWidgets Qml
    QuickControls2 QuickLayouts
)

set(SOURCES main.cpp MarkdownEditor.cpp)
set(HEADERS MarkdownEditor.h)
set(FORMS mainwindow.ui)
set(RESOURCES resources.qrc)

if(WIN32)
    add_executable(CompilerIDE WIN32 ${SOURCES} ${HEADERS} ${FORMS} ${RESOURCES})
else()
    add_executable(CompilerIDE ${SOURCES} ${HEADERS} ${FORMS} ${RESOURCES})
endif()

# Fluent-Qt: local source subproject (CompilerIDE/Fluent-Qt, tag v1.12.4)
add_subdirectory(Fluent-Qt)

target_link_libraries(CompilerIDE PRIVATE
    Qt6::Core Qt6::Gui Qt6::Widgets
    Qt6::Pdf Qt6::PdfWidgets Qt6::Svg Qt6::SvgWidgets
    Qt6::Network Qt6::Concurrent Qt6::Multimedia Qt6::MultimediaWidgets
    Qt6::DBus Qt6::Charts Qt6::WebEngineWidgets
    Qt6::Quick Qt6::QuickWidgets Qt6::WebChannel
    Qt6::QuickControls2 Qt6::QuickLayouts
    Qt6::Qml
)
target_link_libraries(CompilerIDE PRIVATE FluentQt::FluentQt)

target_compile_definitions(CompilerIDE PRIVATE QT_CHARTS_USE_NAMESPACE)

if(WIN32)
    target_link_libraries(CompilerIDE PRIVATE
        kernel32 user32 gdi32 winspool shell32 ole32 oleaut32 uuid comdlg32 advapi32 dwmapi
    )

    get_target_property(QT_QMAKE_EXECUTABLE Qt6::qmake IMPORTED_LOCATION)
    get_filename_component(QT_BIN_DIR "${QT_QMAKE_EXECUTABLE}" DIRECTORY)
    find_program(QT_WINDEPLOYQT_EXECUTABLE
        NAMES windeployqt.exe windeployqt
        PATHS "${QT_BIN_DIR}"
        NO_DEFAULT_PATH
        NO_CACHE
        REQUIRED
    )

    set(QML_SCAN_DIR "${CMAKE_CURRENT_BINARY_DIR}/qml-deploy-scan")
    file(MAKE_DIRECTORY "${QML_SCAN_DIR}")
    file(WRITE "${QML_SCAN_DIR}/Imports.qml" [=[
import QtQuick
import QtQuick.Controls
import QtQuick.Controls.Fusion
import QtQuick.Layouts
Item {}
]=])

    add_custom_command(TARGET CompilerIDE POST_BUILD
        COMMAND "${CMAKE_COMMAND}" -E env
            "PATH=${QT_BIN_DIR};$ENV{PATH}"
            "${QT_WINDEPLOYQT_EXECUTABLE}"
            "$<IF:$<CONFIG:Debug>,--debug,--release>"
            --qmldir "${QML_SCAN_DIR}"
            --qml-deploy-dir "$<TARGET_FILE_DIR:CompilerIDE>/qml"
            "$<TARGET_FILE:CompilerIDE>"
        VERBATIM
    )
endif()
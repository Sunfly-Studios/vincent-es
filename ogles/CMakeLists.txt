cmake_minimum_required(VERSION 3.15)
project(VincentES LANGUAGES CXX)

option(VINCENT_COMMON_LITE "Build OpenGL ES Common-Lite (no float exports)" ON)

set(SOURCES
    src/arithmetic.cpp
    src/Config.cpp
    src/Context.cpp
    src/ContextBuffer.cpp
    src/ContextLight.cpp
    src/ContextLines.cpp
    src/ContextMaterial.cpp
    src/ContextMatrix.cpp
    src/ContextPoints.cpp
    src/ContextRaster.cpp
    src/ContextRender.cpp
    src/ContextTexture.cpp
    src/ContextTriangles.cpp
    src/ContextViewport.cpp
    src/Display.cpp
    src/fixed.cpp
    src/gl.cpp
    src/Light.cpp
    src/linalg.cpp
    src/Material.cpp
    src/MatrixStack.cpp
    src/Rasterizer.cpp
    src/RasterizerState.cpp
    src/RasterizerTriangles.cpp
    src/Texture.cpp
    src/Utils.cpp
    src/FunctionCacheStub.cpp
    src/WinCE/ContextWinCE.cpp
    src/WinCE/egl.cpp
    src/WinCE/OGLES.cpp
    src/WinCE/stdafx.cpp
    src/WinCE/Surface.cpp
)

if(VINCENT_COMMON_LITE)
    set(TARGET_NAME libGLES_CL)
else()
    set(TARGET_NAME libGLES_CM)
    list(APPEND SOURCES src/ContextFloat.cpp)
endif()

add_library(${TARGET_NAME} SHARED ${SOURCES})

target_include_directories(${TARGET_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/src/WinCE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/arm
    ${CMAKE_CURRENT_SOURCE_DIR}/src/codegen
)

target_compile_definitions(${TARGET_NAME} PRIVATE
    EGL_ON_WINCE
    OGLES_EXPORTS
    EGL_NO_COMPILE
    _CRT_SECURE_NO_WARNINGS
    $<$<BOOL:${VINCENT_COMMON_LITE}>:COMMON_LITE>
)

target_link_libraries(${TARGET_NAME} PRIVATE gdi32 user32)

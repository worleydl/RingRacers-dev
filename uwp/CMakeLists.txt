cmake_minimum_required(VERSION 3.14)

# Setup UWP platform
set(CMAKE_SYSTEM_NAME WindowsStore)
set(CMAKE_SYSTEM_VERSION 10.0.19041.0)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Build type (Debug, Release, RelWithDebInfo, MinSizeRel)" FORCE)
endif()

# Define project
project(ringracers-uwp LANGUAGES CXX)
set_directory_properties(PROPERTIES VS_STARTUP_PROJECT ${PROJECT_NAME})

# Config for main build path (must build original project first)
set(RR_DIR "" CACHE PATH "")
if(NOT RR_DIR)
	message(FATAL_ERROR "RR_DIR must be set to a valid path pointing to the static lib build")
endif()

add_executable(${PROJECT_NAME} WIN32
	main.cpp
)

set(BinDeps
	${RR_DIR}/bin/libringracers.dll

	${RR_DIR}/_deps/uwplibs-src/x64/bin/dxil.dll
	${RR_DIR}/_deps/uwplibs-src/x64/bin/libgallium_wgl.dll
	${RR_DIR}/_deps/uwplibs-src/x64/bin/libglapi.dll
	${RR_DIR}/_deps/uwplibs-src/x64/bin/libuwp.dll
	${RR_DIR}/_deps/uwplibs-src/x64/bin/opengl32.dll
	${RR_DIR}/_deps/uwplibs-src/x64/bin/SDL2.dll
	${RR_DIR}/_deps/uwplibs-src/x64/bin/z-1.dll

	Package.appxmanifest
)

source_group("BinDeps" FILES ${BinDeps})
set_source_files_properties(${BinDeps} PROPERTIES
	VS_COPY_TO_OUT_DIR Always
	VS_DEPLOYMENT_CONTENT TRUE
	VS_DEPLOYMENT_LOCATION "."
)

set(PkgAssets
	Assets/LockScreenLogo.scale-200.png
	Assets/Square44x44Logo.targetsize-24_altform-unplated.png
	Assets/Square44x44Logo.scale-200.png
	Assets/Square150x150Logo.scale-200.png
	Assets/StoreLogo.png
)
source_group("PkgAssets" FILES ${PkgAssets})
set_source_files_properties(${PkgAssets} PROPERTIES
	#VS_COPY_TO_OUT_DIR Always
	VS_DEPLOYMENT_CONTENT TRUE
	VS_DEPLOYMENT_LOCATION "Assets"
)

target_sources(${PROJECT_NAME} PRIVATE
	${BinDeps}
	${PkgAssets}
)

target_include_directories(${PROJECT_NAME} PRIVATE
	${RR_DIR}/_deps/uwplibs-src/x64/include
)

set(BinLibs
	${RR_DIR}/src/libringracers.dll.a

	${RR_DIR}/_deps/uwplibs-src/x64/lib/libuwp.lib
	${RR_DIR}/_deps/uwplibs-src/x64/lib/SDL2.lib
)

target_link_libraries(${PROJECT_NAME} PRIVATE ${BinLibs} WindowsApp.lib OneCore.lib)
set_target_properties(${PROJECT_NAME} PROPERTIES VS_WINDOWS_TARGET_PLATFORM_MIN_VERSION 10.0.19041.0)

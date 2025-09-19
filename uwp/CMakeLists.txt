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

set (VCPKG_BASE "${RR_DIR}/vcpkg_installed/x64-windows-static-md/lib")
set(BinLibs
	${RR_DIR}/src/ringracers.lib

	${RR_DIR}/src/acs/vm/ACSVM/acsvm.lib
	${RR_DIR}/thirdparty/discord-rpc/discord-rpc.lib
	${RR_DIR}/thirdparty/glad/glad.lib
	${RR_DIR}/thirdparty/imgui/imgui.lib
	${RR_DIR}/thirdparty/libwebm/libwebm_mkvmuxer.lib
	${RR_DIR}/thirdparty/renamenoise/renamenoise.lib
	${RR_DIR}/thirdparty/stb/Stb.lib
	${RR_DIR}/thirdparty/tracy/TracyClient.lib
	${RR_DIR}/thirdparty/vma/VulkanMemoryAllocator.lib
	${RR_DIR}/thirdparty/xmp-lite/xmp-lite.lib

	# vcpkg
	${VCPKG_BASE}/jpeg.lib
	${VCPKG_BASE}/libcurl.lib
	${VCPKG_BASE}/libpng16.lib
	${VCPKG_BASE}/ogg.lib
	${VCPKG_BASE}/opus.lib
	${VCPKG_BASE}/turbojpeg.lib
	${VCPKG_BASE}/vorbis.lib
	${VCPKG_BASE}/vorbisenc.lib
	${VCPKG_BASE}/vorbisfile.lib
	${VCPKG_BASE}/vpx.lib
	${VCPKG_BASE}/yuv.lib
	${VCPKG_BASE}/zlib.lib

	# UWP specific stuff
	${RR_DIR}/_deps/uwplibs-src/x64/lib/libuwp.lib
	${RR_DIR}/_deps/uwplibs-src/x64/lib/SDL2.lib

	# Sys libs
	WS2_32.lib
	OneCore.lib
	WindowsApp.lib
)

target_link_libraries(${PROJECT_NAME} PRIVATE ${BinLibs})
set_target_properties(${PROJECT_NAME} PROPERTIES VS_WINDOWS_TARGET_PLATFORM_MIN_VERSION 10.0.19041.0)

cmake_minimum_required(VERSION 3.15)

project(face_detector LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(ONNXRUNTIME_DIR ${CMAKE_SOURCE_DIR}/3rdparty/onnxruntime)
set(EIGEN3_INCLUDE_DIR ${PROJECT_SOURCE_DIR}/3rdparty/eigen)
if(MSVC)
    # 方法1：使用/utf-8参数
    add_compile_options(/utf-8)

    # 或者设置C++源文件编码
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /utf-8")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} /utf-8")
endif()

if(NOT EXISTS "${EIGEN3_INCLUDE_DIR}")
    message(FATAL_ERROR "Eigen3 include directory not found at '${EIGEN3_INCLUDE_DIR}'. \n"
            "Please make sure the Eigen library is placed in the 'extern/eigen' sub-directory of your project.")
else()
    message(STATUS "Found Eigen3 at: ${EIGEN3_INCLUDE_DIR}")
endif()

include_directories(${ONNXRUNTIME_DIR}/include ${EIGEN3_INCLUDE_DIR})

# 查找 ONNX Runtime 的库文件 (onnxruntime.lib)
find_library(ONNXRUNTIME_LIB
        NAMES onnxruntime
        PATHS ${ONNXRUNTIME_DIR}/lib
        REQUIRED
)


set(OpenCV_DIR ${CMAKE_SOURCE_DIR}/3rdparty/opencv)

# 查找 OpenCV 包，并指定版本和需要的模块
find_package(OpenCV REQUIRED
        COMPONENTS core highgui imgcodecs imgproc
)

if(OpenCV_FOUND)
    message(STATUS "OpenCV found at: ${OpenCV_DIR}")
    include_directories(${OpenCV_INCLUDE_DIRS})
else()
    message(FATAL_ERROR "OpenCV not found!")
endif()



include_directories(${CMAKE_SOURCE_DIR}/src)



add_executable(face_detector
        main.cpp
        src/FaceDetector.cpp
        src/OnnxEngine.cpp
)
target_link_libraries(face_detector PRIVATE
        ${ONNXRUNTIME_LIB}
        ${OpenCV_LIBS}
)

message(STATUS "Configuring post-build steps to copy DLLs...")

add_custom_command(TARGET face_detector POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${ONNXRUNTIME_DIR}/lib/onnxruntime.dll"
        $<TARGET_FILE_DIR:face_detector>
        COMMENT "Copying onnxruntime.dll to output directory"
)

set(OPENCV_BIN_DIR ${OpenCV_DIR}/x64/vc16/bin)
file(GLOB OPENCV_DLLS "${OPENCV_BIN_DIR}/*.dll")

if(OPENCV_DLLS)
    add_custom_command(TARGET face_detector POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different
            ${OPENCV_DLLS}
            $<TARGET_FILE_DIR:face_detector>
            COMMENT "Copying OpenCV DLLs to output directory"
    )
else()
    message(WARNING "Could not find OpenCV DLLs at ${OPENCV_BIN_DIR}. You may need to copy them manually to run the executable.")
endif()
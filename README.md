# RetinaFace C++ 高性能推理实现 (ONNX Runtime + Eigen)

这是一个基于 **C++17**、**ONNX Runtime** 和 **Eigen** 库实现的 **RetinaFace** 人脸检测项目。代码经过精心设计和优化，实现了高吞吐、低延迟的CPU端推理。

该项目旨在提供一个生产级的、易于集成的人脸检测解决方案。**目前项目仅在 Windows 11 (MSVC 2019/2022) 平台下经过完整编译和测试。**

![效果图](result.png)
*(上图为项目运行后生成的 `result.png` 示例)*

## ✨ 功能特性

*   **高性能**:
    *   核心后处理（边界框解码、关键点解码）使用 **Eigen** 库进行向量化计算，充分利用CPU的SIMD指令集，性能远超普通循环。
    *   非极大值抑制（NMS）同样使用 **Eigen** 进行加速，有效降低了后处理瓶颈。
*   **跨平台潜力**:
    *   使用 **CMake** 构建项目，理论上可在 Windows, Linux, macOS 等主流操作系统上编译。
*   **代码清晰**:
    *   采用 `pre_process` -> `infer` -> `post_process` 的经典三段式设计，逻辑清晰，易于理解和二次开发。
    *   面向对象的封装，将所有检测逻辑封装在 `Detector` 类中，调用简单。
*   **现代化**:
    *   使用 **C++17** 标准，代码简洁高效。

## 🔧 环境依赖 (Prerequisites)

本项目已将所有必要的第三方库打包，你只需要准备基础的编译环境即可。

1.  **C++ 编译器**: 支持 C++17 标准 (已在 **MSVC 2019/2022** 测试通过)。
2.  **CMake**: 版本 3.14 或更高。

## 🚀 快速开始 (Quick Start)

### 步骤 1: 克隆项目

```bash
git clone <你的仓库地址>
cd <你的项目目录>
```

### 步骤 2: 下载依赖和模型

1.  **下载所有第三方依赖库 (OpenCV, ONNX Runtime, Eigen)**:
    *   **文件**: `3rdparty.zip`
    *   **下载地址**: [百度网盘链接](https://pan.baidu.com/s/1OVNgy9zTLyN4TkDtYBrvEw?pwd=4qpa)
    *   **提取码**: `4qpa`
    *   **重要**: 下载后，请**解压到项目根目录**，确保 `3rdparty` 文件夹位于项目顶层。

2.  **下载 ONNX 模型权重**:
    *   **模型**: `retinaface_resnet50.onnx` (或其他兼容模型)
    *   **下载地址**: [百度网盘链接](https://pan.baidu.com/s/1vLqSu19i5lYkMsP3CiImXQ?pwd=cgme)
    *   **提取码**: `cgme`
    *   **重要**: 下载后，请在项目根目录下创建 `model` 文件夹，并将模型文件放入其中。

### 步骤 3: 确认项目结构

完成上述步骤后，你的项目目录结构应如下所示：

```
retinaface_cpp/
├── CMakeLists.txt
├── main.cpp              # <-- 主程序入口
├── src/                  # <-- 检测器核心代码
│   ├── FaceDetector.h
│   └── FaceDetector.cpp
├── model/
│   └── retinaface_resnet50.onnx
└── 3rdparty/             # <-- 所有第三方依赖
    ├── opencv/
    ├── onnxruntime/
    └── eigen/
```

### 步骤 4: 编译项目

打开终端或命令行工具（如 x64 Native Tools Command Prompt for VS），进入项目根目录。

#### 在 Windows (已在 Win11 + VS2019/2022 测试)

```bash
# 创建并进入 build 目录
mkdir build
cd build

# 运行 CMake，-A x64 指定64位构建
# 无需指定依赖路径，CMake会自动在 3rdparty 文件夹中查找
cmake .. -G "Visual Studio 16 2019" -A x64

# 编译 (推荐使用 Release 模式以获得最佳性能)
cmake --build . --config Release
```

#### 在 Linux / macOS (理论上可行，未经验证)

```bash
# 创建并进入 build 目录
mkdir -p build && cd build

# 运行 CMake
cmake .. -DCMAKE_BUILD_TYPE=Release

# 编译
make -j$(nproc)
```

### 步骤 5: 运行程序

编译成功后，可执行文件会生成在 `build` 目录中 (Windows上位于 `build/Release/`)。

程序接受两个命令行参数：模型路径和图片路径。

```bash
# 在 build 目录下运行
# Windows
.\Release\face_detector.exe ..\model\retinaface_resnet50.onnx ..\sample.png

# Linux / macOS
./face_detector ../model/retinaface_resnet50.onnx ../sample.png
```

程序运行后，会打印检测到的人脸数量和平均推理耗时，并在项目根目录下生成一张名为 `result.png` 的结果图。

## 📂 代码结构

*   `main.cpp`: 主程序入口，负责读取图片、调用检测器、计时和绘制结果。
*   `src/FaceDetector.h`: `Detector` 类的头文件，定义了人脸检测器的接口和成员。
*   `src/FaceDetector.cpp`: `Detector` 类的实现文件，包含了**预处理、推理、后处理（Eigen加速）和NMS（Eigen加速）**的全部逻辑。
*   `3rdparty/`: 存放所有第三方依赖库。

## 🤝 致谢

*   感谢原始 **RetinaFace** 算法的作者。
*   感谢 **ONNX Runtime**, **OpenCV**, **Eigen** 等优秀的开源库。
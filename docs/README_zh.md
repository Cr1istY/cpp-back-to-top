### C++ 机器人学与人工智能学习之旅

持续更新中...

本项目记录了我系统学习**现代 C++** 的过程，旨在为**机器人学 (ROS/ROS2)** 和**人工智能**开发打下坚实基础。

这个仓库汇集了我的代码示例、练习项目和学习笔记。我的重点是掌握高性能、内存管理以及机器人学和 AI 应用所需的系统级编程技能，并致力于编写健壮、高效的现代 C++ (C++11/14/17/20) 代码。

---

### 学习目标

本项目的主要目标是实现从 C++ 基础语法到编写适用于以下领域的健壮、高效现代 C++ 代码的转变：

-   为**机器人操作系统 (ROS/ROS2)** 开发节点和算法。
-   使用 C++ 后端（如 **LibTorch**、**TensorRT**）实现高性能的 AI 推理和训练流程。

---

### 核心内容

以下是我正在学习和实践的核心概念：

-   **现代 C++ 基础:**
    -   智能指针（`std::unique_ptr`, `std::shared_ptr`）以实现自动内存管理。
    -   移动语义和右值引用，用于性能优化。
    -   Lambda 表达式和现代并发编程（`std::thread`, `std::async`）。
-   **面向对象编程 (OOP):**
    -   类设计、继承和多态。
    -   与机器人学相关的设计模式（单例模式、工厂模式、观察者模式）。
-   **构建系统与工具:**
    -   **CMake:** 为多文件项目编写 `CMakeLists.txt`。
    -   **Git:** 版本控制最佳实践。
    -   **GDB/Valgrind:** 调试和内存泄漏检测。
-   **数据结构与算法:**
    -   STL 容器（`std::vector`, `std::map`, `std::queue`）。
    -   用于路径规划和数据处理的算法。

---

### 技术栈

| 类别 | 技术 |
| :--- | :--- |
| **编程语言** | C++ (17/20) |
| **构建系统** | CMake, Make |
| **库** | Eigen, OpenCV (计划中), PyTorch C++ API (计划中) |
| **中间件** | ROS 2 (Humble/Iron) (计划中) |
| **操作系统** | Ubuntu Linux |

---

### 仓库结构

```text
.
├── basics/             # C++ 核心语法和面向对象编程练习
├── cmake_template/     # 标准的 CMake 配置模板
├── algorithms/         # 常用算法的实现
├── ros2_preparation/   # 专门为 ROS2 节点准备的代码
└── README.md
```

---

### 如何构建与运行

大多数示例都使用 CMake 构建。要构建一个项目，请进入其目录并运行以下命令：

```bash
mkdir build
cd build
cmake ..
make
./executable_name
```

---

### 学习资源

-   **书籍:** 《C++ 之旅》(Bjarne Stroustrup), 《Effective Modern C++》(Scott Meyers)。
-   **文档:**
-   **ROS:**

---

### 许可证

本项目是开源的，遵循 [MIT 许可证](../LICENSE)。

---

### Contributors

<a href="https://github.com/Cr1istY/cpp-back-to-top/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Cr1istY/cpp-back-to-top" />
</a>

---

> **"Talk is cheap. Show me the code."** — Linus Torvalds

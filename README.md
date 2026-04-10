###  C++ for Robotics & AI

not finished yet...

[中文](./docs/README_zh.md)

A structured journey into mastering **Modern C++** to build a solid foundation for **Robotics (ROS/ROS2)** and **Artificial Intelligence** development.

This repository serves as a collection of code examples, exercises, and notes documenting my progress in learning C++ with a specific focus on performance, memory management, and system-level programming required for robotics and AI applications.

---

###  Goal

The primary objective is to transition from basic C++ syntax to writing robust, efficient, and modern C++ code (C++11/14/17/20) suitable for:
-   Developing nodes and algorithms for the **Robot Operating System (ROS/ROS2)**.
-   Implementing high-performance AI inference and training pipelines using C++ backends (e.g., **LibTorch**, **TensorRT**).

---

###  Topics Covered

Here is a breakdown of the concepts I am currently exploring:

-   **Modern C++ Fundamentals:**
    -   Smart Pointers (`std::unique_ptr`, `std::shared_ptr`) for automatic memory management.
    -   Move Semantics and Rvalue references for performance optimization.
    -   Lambda expressions and modern concurrency (`std::thread`, `std::async`).
-   **Object-Oriented Programming (OOP):**
    -   Class design, inheritance, and polymorphism.
    -   Design Patterns relevant to robotics (Singleton, Factory, Observer).
-   **Build Systems & Tools:**
    -   **CMake:** Writing `CMakeLists.txt` for multi-file projects.
    -   **Git:** Version control best practices.
    -   **GDB/Valgrind:** Debugging and memory leak detection.
-   **Data Structures & Algorithms:**
    -   STL containers (`std::vector`, `std::map`, `std::queue`).
    -   Algorithms for path planning and data processing.

---

### ️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Language** | C++ (17/20) |
| **Build System** | CMake, Make |
| **Libraries** | Eigen, OpenCV (planned), PyTorch C++ API (planned) |
| **Middleware** | ROS 2 (Humble/Iron) (planned) |
| **OS** | Ubuntu Linux |

---

###  Repository Structure

```text
.
├── basics/             # Core C++ syntax and OOP exercises
├── cmake_template/     # Standard CMake configurations
├── algorithms/         # Implementation of common algorithms
├── ros2_preparation/   # Code specifically preparing for ROS2 nodes
└── README.md
```

---

###  How to Build and Run

Most examples use CMake. To build a project, navigate to the specific directory and run:

```bash
mkdir build
cd build
cmake ..
make
./executable_name
```

---

###  Learning Resources

-   **Books:** *A Tour of C++* by Bjarne Stroustrup, *Effective Modern C++* by Scott Meyers.
-   **Documentation:** [cppreference.com](https://en.cppreference.com/)
-   **ROS:** [ROS 2 Documentation](https://docs.ros.org/)

---

###  License

This project is open source and available under the [MIT License](LICENSE).

---

### Contributors

<a href="https://github.com/Cr1istY/cpp-back-to-top/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Cr1istY/cpp-back-to-top" />
</a>

---

> **"Talk is cheap. Show me the code."** — Linus Torvalds


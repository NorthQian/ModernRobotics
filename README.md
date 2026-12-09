# 《现代机器人学：力学、规划与控制》代码库

此仓库配套 Kevin Lynch 和 Frank Park 的[《现代机器人学：力学、规划与控制》](http://modernrobotics.org)（剑桥大学出版社，2017）。[用户手册](/doc/MRlib.pdf)位于 doc 目录，并以 MATLAB 语法提供函数概览。

- [Python 使用说明](packages/Python/README.md)
- [MATLAB 使用说明与函数索引](packages/MATLAB/README.md)
- [Mathematica 使用说明](packages/Mathematica/README.md)

每个函数的源码注释给出所需输入、用法示例和预期输出。函数按教材首次介绍的章节组织。用户手册省略了向量范数、归一化、近零判断、矩阵乘法和求逆等基础操作。代码以易读和教学为目标，便于理解教材概念，效率和健壮性未作专门优化。

## 社区实现

- [C++ 版](https://github.com/Le0nX/ModernRoboticsCpp)
- [Julia 版](https://github.com/ferrolho/ModernRoboticsBook.jl)
- [Nim 版](https://github.com/Nimbotics/ModernRoboticsNim)
- [基于 PyTorch 的 Python 版](https://github.com/Agaggar/PyTorch_MR/tree/master/packages/Python/modern_robotics/pytorch_mr)
- [Rust 版](https://crates.io/crates/modern_robotics_rust)

## 基于本库的项目

- KinematicsFromDescriptionTool 使用 ROS 和 Python 3，从 URDF 或 `robot_description` 参数计算运动学输入。[项目地址](https://github.com/Interbotix/kinematics_from_description)
- mr_urdf_loader 生成运动学和动力学所需的 `M`、`Slist`、`Blist`、`Mlist` 和 `Glist`，并提供基于 PyBullet 的 UR5 仿真。[项目地址](https://github.com/tjdalsckd/mr_urdf_loader)
- tf_rbdl 使用 TensorFlow 重构 Python 版本。[项目地址](https://github.com/junhyeokahn/tf_rbdl#tf_rbdl)

欢迎贡献。上述第三方项目的可靠性由其维护者负责。

---

**英文原版 / Original English**

# Modern Robotics:  Mechanics, Planning, and Control
# Code Library

This repository contains the code library accompanying [_Modern Robotics: 
Mechanics, Planning, and Control_](http://modernrobotics.org) (Kevin Lynch 
and Frank Park, Cambridge University Press 2017). The 
[user manual](/doc/MRlib.pdf) is in the doc directory.

The functions are available in:

* Python
* MATLAB
* Mathematica

Each function has a commented section above it explaining the inputs required for its use as well as an example of how it can be used and what the output will be. This repository also contains a pdf document that provides an overview of the available functions using MATLAB syntax. Functions are organized according to the chapter in which they are introduced in the book. Basic functions, such as functions to calculate the magnitude of a vector, normalize a vector, test if the value is near zero, and perform matrix operations such as multiplication and inverses, are not documented here.

The primary purpose of the provided software is to be easy to read and educational, reinforcing the concepts in the book. The code is optimized neither for efficiency nor robustness.

Some unofficial versions in other languages are being developed:
* [C++ version](https://github.com/Le0nX/ModernRoboticsCpp)
* [Julia version](https://github.com/ferrolho/ModernRoboticsBook.jl)
* [Nim version](https://github.com/Nimbotics/ModernRoboticsNim)
* [Python version using PyTorch](https://github.com/Agaggar/PyTorch_MR/tree/master/packages/Python/modern_robotics/pytorch_mr)
* [Rust version](https://crates.io/crates/modern_robotics_rust)

Some libraries built on ours:
* [KinematicsFromDescriptionTool](https://github.com/Interbotix/kinematics_from_description), which calculates the kinematics input parameters from a robot's URDF or robot_description parameter using ROS and Python3.
* [mr_urdf_loader](https://github.com/tjdalsckd/mr_urdf_loader), which generates `M`, `Slist`, `Blist`, `Mlist` and `Glist` parameters for kinematics and dynamics. It also provides UR5 simulation using `PyBullet`.
* [tf_rbdl](https://github.com/junhyeokahn/tf_rbdl#tf_rbdl), which refactors the Python version using the package `tensorflow`.

Any contribution is welcomed but the maintenance team for this library here doesn't vouch for the reliability of those projects.

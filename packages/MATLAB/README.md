# MATLAB 版 Modern Robotics 使用说明

## 加载与查帮助

MATLAB 需把 `mr` 子目录加入搜索路径。本地仓库的调用方式如下。

```matlab
addpath('D:\ModernRobotics\packages\MATLAB\mr');
help RotInv
help Adjoint
help mr
```

`help 函数名` 可查看源码中的输入、输出与示例。英文原版记录库版本为 1.1.0，并在 MATLAB R2017b 测试过。作者为 Huan Weng、Bill Hunt、Mikhail Todes 和 Jarvis Schultz，联系邮箱为 huanweng@u.northwestern.edu。

## 输入约定与例子

- `R_ab` 为 3×3 旋转矩阵，把向量从 {b} 系表达转换到 {a} 系。 `T_ab` 为 4×4 齐次变换，其右上角平移列是在 {a} 系表达的 {b} 系原点。
- 六维运动旋量按 `[omega; v]` 排列，角分量在前，线性分量在后。单点关节状态 `q, qd, qdd` 分别为 n×1 的位置、速度、加速度。轨迹矩阵每行一个采样点。
- `M` 是零位末端相对基座的位姿。`Slist` 和 `Blist` 每列一个零位关节螺旋轴，分别在空间系和零位末端系表达。可用 `Blist = Adjoint(TransInv(M))*Slist` 换算。
- 动力学输入 `g` 是 3×1 重力加速度，`Ftip` 是末端系的 6×1 力旋量。`Mlist` 按第三维存放 n+1 个零位相邻坐标系变换，`Glist` 按第三维存放 n 个 6×6 空间惯量。`Ftipmat` 是 N×6 的逐点末端力，无末端力时传 `zeros(N,6)`。
- 轨迹输入 `Tf` 是总时长，`N > 1` 是含两端点的采样数，`method` 取 3 或 5，对应三次或五次时间标定。

### IMU 角速度与运动旋量换坐标

设 {b} 为 IMU 坐标系，{a} 为目标坐标系。只转换角速度时用旋转矩阵。转换完整运动旋量时，伴随矩阵同时处理平移带来的线性分量变化。

```matlab
R_ab = [0 -1 0; 1 0 0; 0 0 1];
p_ab = [0.1; 0; 0];
omega_b = [1; 0; 0];
omega_a = R_ab * omega_b;                 % [0; 1; 0]
A = VecToso3(omega_a);
u = [0; 0; 1];
c = cross(omega_a, u);                    % 与 A*u 相等
T_ab = RpToTrans(R_ab, p_ab);
V_a = Adjoint(T_ab) * [omega_b; 0; 0; 0]; % [0; 1; 0; 0; 0; 0.1]
```

### 正运动学和逆运动学

以下示例用绕基座 z 轴转动的单关节，使末端从零位沿圆弧运动。逆解从零位开始，返回约 0.3 rad。

```matlab
M = RpToTrans(eye(3), [1; 0; 0]);
Slist = [0; 0; 1; 0; 0; 0];
T = FKinSpace(M, Slist, 0.3);
[q, ok] = IKinSpace(Slist, M, T, 0, 1e-4, 1e-4);
```

逆运动学源码最多更新 20 次。只有 `ok` 为真时，旋量对数误差的角分量和线性分量才都达到所给容差。`AxisAng3`、`AxisAng6` 和 `Normalize` 的向量输入应非零。

## 函数索引

以下章节以本地 `mr` 源文件头部注释为准。表中变量名用于说明含义，参数顺序与源码一致。

### 第 3 章 · 旋转、齐次变换与螺旋运动

| 调用语法 | 输入、输出与用途 |
|---|---|
| `A = VecToso3(w)` | 三维向量变成反对称矩阵，满足 A*u = cross(w,u)。 [源码](mr/VecToso3.m) |
| `w = so3ToVec(A)` | 从 3×3 反对称矩阵取回 3×1 向量。 [源码](mr/so3ToVec.m) |
| `Ri = RotInv(R)` | 旋转矩阵求逆，取转置。 [源码](mr/RotInv.m) |
| `[axis,theta] = AxisAng3(phi)` | 非零旋转向量分解为单位轴和角度。 [源码](mr/AxisAng3.m) |
| `R = MatrixExp3(A)` | 旋转指数坐标的反对称矩阵转成旋转矩阵。 [源码](mr/MatrixExp3.m) |
| `A = MatrixLog3(R)` | 旋转矩阵转成旋转指数坐标的反对称矩阵。 [源码](mr/MatrixLog3.m) |
| `T = RpToTrans(R,p)` | 用旋转和 3×1 平移组装齐次变换。 [源码](mr/RpToTrans.m) |
| `[R,p] = TransToRp(T)` | 提取旋转块和平移列。 [源码](mr/TransToRp.m) |
| `Ti = TransInv(T)` | 计算齐次变换的逆，平移列为 −Rᵀp。 [源码](mr/TransInv.m) |
| `A = VecTose3(V)` | 把 6×1 的 [ω;v] 写成 4×4 李代数矩阵，末行全零。 [源码](mr/VecTose3.m) |
| `V = se3ToVec(A)` | 从李代数矩阵取回六维列向量。 [源码](mr/se3ToVec.m) |
| `AdT = Adjoint(T)` | 从齐次变换生成 6×6 伴随矩阵，用于变换运动旋量和螺旋轴。 [源码](mr/Adjoint.m) |
| `S = ScrewToAxis(q,s,h)` | 轴上一点 q、单位方向 s、螺距 h 生成 [s; cross(q,s)+h*s]。纯转动取 h=0，纯平移轴写为 [zeros(3,1);s]。 [源码](mr/ScrewToAxis.m) |
| `[S,theta] = AxisAng6(xi)` | 非零六维指数坐标 xi 分解为归一化螺旋轴与运动量。 [源码](mr/AxisAng6.m) |
| `T = MatrixExp6(A)` | 从螺旋运动的指数坐标矩阵得到齐次变换。 [源码](mr/MatrixExp6.m) |
| `A = MatrixLog6(T)` | 从齐次变换得到螺旋运动的指数坐标矩阵。 [源码](mr/MatrixLog6.m) |
| `d = DistanceToSO3(A)` | 度量 3×3 候选矩阵的旋转正交性残差，行列式非正时返回 1e9。 [源码](mr/DistanceToSO3.m) |
| `d = DistanceToSE3(A)` | 度量 4×4 候选矩阵的旋转块及齐次末行残差。 [源码](mr/DistanceToSE3.m) |
| `ok = TestIfSO3(A)` | 判断旋转残差是否小于 1e-3。 [源码](mr/TestIfSO3.m) |
| `ok = TestIfSE3(A)` | 判断齐次变换残差是否小于 1e-3。 [源码](mr/TestIfSE3.m) |
| `R = ProjectToSO3(A)` | 用 SVD 把接近 SO(3) 的矩阵投影为旋转矩阵。 [源码](mr/ProjectToSO3.m) |
| `T = ProjectToSE3(A)` | 投影旋转块、保留平移列、补齐末行。 [源码](mr/ProjectToSE3.m) |

### 第 4–6 章 · 运动学

| 调用语法 | 输入、输出与用途 |
|---|---|
| `T = FKinSpace(M,Slist,q)` | 第 4 章。空间螺旋轴指数积左乘零位末端位姿 M。 [源码](mr/FKinSpace.m) |
| `T = FKinBody(M,Blist,q)` | 第 4 章。用末端系螺旋轴构造指数积，右乘在 M 后。 [源码](mr/FKinBody.m) |
| `Js = JacobianSpace(Slist,q)` | 第 5 章。求 6×n 空间雅可比，Vs = Js*qd。 [源码](mr/JacobianSpace.m) |
| `Jb = JacobianBody(Blist,q)` | 第 5 章。求 6×n 本体雅可比，Vb = Jb*qd。 [源码](mr/JacobianBody.m) |
| `[q,ok] = IKinSpace(Slist,M,Td,q0,eomg,ev)` | 第 6 章。从 q0 迭代求目标位姿 Td 的关节坐标。使用空间系误差，ok 表示是否达到角和线容差。 [源码](mr/IKinSpace.m) |
| `[q,ok] = IKinBody(Blist,M,Td,q0,eomg,ev)` | 第 6 章。使用当前末端系误差求解，返回关节坐标和是否达到容差。 [源码](mr/IKinBody.m) |

### 第 8 章 · 开链动力学

| 调用语法 | 输入、输出与用途 |
|---|---|
| `adV = ad(V)` | 由六维旋量生成 6×6 李括号算子，ad(V1)*V2 给出两个旋量的李括号。 [源码](mr/ad.m) |
| `tau = InverseDynamics(q,qd,qdd,g,Ftip,Mlist,Glist,Slist)` | 根据关节运动、重力、末端力和模型计算所需关节力矩。 [源码](mr/InverseDynamics.m) |
| `qdd = ForwardDynamics(q,qd,tau,g,Ftip,Mlist,Glist,Slist)` | 根据关节状态、力矩、重力、末端力和模型求关节加速度。 [源码](mr/ForwardDynamics.m) |
| `Mq = MassMatrix(q,Mlist,Glist,Slist)` | 在当前构型求 n×n 关节空间质量矩阵。 [源码](mr/MassMatrix.m) |
| `c = VelQuadraticForces(q,qd,Mlist,Glist,Slist)` | 求科里奥利和离心项对应的关节力矩。 [源码](mr/VelQuadraticForces.m) |
| `grav = GravityForces(q,g,Mlist,Glist,Slist)` | 求克服重力所需的关节力矩。 [源码](mr/GravityForces.m) |
| `tau = EndEffectorForces(q,Ftip,Mlist,Glist,Slist)` | 求产生指定末端力旋量所需的关节力矩。 [源码](mr/EndEffectorForces.m) |
| `[qNext,qdNext] = EulerStep(q,qd,qdd,dt)` | 用显式欧拉法推进一步，返回关节位置和速度。 [源码](mr/EulerStep.m) |
| `Tau = InverseDynamicsTrajectory(Q,Qd,Qdd,g,Ftipmat,Mlist,Glist,Slist)` | 输入 N×n 的关节轨迹及逐点末端力，逐点求 N×n 关节力矩。 [源码](mr/InverseDynamicsTrajectory.m) |
| `[Q,Qd] = ForwardDynamicsTrajectory(q,qd,Tau,g,Ftipmat,Mlist,Glist,Slist,dt,intRes)` | 由初始状态和开环力矩序列推进，返回 N×n 位置和速度轨迹。intRes 是每间隔的欧拉子步数。 [源码](mr/ForwardDynamicsTrajectory.m) |

### 第 9 章 · 轨迹生成

| 调用语法 | 输入、输出与用途 |
|---|---|
| `s = CubicTimeScaling(Tf,t)` | 按总时长和当前时刻求三次时间标定参数，两端速度为零。 [源码](mr/CubicTimeScaling.m) |
| `s = QuinticTimeScaling(Tf,t)` | 求五次时间标定参数，两端速度与加速度均为零。 [源码](mr/QuinticTimeScaling.m) |
| `Q = JointTrajectory(qStart,qEnd,Tf,N,method)` | 从起终关节列向量生成 N×n 关节空间直线轨迹。 [源码](mr/JointTrajectory.m) |
| `traj = ScrewTrajectory(Xstart,Xend,Tf,N,method)` | 沿螺旋运动插值，返回包含 N 个齐次位姿的 1×N cell。 [源码](mr/ScrewTrajectory.m) |
| `traj = CartesianTrajectory(Xstart,Xend,Tf,N,method)` | 末端原点走直线并单独插值旋转，返回 1×N cell。 [源码](mr/CartesianTrajectory.m) |

### 第 11 章 · 控制

| 调用语法 | 输入、输出与用途 |
|---|---|
| `tau = ComputedTorque(q,qd,eint,g,Mlist,Glist,Slist,qRef,qdRef,qddRef,Kp,Ki,Kd)` | 根据当前状态、累计误差、模型、参考运动和 PID 增益求关节力矩。 [源码](mr/ComputedTorque.m) |
| `[Tau,Q] = SimulateControl(q,qd,g,Ftipmat,Mlist,Glist,Slist,Qref,QdRef,QddRef,gtilde,Mtildelist,Gtildelist,Kp,Ki,Kd,dt,intRes)` | 用实际模型推进运动、用估计模型计算控制力矩。输出 N×n 力矩和位置并绘图。 [源码](mr/SimulateControl.m) |

### 基础辅助函数

| 调用语法 | 输入、输出与用途 |
|---|---|
| `ok = NearZero(x)` | 返回 norm(x) < 1e-6，注释指定标量输入。 [源码](mr/NearZero.m) |
| `u = Normalize(v)` | 把非零向量归一化。 [源码](mr/Normalize.m) |

---

**英文原版 / Original English**

# "mr" MATLAB Code Library Instructions #

## Installing the Library ##

Copy the "mr" folder to a known location on your computer. We will call the
path to this folder `$FOLDER_PATH/mr`.

## Importing the Library ##

To import the library, use `addpath` as

```
addpath('$FOLDER_PATH/mr')
```

This process is required for any program using this package.

## Using the Package ##

After importing the library, you should be able to use any function in the 
library. Taking the function `RotInv` for example, you can check the 
description and usage example of this function by running

```
help RotInv
```

As mentioned in the function usage example, you can try using this function
by running

```
R = [0, 0, 1; 1, 0, 0; 0, 1, 0];
invR = RotInv(R);
```

You should get the the variable `invR` whose value is the same as the output
shown in the function usage example.

To check the function list and which chapter in the book those functions 
belong to, use `help` as 

```
help mr
```

## Library Information ##

Author: Huan Weng, Bill Hunt, Mikhail Todes, Jarvis Schultz

Contact: huanweng@u.northwestern.edu

Package Version: 1.1.0

Matlab Version: R2017b

Tested in Matlab R2017b

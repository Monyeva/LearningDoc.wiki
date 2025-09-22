# Base目录
Base目录是freeCAD的地城工具库和实用程序库。包含所有不依赖于任何其他freeCAD模块的基础功能，并且几乎所有的其他模块都会链接并依赖于Base库
```
src/Base/
├── CMakeLists.txt           # 定义如何构建 Base 库的 CMake 文件
├── Application.cpp          # 封装了应用程序级单例和初始化/终止例程
├── Console.cpp              # 控制台输出系统（消息、日志、错误）
├── Exception.cpp            # FreeCAD 异常类的基类
├── Parameter.cpp            # 参数管理系统（读取ini文件）
├── Reader.cpp               # XML 文件读取基类
├── Writer.cpp               # XML 文件写入基类
├── Persistence.cpp          # 持久化基类（用于序列化）
├── Stream.cpp               # 输入/输出流工具
├── TimeInfo.cpp             # 时间处理相关工具
├── Tools.cpp                # 各种小工具函数（如字符串转换）
├── UnitsApi.cpp             # 单位系统（Unit system）的API
├── UML.cpp                  # （已废弃）早期用于生成文档
├── Vector3D.cpp             # 3D 向量类
├── Matrix.cpp               # 4x4 矩阵类
├── Rotation.cpp             # 旋转表示类（围绕轴的角度或四元数）
├── Placement.cpp            # 位置和方向（位置向量 + 旋转）
├── Axis.cpp                 # 轴表示（一个点和一个方向）
├── BoundBox.cpp             # 边界框（Bounding Box）类
├── CoordinateSystem.cpp     # 坐标系类
├── PyObjectBase.cpp         # **C++/Python 交互的核心基类**
├── Interpreter.cpp          # 与嵌入式 Python 解释器交互
├── BaseClass.cpp            # 基类的基类（提供类型系统等功能）
├── Factory.cpp              # 工厂模式实现
├── FileInfo.cpp             # 文件信息工具类（跨平台）
├── ...
├── swigpyrun.in             # SWIG 生成 Python 绑定时使用的模板
└── ...
```
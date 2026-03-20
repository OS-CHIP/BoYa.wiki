Welcome to the BoYa wiki!

<img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/0f949706-790c-49d9-bc7d-fe821645f61a" />

# BoYa 波形调试工具

## 项目简介

BoYa 是一个功能丰富、高级开源的波形查看器和调试分析工具，专门为**数字逻辑设计者**和**验证工程师**设计。

## 核心特性

### 多格式支持
- 支持 **VCD** 和 **FST** 波形格式
- 支持波形与 **SystemVerilog、Verilog、Chisel** 源代码项目关联
- 支持跨代码映射（SystemVerilog ↔ Chisel/Scala）

### 交互式分析
- 双击信号快速导航到对应 RTL 源码
- 信号驱动源（Driver）和负载（Load）追踪
- 全局信号搜索（支持表达式搜索）
- 边沿检测与统计（上升/下降沿计数）

### 跨平台
- Windows（预编译二进制）
- Linux（预编译二进制）

<img width="3833" height="2083" alt="image" src="https://github.com/user-attachments/assets/70b78738-cd15-4fe4-9443-85d10b05921c" />


---

## 功能模块

### 1. 文件加载
- 加载多个波形文件（VCD、FST）
- 加载多个 RTL 源文件（.v、.sv）
- 保存/加载工作区历史（含信号列表、分组等）

### 2. 信号管理
| 功能 | 说明 |
|------|------|
| 信号添加 | 批量或逐个从源码面板添加 |
| 信号分组 | 创建、重命名、移动、删除分组 |
| 信号高亮 | 背景高亮、路径复制、置顶 |
| 值显示切换 | Binary/Octal/Decimal/Hexadecimal |
| 表达式支持 | 逻辑运算、位拼接等 |

### 3. 波形分析
- 波形缩放与多区域显示
- 时间戳跳转
- 边沿/跳变检测（基于值变化或信号变化）
- 选定时间范围内上升/下降沿统计

### 4. 源码调试
- RTL 源码高亮与信号关联
- 双击信号跳转到驱动源
- 拖拽信号跳转至负载
- 悬停查看信号当前时刻值
- 全局搜索与历史记录

### 5. 全局设置
- 三种主题模式切换
- 全局字体配置
- 快捷键自定义
- 布局快速恢复

---

## 快速开始

### 下载安装

| 平台 | 下载地址 |
|------|---------|
| Windows | [BoYa.zip](https://github.com/OS-CHIP/BoYa/releases/download/V1.0.2/BoYa.zip) |
| Linux | [BoYa-x86_64.AppImage](https://github.com/OS-CHIP/BoYa/releases/download/V1.0.2/BoYa-x86_64.AppImage) |

### 命令bash
```
BoYa [options] [source-files...]

Options:
  -h, --help           # 打印帮助信息
  -f, --filelist <path> # 文件列表输入文件路径（可多次指定）
  -w, --waveform <path> # 波形输入文件路径
  --source-files <files> # 目录源文件（.v, .sv 扩展名）
```

---

## 从源码编译

### 环境要求
| 依赖 | 版本要求 |
|------|---------|
| Qt | 6.x 或更高（6.5+ 推荐） |
| CMake | 3.16 或更高 |
| C++ 编译器 | 支持 C++17（如 Windows MSVC 2019/2022, Linux GCC） |

### 编译bash
```
git clone https://github.com/OS-CHIP/BoYa.git
cd BoYa

**使用 Qt Creator（推荐）**
1. 打开 Qt Creator
2. 选择 `File` → `Open File or Project` → 打开 `CMakeLists.txt`
3. 使用默认配置，点击 `Build`
4. 点击 `Run` 启动 BoYa
```

---

## 反馈与贡献

欢迎各种形式的反馈和贡献！

- **Issues**: [Github Issues](https://github.com/OS-CHIP/BoYa/issues)
- **Pull Requests**: 随时提交 PR
- **反馈&合作邮箱**：OSCHIP@126.com

---
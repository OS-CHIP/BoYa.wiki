# Welcome to the BoYa wiki!

<img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/0f949706-790c-49d9-bc7d-fe821645f61a" />

# BoYa Waveform Debugging Tool

## Project Introduction 
BoYa is a feature-rich, advanced open-source waveform viewer and debugging analysis tool designed specifically for **digital logic designers**​ and **verification engineers**.

## Core Features

### Multi-format Support
- Supports **VCD**​ and **FST​** waveform formats
- Supports waveform and **SystemVerilog, Verilog, Chisel**​ source code project association
- Supports cross-code mapping (SystemVerilog ↔ Chisel/Scala)

### Interactive Analysis
- Double-click signals to quickly navigate to corresponding RTL source code
- Signal driver and load tracing
- Global signal search (supports expression search)
- Edge detection and statistics (rising/falling edge counting)

### Cross-platform
- Windows (pre-compiled binaries)
- Linux (pre-compiled binaries)

<img  alt="image" src="https://github.com/user-attachments/assets/70b78738-cd15-4fe4-9443-85d10b05921c" />


---

## Functional Modules

### 1. File Loading
- Load multiple waveform files (VCD, FST)
- Load multiple RTL source files (.v, .sv)
- Save/Load workspace history (including signal lists, groupings, etc.)

### 2. Signal Management
| Feature | Description |
|------|------|
| Signal Addition | Signal Addition |
| Signal Grouping | Create, rename, move, delete groups |
| Signal Highlighting | Background highlighting, copy path, pin to top |
| Value Display Toggle | Binary/Octal/Decimal/Hexadecimal |
| Expression Support | Logical operations, bit concatenation, etc. |

### 3. Waveform Analysis
- Waveform zooming and multi-region display
- Timestamp jumping
- Edge/transition detection (based on value changes or signal changes)
- Rising/falling edge statistics within selected time ranges

### 4. Source Code Debugging
- RTL source code highlighting and signal association
- Double-click signal to jump to driver source
- Drag signal to jump to load
- Hover to view current signal value
- Global search and history

### 5. Global Settings
- Three theme mode switching
- Global font configuration
- Customizable shortcuts
- Quick layout restoration

---

## Quick Start

### Download and Install

| Platform | Download Link |
|------|---------|
| Windows | [BoYa.zip](https://github.com/OS-CHIP/BoYa/releases/download/V1.0.2/BoYa.zip) |
| Linux | [BoYa-x86_64.AppImage](https://github.com/OS-CHIP/BoYa/releases/download/V1.0.2/BoYa-x86_64.AppImage) |

### Command Line Usage
```
BoYa [options] [source-files...]

Options:
  -h, --help           # Print help information
  -f, --filelist <path> # File list input file path (can be specified multiple times)
  -w, --waveform <path> # Waveform input file path
  --source-files <files> # Directory source files (.v, .sv extensions)
```

---

## Build from Source

### Environment Requirements
| Dependency | Version Requirements |
|------|---------|
| Qt | 6.x or higher (6.5+ recommended) |
| CMake | 3.16 or higher |
| C++ Compiler | Supports C++17 (e.g., Windows MSVC 2019/2022, Linux GCC) |

### Build Instructions
```
git clone https://github.com/OS-CHIP/BoYa.git
cd BoYa

**Using Qt Creator (Recommended)**
1. Open Qt Creator
2. Select `File` → `Open File or Project` → open `CMakeLists.txt`
3. Use default configuration, click `Build`
4. Click `Run` to start BoYa
```

---

## Feedback and Contributions

Welcome all forms of feedback and contributions!

- **Issues**: [Github Issues](https://github.com/OS-CHIP/BoYa/issues)
- **Pull Requests**: Submit PRs at any time
- **Feedback & Collaboration Email**：OSCHIP@126.com

---
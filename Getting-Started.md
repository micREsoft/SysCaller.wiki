# Getting Started

This guide walks you through installing, configuring, and integrating **SysCaller** into your C++ projects for direct syscall access.

---

## Installation

### Prerequisites

Ensure you have the following environment ready:

- Windows 10 or newer (x64)
- Visual Studio (2019+ with MASM support)
- Python 3.8+ (for build tools)
- Git (to clone the repository)

---

### Step 1: Clone the Repository

```bash
git clone https://github.com/WindowsAPI/SysCaller.git
cd SysCaller
```

### Step 2: Install Python Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Launch the GUI Tool

```bash
cd BuildTools
python syscaller.py
```

### Step 4: Run Integrity Checks

Inside the GUI:

- Run "Validation Check" to update syscall offsets

- Run "Compatibility Check" to verify your Windows version

- Run "Verification Check" to validate syscall stubs

- (Optional) Run "Obfuscation" to apply the protection layer

### Step 5: Build the SysCaller Library

Option 1: Visual Studio

1. Open SysCaller.sln in Visual Studio

2. Set configuration to Release and platform to x64

3. Ensure C++ standard is set to 17+

4. Build the solution to generate SysCaller.lib

Option 2: CMake (C++17 or newer)

```bash
cd Wrapper
```

Update the CMakeLists.txt file:

```bash
set(CMAKE_CXX_STANDARD #CHANGEME)  17/20/23+ depending on your project
```

Then build:

```bash
mkdir build && cd build
cmake .. -A x64
cmake --build . --config Release
```

## Basic Usage

### Integrating SysCaller

To add SysCaller to your C++ project:

1. Include the SDK headers

- Add Wrapper/include to your compiler's include paths

2. Link the library

- Add the path and input to SysCaller.lib as a linker dependency

3. Use the main header

```cpp
#include "syscaller.h"
```

### Example: Direct Virtual Memory Allocation

```cpp

#include "syscaller.h"

// user-mode syscall (Nt/Sys)
NTSTATUS status = SysAllocateVirtualMemory(
    processHandle,
    &baseAddress,
    0,
    &regionSize,
    MEM_COMMIT | MEM_RESERVE,
    PAGE_READWRITE
);
```

### Example: Function to Open Process

```cpp

Bypass::Bypass(DWORD pid) : processPID(pid) {
    OBJECT_ATTRIBUTES objAttr = { 0 };
    InitializeObjectAttributes(&objAttr, nullptr, 0, nullptr, nullptr);
    CLIENT_ID clientId = { 0 };
    clientId.UniqueProcess = (HANDLE)(DWORD_PTR)pid;
    clientId.UniqueThread = nullptr;
    NTSTATUS status = SysOpenProcess(
        &processHandle,
        PROCESS_ALL_ACCESS,
        &objAttr,
        &clientId
    );
    if (!NT_SUCCESS(status)) {
        Log("Failed to open process. Status: " + std::to_string(status));
        processHandle = nullptr;
    }
}
```

### Example: Process Memory Write

```cpp

#include "syscaller.h"

bool WriteToProcessMemory(HANDLE processHandle, PVOID targetAddress, PVOID data, SIZE_T size) {
    SIZE_T bytesWritten;
    NTSTATUS status = SysWriteVirtualMemory(
        processHandle,
        targetAddress,
        data,
        size,
        &bytesWritten
    );
    return NT_SUCCESS(status) && (bytesWritten == size);
}

```
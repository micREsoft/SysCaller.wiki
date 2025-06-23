# GUI Tool Guide

The **SysCaller GUI** offers an interface for validation, verification, obfuscation, and syscall analysis. This guide covers its layout, tools, workflows, and customization options.

---

## Interface Overview

The GUI is structured to streamline interaction with the core components of the SDK:

### Main Window Components

- **Title Bar**  
  - Displays the app name, version, and basic controls

- **Left Panel**  
  - Navigation bar with access to core tools  
  - Includes realtime progress bar for long operations

- **Right Panel**  
  - Console style output panel  
  - Displays logs, results, and detailed messages

- **Status Bar**  
  - Shows active system information  
  - Updates dynamically during operations

---

## Tools and Buttons

Each button in the interface performs a critical step in the syscall preparation process:

- **Validation Check**  
  Updates syscall offsets for the current Windows version

- **Compatibility Check**  
  Verifies compatibility with your specific system version and build

- **Verification Check**  
  Runs sanity tests to confirm syscall integrity and functionality

- **Obfuscation**  
  Applies standard or advanced protection techniques to syscall stubs

- **Settings**  
  Opens the configuration panel for GUI preferences and engine behaviors

---

## Tool Workflows

### Basic Workflow (Recommended)

Ideal for most users wanting clean, ready to link syscall stubs:

1. Run **Validation Check**
2. Run **Compatibility Check**
3. Run **Verification Check**
4. *(Optional)* Run **Obfuscation**
5. Build the library with Visual Studio or CMake

---

### Advanced Workflow

For security researchers or power users needing deeper control:

1. Open **Settings** and configure for your environment  
2. Use **Stub Mapper** to craft custom obfuscation routines  
3. Enable **Hash Generation** for tracking stub integrity  
4. Run tools in order:  
   - Validation → Compatibility → Verification → Obfuscation  
5. Use the **Hash Compare** feature to diff builds  
6. Build the library using your preferred toolchain

---

## Settings Configuration

The **Settings Dialog** is split into functional tabs for granular control:

---

### General Settings

- **DLL Path**  
  - Manually select the `ntdll.dll` to analyze and extract syscall IDs from

- **Backup Options**  
  - Enable automatic backups of generated headers and mappings

- **Stub Hashing**  
  - Toggle cryptographic hash output for all syscall stubs

---

### Integrity Settings

- **Validation Options**  
  - Choose between shallow and deep syscall validation strategies

- **Verification Level**  
  - Set how aggressively the tool should test syscall functionality

- **Compatibility Checks**  
  - Adjust how strict the system should be with version-specific offsets

---

### Obfuscation Settings

- **Technique Selection**  
  - Select from multiple available obfuscation strategies

- **Protection Level**  
  - Tune how deeply the syscall should be scrambled or protected

- **Custom Options**  
  - Configure advanced instruction patterns, junk frequency, and stub layouts

---

![image](https://github.com/user-attachments/assets/8a7a8e89-490f-4763-bd8e-577e015d71d3)

---

![image](https://github.com/user-attachments/assets/7965fdb2-50e5-419b-b9d4-3ae16a0aa9fa)

---

![image](https://github.com/user-attachments/assets/21c69af9-ea45-41b7-bd30-a2f95190f92f)

---

![image](https://github.com/user-attachments/assets/7ab147d6-5e35-4a12-b059-3f0df92ff969)

---

![image](https://github.com/user-attachments/assets/bf64341b-4958-4c57-86de-3c923e6652cc)


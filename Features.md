# Features

This section outlines the core systems in **SysCaller** including validation, compatibility, verification, and advanced obfuscation layers.

---

## Validation System

### Overview

The Validation System ensures that all syscalls are correctly implemented and mapped to the appropriate syscall IDs for the current Windows version.

---

### How Validation Works

- **Dynamic Analysis**: Extracts syscall data from the system’s `ntdll.dll`
- **ID Extraction**: Identifies the correct syscall ID for each native function
- **Assembly Generation**: Produces optimized syscall stubs in raw assembly
- **Header Update**: Automatically refreshes C++ headers with correct signatures

---

### Using the Validator GUI

1. Launch the SysCaller GUI:
   ```bash
   python syscaller.py
   ```

2. Click the **"Validation Check"** button  
3. The tool will scan and analyze `ntdll.dll`, then regenerate the stubs  
4. Review the console output for:

   - Total syscalls found
   - Valid syscalls implemented
   - Invalid or missing syscalls
   - Duplicate or conflicting entries

---

## Compatibility System

### Cross Version Compatibility

SysCaller is designed to work reliably across various Windows builds by leveraging:

- **Dynamic Offset Resolution**  
- Automatically resolves syscall IDs at compile-time

- **Windows Version Detection**  
  - Determines the OS build/version and adapts mappings accordingly

- **Fallback Mechanisms**  
  - Uses alternate strategies if direct mapping fails

---

### Using the Compatibility Checker

1. Launch the SysCaller GUI  
2. Click the **"Compatibility Check"** button  
3. The tool will:

   - Detect your Windows build  
   - Validate if syscall mappings are safe  
   - Report version specific compatibility issues

---

## Verification System

### Verification Process

The Verifier ensures not only correctness, but also **functionality**:

- **Parameter Validation**  
  - Ensures correct marshaling and return handling

- **Error Handling Verification**  
  - Tests edge cases to catch incorrect implementations

---

### Using the Verifier

1. Launch the SysCaller GUI  
2. Click the **"Verification Check"** button  
3. The system will:

   - Attempt testing parameters and more
   - Print results and any failed verifications

---

## Obfuscation & Protection

### Standard Obfuscation

SysCaller supports layered protection strategies:

- **Instruction Obfuscation**  
  - Alters opcode sequences to confuse disassemblers

- **Control Flow Randomization**  
  - Introduces execution diversity while maintaining logic

- **Syscall & Offset Name Randomization**
  - Randomizes syscall & offset name/length

- **Junk Code Insertion**  
  - Pads harmless instructions to disguise intent

---

### Stub Mapper

The Stub Mapper enables **advanced custom stub generation**:

- **Custom Techniques**  
  - Choose from a list of obfuscation strategies

- **Pattern Avoidance**  
  - Create undetectable syscall stubs via polymorphism

- **Technique Mixing**  
  - Chain multiple protections for layered evasion

---

## Hash Comparison System

### Hash Based Diffing

Track changes and ensure integrity between builds:

- **Hash Generation**  
  - Computes SHA-256 & MD5 hashes for all generated stubs

- **Cross Build Comparison**  
  - Identify stub differences between builds or configs

- **Change Detection**  
  - Highlight modified, added, or removed syscalls

---

### Using the Obfuscation Tool

1. Launch the SysCaller GUI  
2. Click the **"Obfuscation"** button  
3. Choose one of:

   - **Normal Obfuscation**  
   - **Stub Mapper** (advanced)

4. Configure your protection layer
5. Click **Apply** to generate protected syscall implementations

---
